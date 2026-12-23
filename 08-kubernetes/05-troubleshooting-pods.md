# Pod and Node Troubleshooting Interview Questions

Start every case with the namespace, workload, recent change, Pod Events,
and container state. Replace `demo`, `web`, and `<pod>` with real names.

```bash
kubectl -n demo get pods -o wide
kubectl -n demo describe pod <pod>
kubectl -n demo get events --sort-by=.lastTimestamp
```

## 1. `ImagePullBackOff` or `ErrImagePull`

**Likely reasons:** wrong repository or tag, image not pushed, registry
authentication failure, node IAM role missing ECR pull rights, registry
rate limit, or network/DNS failure between node and registry.

**Check:**

```bash
kubectl -n demo describe pod <pod>                 # Read the pull error in Events
kubectl -n demo get deployment web -o yaml        # Inspect exact image and imagePullSecrets
kubectl -n demo get secret <pull-secret>           # If using imagePullSecrets
```

**Resolve:** match the exact image/tag to the registry. For a private ECR
image, grant the node's pull role the required ECR permissions or configure
the intended credential method. Fix DNS/network access if pulls time out.
Then confirm a new Pod reaches `Running` and the expected image is present.
Do not create an arbitrary registry Secret if node IAM is the intended path.

## 2. `CrashLoopBackOff`

**Likely reasons:** app exits on startup, invalid command, missing config,
database connection failure, permission error, memory kill, or a liveness
probe that restarts a slow-starting app. BackOff means Kubernetes is delaying
another restart; it is not the original error.

**Check:**

```bash
kubectl -n demo logs <pod> --previous
kubectl -n demo describe pod <pod>                 # Last State, exit code, probe events
kubectl -n demo get deployment web -o yaml        # Command, env, probes, resources
```

**Resolve:** fix the message from the previous container run. For startup
time, use an appropriate startup probe instead of an overly aggressive
liveness probe. A failing **readiness** probe removes traffic but does not
restart the container; a failing **liveness** probe can restart it.

## 3. Pod stays `Pending` and is not scheduled

**Likely reasons:** insufficient CPU/memory, `Too many pods`/IP exhaustion,
wrong `nodeSelector` or required affinity, missing toleration for a taint,
unavailable volume, or topology constraint.

**Check:**

```bash
kubectl -n demo describe pod <pod>                 # FailedScheduling Event
kubectl get nodes --show-labels
kubectl describe node <node>                       # Taints, allocatable, allocated
kubectl -n demo get pvc
```

**Resolve:** correct an accidental scheduling rule or resource request;
add a toleration only if the workload is allowed on that node. Add node/IP
capacity if the cluster is truly full. For example, a restarted controller
may stay Pending during a rolling update because every node has reached its
Pod limit, even when CPU usage is low. Verify the Pod is assigned to a node.

## 4. Pod status is `Evicted`

**Likely reasons:** node `MemoryPressure`, `DiskPressure`, inode shortage,
or Pod ephemeral-storage usage above its limit. Eviction protects the node;
it is different from one container exceeding its own memory limit.

**Check:**

```bash
kubectl -n demo describe pod <pod>                 # Eviction reason
kubectl describe node <node>                       # Pressure conditions and Events
kubectl top node <node>                            # Requires metrics-server
```

**Resolve:** remove the actual pressure: right-size workload requests,
control logs and temporary files, free disk/image space safely, or add
capacity. A Deployment may create a replacement Pod, but it can be evicted
again until pressure is fixed. Verify node conditions return to normal.

## 5. Container is `OOMKilled`

**Likely reasons:** memory usage exceeded its limit, a memory leak,
too many concurrent requests, or an undersized limit for normal startup.
`OOMKilled` commonly appears with exit code 137; confirm the reason in
`Last State` rather than guessing from the code alone.

**Check:**

```bash
kubectl -n demo describe pod <pod>                 # Last State: OOMKilled
kubectl -n demo top pod <pod> --containers         # Current use; not historical peak
kubectl -n demo get deployment web -o yaml        # Memory request and limit
```

**Resolve:** find the memory peak or leak, reduce excessive concurrency,
and set a measured memory request/limit. Increase the limit only when the
node has room. Roll out the change and verify restarts stop under realistic
load. HPA is not a substitute for fixing a memory leak.

## 6. `CreateContainerConfigError`

**Likely reasons:** a referenced Secret or ConfigMap is absent, or a named
key is missing in the Pod's namespace. This fails before the application
starts, so app logs may not exist.

**Check:**

```bash
kubectl -n demo describe pod <pod>                 # Names the missing reference
kubectl -n demo get secret,configmap
kubectl -n demo get deployment web -o yaml        # envFrom and volume names
```

**Resolve:** create the correct object/key in the same namespace or fix the
reference. If an ExternalSecret should create it, inspect that object's
`Ready` status and controller Events first. Verify the Pod starts.

## 7. Pod is stuck in `ContainerCreating`

**Likely reasons:** slow image pull, volume attach/mount failure, CNI unable
to create a sandbox/IP, or node runtime problems.

**Check:**

```bash
kubectl -n demo describe pod <pod>                 # Pulling, FailedMount, FailedCreatePodSandBox
kubectl -n demo get pvc
kubectl get pods -n kube-system -o wide           # CNI and node add-on Pods
kubectl describe node <node>
```

**Resolve:** follow the exact Event: fix the storage claim/zone, registry,
CNI health/IP capacity, or node condition. Confirm the container starts.

## 8. `Running` Pod is not `Ready`

**Likely reasons:** readiness endpoint fails, app listens on another port,
dependency is down, or startup takes longer than the probe allows.

**Check:**

```bash
kubectl -n demo describe pod <pod>                 # Readiness probe Events
kubectl -n demo logs <pod>
kubectl -n demo get endpointslice -l kubernetes.io/service-name=web
```

**Resolve:** fix app health or the probe's path/port/timing. Do not mark
an unhealthy app ready just to make traffic flow. Verify the Service gains
ready endpoints and requests succeed.
