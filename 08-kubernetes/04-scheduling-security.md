# Scheduling, Shared Resources, RBAC, and Custom Resources

## 1. What do requests and limits do?

A **request** reserves scheduling capacity; a **limit** caps usage. The
scheduler uses requests, not observed usage, to decide whether a Pod fits.
CPU over a limit is throttled; memory beyond its limit may cause
`OOMKilled`. Set values from measurements and load tests.

## 2. How do nodeSelector, affinity, taints, and tolerations differ?

| Rule | Meaning | Example |
| --- | --- | --- |
| `nodeSelector` | Hard match on node labels | Require `disk=ssd` |
| Required node affinity | Expressive hard node-label rule | Require region in a set |
| Preferred node affinity | Soft preference | Prefer one zone |
| Taint | Node repels Pods | Reserve GPU nodes |
| Toleration | Pod may run on matching tainted node | Allow GPU workload there |

A toleration **allows** placement; it does not force a Pod onto that node.
Use affinity or a selector if it must land there.

## 3. Why is a Pod Pending even when CPU looks idle?

Check its scheduling Events. It may request more CPU or memory than a node
has *allocatable*, hit the node's maximum Pod/IP count, require a missing
label, lack a toleration, wait for a PersistentVolume, or be blocked by
topology rules. `kubectl describe pod` gives the scheduler's reason.

## 4. How do namespaces, ResourceQuota, and LimitRange share resources?

Namespaces organize names and policy scope. A `ResourceQuota` sets a total
budget for a namespace, such as CPU requests or number of Pods. A
`LimitRange` sets per-container or per-Pod minimums, maximums, or defaults.
Namespaces alone do **not** dedicate physical nodes or guarantee isolation.

```bash
kubectl -n team-a get resourcequota,limitrange
kubectl -n team-a describe resourcequota
```

## 5. What is Kubernetes RBAC?

Role-based access control decides which API actions a user or ServiceAccount
can perform. A namespaced `Role` plus `RoleBinding` grants access within one
namespace. A `ClusterRole` defines reusable or cluster-wide rules; a
`ClusterRoleBinding` grants them cluster-wide. Prefer least privilege.

```bash
kubectl auth can-i get pods -n team-a
kubectl auth can-i get secrets -n team-a --as=system:serviceaccount:team-a:reader
```

## 6. What is a custom resource? What is a CRD?

A **CustomResourceDefinition** adds a new API kind and schema. An object of
that kind is a **custom resource**. For example, cert-manager adds a
`Certificate` kind; an External Secrets operator adds `ExternalSecret`.
The CRD lets the API server store the object, but an operator/controller
must watch it to perform the useful work.

## 7. What happens if you apply a custom resource before its CRD?

The API server rejects it with a message such as `no matches for kind`.
Install the operator/CRDs first, then apply its `SecretStore` or other custom
objects. Check with `kubectl get crd` and verify that the controller Pods
are running.

## 8. How do RBAC and a custom resource relate?

Adding a CRD does not automatically give users permission to manage its
objects. A controller also needs RBAC to watch and update that API kind.
When a custom resource exists but stays unprocessed, check its status,
controller logs, and RBAC `Forbidden` errors.
