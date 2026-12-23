# Kubernetes Hands-On Interview Exercises

## Exercise 1. Explain the architecture with one request

An engineer applies a `web` Deployment with three replicas. Describe what
the API server, etcd, Deployment/ReplicaSet controllers, scheduler, kubelet,
containerd, CNI, Service, and Ingress controller each do. Point to the
[architecture diagram](02-architecture.md) and explain why the Service
keeps working when one Pod is replaced.

## Exercise 2. Diagnose an image pull failure

A new Pod shows `ImagePullBackOff` after CI pushed a new image. Give the
first two commands and at least three possible causes. Expected: `kubectl
describe pod` for Events, inspect the Deployment image; consider missing
tag, wrong repository, ECR/registry permission, and node network/DNS.
Verify a replacement Pod pulls the intended immutable tag.

## Exercise 3. Diagnose a Pending Pod

The scheduler Event says `0/3 nodes are available: 3 Too many pods`.
Explain why low CPU usage does not contradict this. Inspect Pod capacity
and node events, then add node/IP capacity or free an unused Pod slot.
Do not weaken affinity or taints when the actual limit is Pod count.

## Exercise 4. Diagnose a 502 from Ingress

An Ingress has the correct host and path, but the browser gets `502`.
Check Service name/port, ready EndpointSlices, Pod readiness, controller
logs, and HTTP/HTTPS upstream protocol. Explain which finding proves the
backend is reachable before changing DNS.

## Exercise 5. Diagnose `OOMKilled`

A backend restarts at peak traffic and `Last State` says `OOMKilled`.
Compare memory limit with observed/historical peaks, inspect logs and
concurrency, then choose a measured limit/request or fix a memory leak.
Verify under similar load, not only immediately after restart.

## Exercise 6. Diagnose namespace quota

A Deployment asks for three replicas but only two Pods exist. The
ReplicaSet Event says `exceeded quota`. Inspect the namespace
`ResourceQuota`, `LimitRange`, and Pod requests/limits; change workload
size or budget after checking cluster capacity. Explain why the
Deployment object can exist while the third Pod does not.

## Exercise 7. Explain an EKS upgrade plan

Give the prechecks: release notes, API removals, current node versions,
backups, PodDisruptionBudgets, capacity, and add-on compatibility. Then
explain control plane → node group → add-ons, noting any documented
pre-upgrade add-on requirement. Verify nodes, system Pods, rollouts,
Ingress, and application metrics after each stage.

## Useful commands to know

```bash
kubectl get pods -A -o wide
kubectl -n demo describe pod <pod>
kubectl -n demo logs <pod> --previous
kubectl -n demo get events --sort-by=.lastTimestamp
kubectl -n demo get deployment,replicaset,service,ingress
kubectl -n demo get endpointslice
kubectl describe node <node>
kubectl -n demo get resourcequota,limitrange
kubectl auth can-i get pods -n demo
kubectl get crd
```

For each command, say what evidence it provides and what you would do
with the result. Interviewers value a diagnosis sequence more than a list
of commands memorized without context.
