# Kubernetes Interview Preparation

Start with the difference between running a container and operating an
application across nodes. Then explain one request from `kubectl apply` to a
running Pod before learning the troubleshooting commands.

## Sections

1. [Docker, Kubernetes, Pods, and controllers](01-basic.md)
2. [Architecture and request flow](02-architecture.md)
3. [Deployments, Services, Ingress, and scaling](03-workloads-networking.md)
4. [Scheduling, shared resources, RBAC, and custom resources](04-scheduling-security.md)
5. [Pod and node troubleshooting](05-troubleshooting-pods.md)
6. [Real cluster incidents: networking, storage, access, and rollouts](06-troubleshooting-cluster.md)
7. [kOps and cluster upgrades](07-cluster-operations.md)
8. [Hands-on interview exercises](08-practical.md)

## Answer pattern

For an incident question, answer in this order: **symptom → evidence → likely
causes → safe fix → verification**. A Pod status is a clue, not a diagnosis.
Use generic names in examples and describe only work you actually did.

## References

- [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/)
- [Deployments and ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Pod debugging](https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/)
- [kubeadm upgrades](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [EKS upgrades](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)
- [kOps updates and upgrades](https://kops.sigs.k8s.io/operations/updates_and_upgrades/)
