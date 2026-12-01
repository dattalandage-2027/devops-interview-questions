# Advanced Docker Interview Questions

## 1. How do containers isolate applications?

Docker uses Linux kernel features to isolate and control container processes.

- **Namespaces** isolate processes, networks, mounts, hostnames, and users.
- **Cgroups** measure and limit CPU, memory, and other resources.
- **Capabilities** control which privileged kernel operations a process may use.
- **Seccomp and security profiles** restrict system calls and behavior.

### Example

```bash
docker run -d \
  --name food-backend \
  --memory 512m \
  --cpus 1.0 \
  food-backend:1.0
```

The container is limited to 512 MB of memory and one CPU. If it exceeds the memory
limit, the process may be killed.

Containers share the host kernel, so their isolation is different from a virtual
machine. Run as non-root and apply least privilege.

## 2. What are Docker image layers?

Most Dockerfile instructions create read-only image layers. Docker reuses unchanged
layers for caching and shares common layers between images.

When a container starts, Docker adds a writable container layer above the image.

```text
Writable container layer
Application layer
Dependency layer
Base-image layers
```

### Important example

```dockerfile
COPY large-file.zip /tmp/
RUN rm /tmp/large-file.zip
```

The image still contains the large file in the earlier `COPY` layer. Deleting it in
a later layer does not remove bytes from the earlier layer.

Inspect layers with:

```bash
docker image history food-backend:1.0
```

## 3. Alpine, slim, distroless, or scratch: which should you choose?

The correct base image depends on compatibility, size, security, and debugging
requirements.

| Image type | Main benefit | Main limitation | Common use |
|---|---|---|---|
| Debian slim | Strong compatibility and smaller size | Larger than Alpine | Production APIs |
| Alpine | Very small | Uses musl; native packages may fail | Verified lightweight apps |
| Distroless | Minimal runtime tools | No shell; harder live debugging | Security-focused runtime |
| Scratch | Empty base | Only suitable for self-contained binaries | Static Go applications |

### Recommendation

Start with an official slim runtime image. Use Alpine, distroless, or scratch only
after verifying dependency compatibility and operational requirements.

For example, a Node.js backend with native packages commonly uses:

```dockerfile
FROM node:24-bookworm-slim
```

A statically compiled Go service may use:

```dockerfile
FROM scratch
COPY --from=build /app/server /server
ENTRYPOINT ["/server"]
```

## 4. Why deploy an image by digest?

A tag is a movable name. A digest is an immutable identifier calculated from exact
image content.

```text
food-backend:latest             -> can change
food-backend@sha256:abc123...   -> exact image content
```

### Example

```bash
docker pull food-backend:1.4.0
docker image inspect food-backend:1.4.0 --format '{{index .RepoDigests 0}}'
```

Deploying the digest guarantees that development, staging, and production use the
same image. It also makes rollback and incident investigation more reliable.

## 5. How do you secure container images?

Image security must cover the base image, application dependencies, build process,
and published artifact.

### Recommended controls

1. Use trusted official or approved base images.
2. Pin important versions and update them deliberately.
3. Use multi-stage builds and remove unnecessary tools.
4. Run the application as a non-root user.
5. Scan OS and application dependencies.
6. Generate a software bill of materials (SBOM).
7. Sign images and verify signatures during deployment.
8. Rebuild images when security fixes are released.

### Example CI flow

```text
Git commit -> Build -> Scan -> Generate SBOM -> Sign -> Push -> Deploy digest
```

If the scan finds a critical fixable vulnerability, CI should block publication
until the dependency or base image is updated.

## 6. How does overlay networking work?

An overlay network connects Docker Swarm services running on different hosts. It
creates a virtual network on top of the physical host network.

### Example

```bash
docker swarm init

docker network create \
  --driver overlay \
  --attachable \
  food-network

docker service create \
  --name backend \
  --network food-network \
  --replicas 3 \
  food-backend:1.0
```

Swarm schedules replicas across nodes and carries service traffic over the overlay.
Required Swarm network ports must be allowed between nodes.

## 7. What are the drawbacks of host networking?

Host networking removes the container's separate network namespace. The process
binds directly to the host's interfaces and ports.

### Example

```bash
docker run -d --network host food-backend:1.0
```

If the application listens on port 3000, it directly occupies host port 3000.
A second container cannot use the same host IP and port.

### Main drawbacks

- Reduced network isolation.
- Host-port conflicts.
- No Docker `-p` port mapping.
- Less portable behavior across operating systems and environments.

Use host networking only when its direct network access is required.

## 8. Can Docker Compose manage a large production platform?

Docker Compose is mainly designed for defining and running multi-container
applications on one Docker host. It is useful for development, CI environments,
and simpler production deployments.

### Compose limitations for large platforms

- No full multi-node scheduler.
- No automatic placement across a cluster.
- Limited autoscaling and self-healing.
- No complete rolling-deployment control.
- A failed host can stop the complete application.

### Compose vs Kubernetes

| Feature | Docker Compose | Kubernetes |
|---|---|---|
| Typical scope | Single host | Multi-node cluster |
| Scheduling | Basic | Advanced |
| Autoscaling | No native full solution | Supported |
| Self-healing | Limited | Supported |
| Rolling updates | Limited | Supported |

Use Compose for local and single-host needs. Use an orchestrator when the platform
requires multi-node scheduling, automated recovery, and controlled deployments.
