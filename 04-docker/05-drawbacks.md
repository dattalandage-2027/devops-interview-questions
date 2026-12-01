# Docker Drawback Interview Questions

## 1. What are the main drawbacks of Docker containers?

Docker improves application packaging and deployment, but it adds operational and
security responsibilities.

The main drawbacks are:

- containers share the host kernel;
- persistent data needs separate storage and backups;
- container networking adds another layer to troubleshoot;
- poorly built images can be large or vulnerable;
- bind mounts can create host permission problems;
- one Docker host is a single point of failure;
- teams must monitor images, containers, logs, and host capacity.

Docker reduces environment differences, but it does not remove infrastructure
management.

## 2. Why is sharing the host kernel a drawback?

Containers isolate processes but use the same host operating-system kernel. This is
lighter than running a separate kernel for every virtual machine, but the isolation
boundary is different.

### Example

Ten containers may have separate filesystems and processes while all depend on the
same Linux kernel. A serious host-kernel vulnerability or host failure can affect
all ten containers.

### Risk reduction

- keep the host kernel updated;
- run containers as non-root;
- remove unnecessary Linux capabilities;
- apply seccomp and security profiles;
- isolate highly sensitive workloads where required.

## 3. Why can Docker images become very large?

Images become large when Dockerfiles include compilers, package caches, source code,
tests, or large files from earlier layers.

### Example

A single-stage React image contains Node.js, source code, development dependencies,
tests, and generated files. The production web server needs only Nginx and `dist`.

Use a multi-stage build:

```text
Node build stage -> dist files -> Nginx runtime stage
```

Also use `.dockerignore` and inspect layers with `docker image history`.

## 4. What complexity do multi-stage builds introduce?

The final runtime stage must still contain every required runtime library,
certificate, configuration file, and application artifact.

### Example

A Python package compiles against a shared system library in the build stage. The
runtime container crashes because that shared library was not installed in the final
stage.

Test the final image itself, not only the build stage.

## 5. Why do Docker volumes still require backups?

A volume survives container removal, but it can still be deleted, corrupted, or
lost when the host fails.

### Example

An engineer accidentally removes `food-mongo-data`. Docker cannot reconstruct the
orders stored in that volume. Recovery requires an external, tested backup.

**Easy way to remember:** Persistent does not mean backed up.

## 6. Why do bind mounts reduce portability?

Bind mounts depend on exact host paths, ownership, permissions, and host security
rules.

### Example

```yaml
volumes:
  - ./uploads:/app/uploads
```

This works on a developer laptop but fails on a server because `/app/uploads` is
accessed by a different user ID.

Use named volumes or external object storage when direct host-file access is not
required.

## 7. What are the limitations of Docker bridge networking?

A bridge network connects containers on one Docker host. It does not directly
connect containers on different hosts.

### Example

The backend and MongoDB communicate through a bridge on host A. A worker on host B
cannot join that same local bridge.

Multi-host workloads require an overlay network, orchestrator networking, or another
network design.

## 8. Why can host networking be risky?

Host-network containers use the host's interfaces and ports directly. This reduces
network isolation and makes port conflicts more likely.

### Example

Two backend containers both try to listen on host port 3000. The second container
fails because the port is already occupied.

Use host networking only when direct host access is a real requirement.

## 9. Why is Docker Compose not enough for every production system?

Compose is primarily a single-host application tool. It does not provide a complete
multi-node scheduler, native autoscaling, or advanced automated recovery.

### Example

Compose runs the frontend, backend, and database on one VM. If that VM fails, all
three services stop. Compose does not automatically move them to another VM.

Use a container orchestrator when the platform needs multi-node scheduling,
self-healing, autoscaling, and controlled rolling updates.

## 10. What is the interview-ready summary of Docker drawbacks?

“Docker makes application environments repeatable, but containers still share the
host kernel and require careful management of image security, persistent data,
networking, logs, host resources, and production orchestration.”
