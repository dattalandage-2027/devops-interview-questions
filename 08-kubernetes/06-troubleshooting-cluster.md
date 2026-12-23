# Common Real-Cluster Troubleshooting Questions

These are frequent production symptoms. Give evidence before suggesting a
restart or deleting a resource.

## 1. Service exists but requests time out: what do you check?

**Reasons:** selector does not match Pod labels, Pods are not Ready,
`targetPort` is wrong, app binds only to `127.0.0.1`, or network policy
blocks traffic.

```bash
kubectl -n demo get svc web -o yaml
kubectl -n demo get pods --show-labels
kubectl -n demo get endpointslice -l kubernetes.io/service-name=web
kubectl -n demo describe pod <pod>
```

Fix the mismatched selector, port, readiness, bind address, or policy.
Verify the Service has ready endpoints and works from another Pod.

## 2. Ingress returns `404`: what are the likely reasons?

**Reasons:** wrong DNS/Host header, wrong `ingressClassName`, missing Ingress
controller, path rule mismatch, or application itself returns 404.

```bash
kubectl -n demo get ingress web -o yaml
kubectl get ingressclass
kubectl -n demo describe ingress web
curl -I -H 'Host: shop.example.com' http://<load-balancer-address>/api
```

Check whether the response came from the ingress controller or backend.
Correct host/path/class and confirm DNS points to the controller's address.

## 3. Ingress returns `502` or `503`: where do you look?

**Reasons:** no ready Service endpoints, wrong Service port, backend refused
connection, wrong HTTP-versus-HTTPS upstream protocol, or failing ingress
controller/load balancer health.

```bash
kubectl -n demo get svc web
kubectl -n demo get endpointslice -l kubernetes.io/service-name=web
kubectl -n demo describe ingress web
kubectl -n <ingress-namespace> logs deployment/<controller-deployment> --tail=100
```

Match Ingress Service port to the actual Service and backend protocol. A
`502` with a ready Pod often requires looking at controller logs and the
app's listening port, not only the Ingress YAML.

## 4. External domain does not resolve or TLS is invalid

**Reasons:** missing or stale DNS record, DNS points to the wrong load
balancer, Certificate is not Ready, TLS Secret is absent or in another
namespace, or certificate host does not match.

```bash
dig +short shop.example.com
kubectl -n demo get ingress,certificate,secret
kubectl -n demo describe certificate web-tls
curl -Iv https://shop.example.com/
```

Fix the DNS target or certificate issuance reason. Do not assume a DNS
change alone fixes a certificate or backend routing error.

## 5. Browser reports too many HTTPS redirects

**Reason:** an Ingress terminates HTTPS but proxies HTTP to a backend that
always redirects HTTP to HTTPS. Each redirected browser request repeats
the same proxy path.

```bash
curl -IL --max-redirs 5 https://shop.example.com/
kubectl -n demo describe ingress web
kubectl -n demo get svc web -o yaml
```

Configure the controller to use an HTTPS upstream if the app serves HTTPS,
or deliberately run the backend in HTTP mode behind TLS termination where
that is appropriate. Verify the URL returns the app without a redirect loop.

## 6. `LoadBalancer` Service has `EXTERNAL-IP: <pending>`

**Reasons:** no cloud load balancer integration, missing IAM permissions,
unsupported annotations, subnet tagging/network constraints, or cloud
quota. In a local cluster it may simply have no load balancer provider.

```bash
kubectl -n demo describe svc web
kubectl -n demo get events --sort-by=.lastTimestamp
```

Follow the Service Events and cloud controller logs. Correct the provider
setup or use an existing ingress controller; waiting does not solve a
permission or subnet error.

## 7. PVC stays `Pending` or Pod says `FailedMount`

**Reasons:** StorageClass missing, storage provisioner/CSI driver unhealthy,
unsupported size/access mode, zone mismatch, or a volume already attached
to another node when it only supports one writer.

```bash
kubectl -n demo describe pvc data
kubectl get storageclass
kubectl -n demo describe pod <pod>
kubectl get pods -n kube-system | grep -i csi
```

Fix the claim or driver; for multi-node access choose a storage system that
supports the required access mode. Do not delete a bound claim casually:
the reclaim policy may delete its underlying data.

## 8. A node is `NotReady` and Pods are unavailable

**Reasons:** kubelet stopped, node lost network/API access, CNI trouble,
disk/memory pressure, or the cloud instance failed.

```bash
kubectl get nodes -o wide
kubectl describe node <node>
kubectl get pods -A -o wide --field-selector spec.nodeName=<node>
```

Check node conditions, Events, and cloud instance health. Repair or
replace the node; confirm enough other nodes can take replacement Pods.

## 9. `Forbidden` when applying or reading a resource

**Reasons:** wrong kubeconfig identity/context, missing Role or binding,
wrong namespace, or missing permission for a new custom resource.

```bash
kubectl config current-context
kubectl auth can-i get pods -n demo
kubectl auth can-i create deployments -n demo
kubectl -n demo get role,rolebinding
```

Grant the minimum required rule to the correct user or ServiceAccount.
Avoid granting `cluster-admin` just to clear one error.

## 10. Deployment rollout is stuck

**Reasons:** new Pods fail readiness, image pull fails, quota blocks Pod
creation, too few Pod slots for rolling-update surge, or disruption/affinity
constraints prevent replacement.

```bash
kubectl -n demo rollout status deployment/web --timeout=60s
kubectl -n demo describe deployment web
kubectl -n demo get rs,pods
kubectl -n demo describe rs <new-replicaset>
```

Read Deployment, ReplicaSet, and Pod Events. Fix the specific blocker and
verify the new ReplicaSet becomes available. A cluster with all Pod slots
full may need spare capacity or a planned rollout strategy change.

## 11. New Pods are rejected in one namespace

**Reasons:** `ResourceQuota` is exhausted or requires requests/limits, or a
`LimitRange` rejects CPU/memory values outside its allowed range. A
Deployment can exist while its ReplicaSet fails to create Pods.

```bash
kubectl -n demo describe resourcequota
kubectl -n demo describe limitrange
kubectl -n demo describe rs <replicaset>
kubectl -n demo get events --sort-by=.lastTimestamp
```

Right-size requests/limits or change the namespace budget after reviewing
capacity. Verify new Pods are admitted and scheduled.

## 12. HPA shows unknown metrics or will not add Pods

**Reasons:** metrics-server or custom metrics source is unavailable, CPU
requests are missing for utilization metrics, HPA target is wrong, or new
Pods hit quota/scheduling limits.

```bash
kubectl -n demo describe hpa web
kubectl top pods -n demo
kubectl -n demo describe deployment web
```

Restore the metrics source or correct requests and targets. If HPA raises
desired replicas but Pods remain Pending, troubleshoot node capacity rather
than HPA itself.
