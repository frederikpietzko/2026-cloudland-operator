# Kubernetes Operator Talk — Live Coding Runbook

A step-by-step guide covering everything needed for the talk. Follow in order.

---

## 0. Prerequisites & Setup

- [ ] Go v1.24+, Docker, kubectl, kubebuilder CLI installed
- [ ] A local cluster running (kind / minikube): `kind create cluster`
- [ ] Verify: `kubectl cluster-info`

---

## 0. Why this talk?

I'm a not a DevOps engineer. Instead I'm a software engineer, originally at home on the JVM. But I've deployed on
Kubernetes for years,
and thus encountered a lot of Kubernetes Operators along the years.

And I always found them to be very intriguing, with almost magical properties. So I decided to actually do some
research, start building my own operators,
and finally give a talk/demo about them.

---

## 1. Why Operators? (Talk narrative — 2 min)

Key points to hit verbally:

- Kubernetes reconciles *desired state* → *actual state* in a loop
- Built-in resources (Deployment, Service) cover generic workloads
- Operators encode **domain expertise** as custom controllers
- Example: a database operator knows how to handle failover, backups, schema migrations — things a generic Deployment
  cannot, Build Images, Deployment logic, etc.
- Your favorite tools use operator patterns: ArgoCD, cert-manager, Crossplane, and many more

## 1.1. What are the parts of an Operator?

- **API**: Custom resource definition (CRD)
- **Controller**: The logic that reacts to changes in the cluster and updates the state to match the desired state

---

## 2. Scaffold the Project with kubebuilder

> **Already done** in this repo. Show the commands anyway for the audience.

```sh
# Initialize project
kubebuilder init --domain frederikpietzko.dev --repo github.com/frederikpietzko/operator

# Scaffold API + Controller for our custom resource
kubebuilder create api --group webapp --version v1alpha1 --kind Webapp
```

Files this generates (walk the audience through these):

- `api/v1alpha1/webapp_types.go` — the CRD schema
- `internal/controller/webapp_controller.go` — the reconciler
- `config/crd/` — generated CRD manifests
- `config/rbac/` — generated RBAC rules

---

## 3. Design the Custom Resource (CRD)

> File: `api/v1alpha1/webapp_types.go`

**`WebappSpec`** embeds `coreV1.PodSpec` directly — this means users can specify any container, volume, or resource
request that a regular Pod supports, without us having to re-model those fields ourselves. The `Replicas` field controls
how many Pod replicas the operator should maintain.

**Markers** are Go comments that kubebuilder's code generator reads at build time:

- `// +kubebuilder:object:root=true` — tells the generator this type is a top-level API resource (gets registered with
  the scheme and gets a corresponding `List` type)
- `// +kubebuilder:subresource:status` — splits status into its own REST subresource (`/status`). This means
  `kubectl apply` on the main resource will never accidentally overwrite the status that the controller writes, and vice
  versa. Without this, spec and status are updated through the same endpoint and can race.

**`WebappStatus`** uses `[]metav1.Condition` — the standard Kubernetes condition type. This is the idiomatic way to
surface state because:

- `kubectl describe` renders conditions in a human-readable table automatically
- Tooling (GitOps, health checks) knows how to read standard conditions
- Standard condition types to use: `Available` (fully functional), `Progressing` (being created/updated), `Degraded` (
  failed to reach desired state)

After any types change, regenerate manifests:

```sh
make generate   # regenerates zz_generated.deepcopy.go
make manifests  # regenerates CRD YAML in config/crd/
```

---

## 4. Install CRDs into the Cluster

```sh
make install
# verify
kubectl get crds | grep webapp
kubectl explain webapp.spec
```

`kubectl explain webapp.spec` reads the OpenAPI schema embedded in the CRD and prints field descriptions inline.
kubebuilder generated this schema from your Go struct tags and marker comments — you get free documentation from the
types you wrote.

---

## 5. Implement the Reconciler

> File: `internal/controller/webapp_controller.go`

This is the live coding centrepiece. Build it up incrementally:

### 5a. Fetch the Webapp resource

```go
func (r *WebappReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
log := logf.FromContext(ctx)

webapp := &webappv1alpha1.Webapp{}
if err := r.Get(ctx, req.NamespacedName, webapp); err != nil {
return ctrl.Result{}, client.IgnoreNotFound(err)
}
log.Info("Reconciling Webapp", "name", webapp.Name)
// ...
}
```

`client.IgnoreNotFound(err)` returns `nil` when the error is a 404. This is intentional: by the time the reconcile loop
runs, the object may already have been deleted. A 404 here means "nothing to do" — returning nil tells the controller
runtime not to requeue.

### 5b. Reconcile a Deployment

```go
deploy := &appsv1.Deployment{}
err := r.Get(ctx, req.NamespacedName, deploy)
if errors.IsNotFound(err) {
deploy = r.buildDeployment(webapp)
if err := r.Create(ctx, deploy); err != nil {
return ctrl.Result{}, err
}
} else if err != nil {
return ctrl.Result{}, err
} else {
// update if spec drifted
deploy.Spec.Replicas = ptr.To(int32(webapp.Spec.Replicas))
deploy.Spec.Template.Spec = webapp.Spec.PodSpec
if err := r.Update(ctx, deploy); err != nil {
return ctrl.Result{}, err
}
}
```

**Key concept**: the reconcile function is not an event handler — it does not care *why* it was called. It reads the
current desired state from the CR, reads the actual state from the cluster, and makes them match. This is the core of
the Kubernetes declarative model. Write it so it's safe to call 100 times on the same object with no side effects.

### 5c. Set Owner Reference (garbage collection)

```go
if err := controllerutil.SetControllerReference(webapp, deploy, r.Scheme); err != nil {
return ctrl.Result{}, err
}
```

`SetControllerReference` sets the Webapp as the owner of the Deployment in its `metadata.ownerReferences`. When the
Webapp is deleted, the Kubernetes garbage collector automatically deletes all resources that list it as an owner.
Without this, deleting the Webapp would leave orphaned Deployments behind.

### 5d. Update Status

```go
meta.SetStatusCondition(&webapp.Status.Conditions, metav1.Condition{
Type:               "Available",
Status:             metav1.ConditionTrue,
Reason:             "DeploymentReady",
Message:            "Deployment is available",
ObservedGeneration: webapp.Generation,
})
if err := r.Status().Update(ctx, webapp); err != nil {
return ctrl.Result{}, err
}
```

`r.Status().Update` hits the `/status` subresource endpoint (`PUT /apis/.../webapps/<name>/status`), while `r.Update`
hits the main resource endpoint. Because we used `+kubebuilder:subresource:status`, these are separate: the API server
ignores status changes in `r.Update` and ignores spec changes in `r.Status().Update`. Always use `r.Status().Update` to
write controller-owned state.

### 5e. Watch owned Deployments

In `SetupWithManager`:

```go
return ctrl.NewControllerManagedBy(mgr).
For(&webappv1alpha1.Webapp{}).
Owns(&appsv1.Deployment{}). // re-enqueue when owned Deployment changes
Named("webapp").
Complete(r)
```

`.Owns(&appsv1.Deployment{})` tells controller-runtime to watch Deployments and re-enqueue the owning Webapp whenever a
Deployment changes. This is how self-healing works: if someone manually deletes or edits the Deployment, the Webapp gets
reconciled again and the controller restores it to the desired state. Without `.Owns()`, the operator would only react
to changes on the Webapp itself.

---

## 6. RBAC Markers

- [ ] Show existing markers in the controller:

```go
// +kubebuilder:rbac:groups=webapp.frederikpietzko.dev,resources=webapps,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups=webapp.frederikpietzko.dev,resources=webapps/status,verbs=get;update;patch
```

- [ ] Add marker for Deployments:

```go
// +kubebuilder:rbac:groups=apps,resources=deployments,verbs=get;list;watch;create;update;patch;delete
```

- [ ] Regenerate after adding markers:

```sh
make manifests
```

---

## 7. Run the Operator Locally

```sh
make run
```

In another terminal:

```sh
kubectl apply -f config/samples/webapp_v1alpha1_webapp.yaml
kubectl get webapp
kubectl describe webapp <name>
kubectl get deployment
```

- [ ] Demo: delete the Deployment manually → operator recreates it (self-healing)

```sh
kubectl delete deployment <name>
kubectl get deployment   # reappears
```

---

## 8. Testing

> File: `internal/controller/webapp_controller_test.go`

kubebuilder scaffolds `envtest` — runs a real API server + etcd, no real nodes needed.

- [ ] Show the test suite setup in `suite_test.go`
- [ ] Write a basic reconcile test:

```go
It("should create a Deployment", func () {
webapp := &webappv1alpha1.Webapp{ /* ... */ }
Expect(k8sClient.Create(ctx, webapp)).To(Succeed())

deploy := &appsv1.Deployment{}
Eventually(func () error {
return k8sClient.Get(ctx, types.NamespacedName{Name: webapp.Name, Namespace: webapp.Namespace}, deploy)
}).Should(Succeed())
})
```

```sh
make test
```

`envtest` spins up a real `kube-apiserver` binary and `etcd` locally — no kubelet, no scheduler, no nodes. Your
controller runs against a real API server so you get actual admission webhooks, watch semantics, and status subresource
behaviour. Tests are fast (no Docker, no cluster) and deterministic. `Eventually` from Gomega is used instead of direct
assertions because reconciliation is asynchronous.

---

## 9. Build & Deploy to Cluster

```sh
# Build and push image
make docker-build docker-push IMG=<registry>/operator-talk:v0.1.0

# Deploy CRDs + controller
make install
make deploy IMG=<registry>/operator-talk:v0.1.0

# Apply a sample CR
kubectl apply -f config/samples/
kubectl get webapp -A
kubectl logs -n operator-talk-system deploy/operator-talk-controller-manager
```

---

## 10. Key Takeaways (Talk closing — 2 min)

- [ ] The reconcile loop is **idempotent by design** — safe to call any number of times
- [ ] Always use **owner references** for child resources
- [ ] Use **status conditions** for observability — `kubectl describe` becomes useful
- [ ] `envtest` makes controller tests fast and reliable without a real cluster
- [ ] kubebuilder handles the boilerplate; you focus on domain logic

---

## Quick Reference — Commands Cheatsheet

| Action                   | Command                                                       |
|--------------------------|---------------------------------------------------------------|
| Init project             | `kubebuilder init --domain <d> --repo <r>`                    |
| Create API               | `kubebuilder create api --group <g> --version <v> --kind <K>` |
| Regen deepcopy           | `make generate`                                               |
| Regen CRD/RBAC manifests | `make manifests`                                              |
| Install CRDs             | `make install`                                                |
| Run locally              | `make run`                                                    |
| Run tests                | `make test`                                                   |
| Build & push image       | `make docker-build docker-push IMG=<img>`                     |
| Deploy operator          | `make deploy IMG=<img>`                                       |
| Uninstall                | `make uninstall && make undeploy`                             |
