# Deployments, Services, Ingress, and Scaling

## 1. What does a Deployment manage in real life?

It keeps a desired number of stateless application Pods running and replaces
them during a rolling update. For example, changing `web:v1` to `web:v2`
changes the Pod template; the Deployment creates a new ReplicaSet and moves
replicas from the old set to the new one. Check progress with
`kubectl rollout status deployment/web`.

## 2. What is the difference between a Deployment and a Service?

A Deployment manages Pods. A Service provides a stable address and selects
ready Pods by label. If a Pod is recreated with a new IP, the Service can
still route to it after it becomes ready.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

The Service selector must match the Pod labels. Use a reviewed immutable
image tag or digest for an actual release.

## 3. Compare ClusterIP, NodePort, and LoadBalancer.

| Type | Reachability | Common use |
| --- | --- | --- |
| `ClusterIP` | Inside the cluster | Backend behind Ingress or other services |
| `NodePort` | `NodeIP:nodePort` if network rules permit | Simple external access or load balancer integration |
| `LoadBalancer` | External load balancer when a provider implements it | Expose an ingress controller or a service directly |

`LoadBalancer` may create a billable cloud resource. Ingress is a separate
HTTP routing API, not a fourth Service type.

## 4. What does an Ingress do?

An Ingress routes HTTP(S) requests using hostnames and paths. It needs an
Ingress controller, such as NGINX, to implement the rules. The Ingress and
its referenced Service normally live in the **same namespace**.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
spec:
  ingressClassName: nginx
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

`shop.example.com/api/orders` matches `/api`; other paths match `/`. TLS
needs a certificate Secret in the Ingress namespace. The controller's
upstream protocol must match what the backend expects.

## 5. How does a Service find Pods?

Its selector matches Pod labels. Kubernetes creates EndpointSlices for
eligible endpoints, generally excluding Pods that fail readiness checks.
When a Service has no endpoints, inspect labels, namespace, readiness,
and `targetPort` before blaming the Ingress.

## 6. How do rolling updates and rollbacks work?

The Deployment gradually creates new Pods and removes old ones according to
its update strategy. Readiness controls when new Pods can receive Service
traffic. `kubectl rollout history deployment/web` shows revisions and
`kubectl rollout undo deployment/web` can restore a previous revision.
If GitOps manages the Deployment, also correct the desired image in Git or
the controller may restore the bad version.

## 7. How do HPA and node autoscaling differ?

HPA changes the number of Pods using configured metrics. Node autoscaling
adds worker capacity when Pods cannot fit, if the cluster has a configured
autoscaler. HPA needs a metrics source and meaningful CPU requests for CPU
utilization targets. Increasing replicas alone does not fix `0/3 nodes
available: Too many pods`.
