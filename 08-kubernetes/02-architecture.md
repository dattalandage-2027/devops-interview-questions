# Kubernetes Architecture and Flow

## 1. What is the control plane and what is a worker node?

The **control plane** stores and reconciles the desired cluster state. A
**worker node** runs application Pods. Older explanations call these
"master" and "worker"; **control plane** is the current term. In managed
Kubernetes such as EKS, the provider operates the control plane while you
manage or configure the worker capacity.

## 2. What does each control-plane component do?

| Component | Simple job |
| --- | --- |
| `kube-apiserver` | Front door for `kubectl`, controllers, and kubelets; validates API requests |
| `etcd` | Stores Kubernetes API data and desired state |
| `kube-scheduler` | Assigns unscheduled Pods to suitable nodes |
| `kube-controller-manager` | Runs control loops, including Deployment/ReplicaSet, node, and Job controllers |
| `cloud-controller-manager` | Optional cloud integration for nodes, routes, and cloud load balancers |

Only the API server should be the normal way to change cluster state; do not
edit etcd directly during routine work.

## 3. What runs on a worker node?

| Component | Simple job |
| --- | --- |
| `kubelet` | Watches assigned Pods and asks the runtime to keep their containers running |
| `containerd` or another CRI runtime | Pulls images and starts/stops containers |
| `kube-proxy` | Usually programs Service traffic forwarding; some network implementations replace it |
| CNI plugin | Gives Pods network connectivity and routes Pod traffic |

`kube-proxy` does not create the Pod network by itself; that is the CNI's
job. A workload also needs enough node CPU, memory, IPs, and Pod slots.

## 4. Explain a Deployment from `kubectl apply` to a running Pod.

Assume a `web` Deployment requests three replicas and a `web` Service sends
traffic to healthy `app: web` Pods:

```mermaid
flowchart LR
  U[Engineer: kubectl apply] --> A
  subgraph CP[Control plane]
    A[API server] <--> E[(etcd)]
    A --> C[Controller manager]
    A --> S[Scheduler]
    A --> CCM[Cloud controller manager]
  end
  C --> R[Deployment / ReplicaSet: create 3 Pods]
  R --> A
  S --> A
  A --> K1
  A --> K2
  subgraph N1[Worker node 1]
    K1[kubelet] --> T1[containerd] --> P1[web Pod A]
    KP1[kube-proxy / Service routing] --> P1
  end
  subgraph N2[Worker node 2]
    K2[kubelet] --> T2[containerd] --> P2[web Pods B and C]
    KP2[kube-proxy / Service routing] --> P2
  end
  CNI[CNI Pod network] --- N1
  CNI --- N2
  V[Client] --> I[Ingress controller] --> SV[web Service]
  SV --> KP1
  SV --> KP2
  CCM --> LB[Cloud load balancer]
  LB --> I
```

The arrows simplify the control loops: controllers and scheduler **watch and
update objects through the API server**; they do not command containerd
directly. Kubelets on assigned nodes ask containerd to run the Pods. The
Service uses ready endpoints so traffic does not rely on a Pod's changing IP.

## 5. What happens when one node fails?

The node controller eventually marks it unhealthy. Pods on that node stop
serving traffic; their controller creates replacements, and the scheduler
places them on healthy nodes if capacity and scheduling rules allow it.
Disruption time depends on failure detection, readiness, capacity, and
application startup. A single replica can be unavailable during this gap.

## 6. Does every cluster have a cloud-controller-manager?

No. It is used for cloud-specific integration and may be absent in a local
or on-premises cluster. Likewise, some CNI implementations provide Service
routing without `kube-proxy`.
