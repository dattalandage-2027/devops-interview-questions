# kOps and Cluster Upgrade Interview Questions

## 1. What is kOps, and when would you use it?

kOps is a tool for creating and operating Kubernetes clusters, especially
self-managed clusters on AWS. It keeps a cluster specification in a state
store and can update or replace cluster instances. It is **not** the tool
that manages an Amazon EKS control plane; use the EKS console/API or an EKS
infrastructure tool for an EKS cluster.

## 2. What is the typical kOps workflow?

Define the cluster name, state store, networking, node instance groups, and
Kubernetes version. Preview changes, apply them, validate the cluster, and
perform a controlled rolling update when instance replacement is needed.

```bash
kops get clusters --state s3://<state-bucket>
kops validate cluster --name <cluster-name> --state s3://<state-bucket>
kops update cluster <cluster-name> --state s3://<state-bucket>   # Preview
kops rolling-update cluster <cluster-name> --state s3://<state-bucket>   # Preview
```

An actual update uses `--yes`; do not add it before reviewing the plan.
kOps versions 1.31 and newer also provide `kops reconcile cluster` for
applying upgrade changes. Check the version-specific kOps guide.

## 3. What must you check before a Kubernetes upgrade?

1. Read target-version release notes, supported version skew, removed APIs,
   and compatibility for CNI, CSI, ingress controllers, cert-manager, and
   other operators.
2. Confirm cluster and application health; resolve Pending or Degraded
   workloads first. Check available spare node capacity and PodDisruptionBudgets.
3. Back up cluster configuration and application data, including database
   and persistent volume snapshots. For self-managed control planes, follow
   the documented etcd snapshot procedure and test restoration. For EKS,
   use supported cluster/volume backup options; you do not administer its
   etcd directly.
4. Plan the maintenance window, rollback or recovery route, and workload
   checks after each stage.

```bash
kubectl version
kubectl get nodes
kubectl get pods -A
kubectl get pdb -A
kubectl get apiservices
```

## 4. What is the usual upgrade order?

For an **EKS managed node group** setup: first make existing nodes current
with the existing control plane if required. Then upgrade **one control-plane
minor version**, wait for it to become healthy, upgrade **node groups** to a
compatible version, and update **EKS add-ons and other controllers** after
checking their compatibility. Some add-ons, especially an old VPC CNI,
may need an update **before** the control plane; follow the target-version
release notes instead of applying one order blindly. Finally update
`kubectl` and verify workloads. [EKS upgrade guide](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)

For **kubeadm**, upgrade control-plane nodes one at a time. Then drain,
upgrade, and uncordon worker nodes one at a time or in small batches,
allowing PodDisruptionBudgets and spare capacity. Upgrade compatible
add-ons according to their own guides. [kubeadm upgrade guide](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)

## 5. How do you upgrade an EKS cluster manually in the AWS UI?

Open **EKS → Clusters → your cluster → Upgrade insights** and resolve
blocking API or version issues. Check node versions and backups. Choose
**Upgrade now** for the control plane and wait until the cluster is Active.
Then update each **managed node group** with a controlled rollout. Finally
review **Add-ons** such as VPC CNI, CoreDNS, and kube-proxy and choose
compatible versions. Verify node readiness and application behavior after
each stage. An EKS control-plane update does not automatically update
managed nodes or add-ons.

## 6. What happens when draining a node during an upgrade?

`kubectl drain` marks the node unschedulable and evicts eligible Pods so
their controllers can replace them elsewhere. It respects
PodDisruptionBudgets unless overridden. DaemonSet-managed Pods require the
appropriate drain flag and are normally left for node replacement. Check
capacity before draining. `kubectl uncordon` allows scheduling again after
the node returns healthy.

```bash
kubectl drain <node> --ignore-daemonsets
kubectl get nodes
kubectl uncordon <node>
```

Do not run these commands on a production node without a reviewed upgrade
plan; they move live workloads.

## 7. How do you verify an upgrade succeeded?

Check control-plane and node versions, all nodes `Ready`, system add-ons
healthy, application Pods available, Services and Ingress reachable, and
monitoring/error rates. Confirm no unexpected deprecated-API or controller
errors. A successful upgrade API response alone does not prove the apps
still work.

```bash
kubectl version
kubectl get nodes -o wide
kubectl get pods -A
kubectl -n demo rollout status deployment/web
```
