# Basic Kubernetes Interview Questions

## 1. Docker versus Kubernetes: what problem does each solve?

Docker builds and runs containers on a host. Kubernetes coordinates
containerized workloads across a cluster: placement, replacement, scaling,
networking, and controlled updates. They are not interchangeable. A cluster
usually runs images built with Docker, while nodes use a Kubernetes-compatible
runtime such as `containerd` to run them.

| Question | Docker on one host | Kubernetes cluster |
| --- | --- | --- |
| Where does the workload run? | On the chosen host | Scheduler chooses an eligible node |
| If the host fails? | Workload stays down unless another system acts | Controller can recreate Pods on healthy nodes, if capacity exists |
| Scale out? | Start more containers and arrange traffic yourself | Set replicas or use an autoscaler |
| Stable service address? | Configure ports/proxy yourself | Service gives a stable virtual endpoint |
| Updates? | Script or orchestrate replacement | Deployment controls rolling updates |

Kubernetes does **not** make the application itself highly available. Use
multiple replicas, spread them across nodes, and plan database availability.

## 2. What is the Docker container lifecycle?

`docker create` creates a container from an image; `docker start` starts it;
the process runs; `docker stop` requests a graceful stop; and `docker rm`
removes the stopped container. `docker restart` stops then starts it.
`docker ps -a` shows stopped containers too. The container's main process
exiting normally or with an error changes its state to exited.

## 3. Why can a single Docker host be a problem in production?

The host is a single failure point. If it dies, all its containers stop.
You must add your own multi-host scheduling, failover, service discovery,
traffic distribution, and rollout process. Kubernetes supplies controllers
for those jobs, provided the cluster has sufficient healthy capacity.

## 4. What do self-healing and autoscaling mean?

Self-healing means controllers replace missing Pods and kubelet restarts
failed containers according to the Pod restart policy. Autoscaling is
separate: an HPA can change Pod replica count from metrics, while a node
autoscaler can add nodes when the infrastructure supports it. Neither fixes
a bad image or an application bug automatically.

## 5. What is a Pod, and how is it different from a container?

A Pod is Kubernetes' smallest schedulable unit. It contains one or more
containers that share a network namespace, IP address, and configured
volumes. A container runs one process tree from an image. A Pod can be
replaced and receive a new IP; do not treat its IP as a stable endpoint.

## 6. Pod versus ReplicaSet versus Deployment?

`Pod` runs containers. `ReplicaSet` maintains a chosen number of matching
Pods. `Deployment` manages ReplicaSets and provides declarative rollouts and
rollback history for stateless workloads. Usually create a Deployment,
not a standalone Pod or ReplicaSet.

```text
Deployment (replicas: 3) → ReplicaSet → Pod A, Pod B, Pod C
```

## 7. How does the ReplicaSet controller replace a failed Pod?

It compares its desired replica count with matching Pods. If one Pod is
deleted, it creates a replacement. The scheduler then chooses a node, and
the kubelet starts its containers. If no node can fit it, the replacement
stays Pending. A Deployment creates a new ReplicaSet when its Pod template
changes, then manages the old and new sets during rollout.

## 8. What are the main Pod lifecycle phases?

`Pending` means accepted but not fully started, which can include scheduling
or image download. `Running` means bound to a node and at least one container
is running or starting. `Succeeded` and `Failed` are terminal phases, and
`Unknown` means the cluster could not determine the state. `CrashLoopBackOff`
and `ImagePullBackOff` are container waiting reasons, not Pod phases.

## 9. Why does Kubernetes fit large teams and enterprises?

It provides common APIs for deployment, resource controls, namespaces,
RBAC, policy, and automation across many services and nodes. Managed
offerings can reduce control-plane operations. This power adds operational
complexity and cost; small systems may not need a cluster.
