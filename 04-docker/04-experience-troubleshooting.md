# Docker Troubleshooting Interview Questions

## 1. A Docker container exits immediately. How do you troubleshoot it?

A container runs only while its main process is running. It exits when that process
finishes or crashes.

### Check the container state

```bash
docker ps -a
docker inspect <container-name> --format '{{.State.ExitCode}}'
docker logs <container-name>
```

Common causes include:

- incorrect `CMD` or `ENTRYPOINT`;
- missing application files;
- invalid environment variables;
- permission errors;
- an application crash;
- a normal command that completes and exits.

### Example

The Dockerfile starts `dist/index.js`, but the build created `dist/server.js`.
The logs show:

```text
Error: Cannot find module '/app/dist/index.js'
```

Correct the startup path, rebuild the image, and start a new container.

**Easy way to remember:** Check state, exit code, and logs before changing anything.

## 2. A container is running, but the application is unreachable. What do you check?

Check each network layer from the application to the client.

1. Confirm the application started successfully.
2. Confirm it listens on `0.0.0.0`, not only `127.0.0.1`.
3. Confirm the application port inside the container.
4. Confirm the `-p` host-to-container port mapping.
5. Check the host firewall or cloud security rules.

### Example

```bash
docker run -d -p 8080:3000 food-backend:1.0
```

This mapping means:

```text
Host port 8080 -> Container port 3000
```

If the application listens only on `127.0.0.1:3000` inside the container, published
traffic cannot reach it. Configure it to listen on `0.0.0.0:3000`.

## 3. A Docker image is too large. How do you reduce its size?

First inspect the image rather than guessing.

```bash
docker image ls
docker image history <image-name>
```

Common causes are:

- build tools included in the runtime image;
- package-manager caches;
- source code and tests copied into production;
- large files added in earlier layers;
- unnecessary operating-system packages;
- missing `.dockerignore` rules.

### Recommended fixes

Use a multi-stage build, select an appropriate runtime base, copy only required
artifacts, clean package caches in the same `RUN` step, and use `.dockerignore`.

### Example

A Java build image contains Maven, source code, and the JDK. The runtime image needs
only the built JAR and a JRE.

```dockerfile
FROM maven:3-eclipse-temurin-21 AS build
WORKDIR /app
COPY . .
RUN mvn package -DskipTests

FROM eclipse-temurin:21-jre
COPY --from=build /app/target/app.jar /app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

## 4. A Docker build works locally but fails in CI. How do you troubleshoot it?

Reproduce the CI build from a clean checkout using the same image, platform,
arguments, and build command.

### Common differences

| Local environment | CI environment |
|---|---|
| May contain untracked files | Starts from a clean checkout |
| May use a case-insensitive filesystem | Often uses Linux case-sensitive paths |
| May have cached dependencies | May start without cache |
| May use a different CPU architecture | Uses the configured runner platform |
| May have local environment variables | Uses only configured CI variables |

### Example

The code imports `./Store`, but the actual file is `store.ts`. It works on a
case-insensitive laptop and fails on a Linux CI runner.

Also verify that `.dockerignore` is not excluding a required build file.

## 5. Database data disappeared after a container was removed. Why did this happen?

Data stored only in a container's writable layer is tied to that container. Removing
the container removes that writable layer.

### Correct approach

Mount persistent database storage:

```bash
docker run -d \
  --name mongodb \
  -v food-mongo-data:/data/db \
  mongo:8.0
```

The named volume survives container replacement.

### Recovery steps

1. Stop creating new data that could overwrite storage.
2. Inspect existing containers and volumes.
3. Identify the correct mount.
4. Restore from a tested backup if the original storage is gone.
5. Add regular backup and restore testing.

**Warning:** A Docker volume is persistent storage, not a backup.

## 6. A bind mount returns “permission denied.” How do you fix it?

The host file permissions must allow access for the user ID and group ID running
inside the container.

### Check the container user

```bash
docker exec <container-name> id
```

### Check the host path

```bash
ls -ld ./uploads
```

Also check:

- whether the mount is read-only;
- SELinux or AppArmor rules;
- parent-directory permissions;
- whether the application needs read or write access.

### Example

The container runs as UID `10001`, but the upload directory is writable only by UID
`1000`. Assign the correct ownership or group permission. Avoid `chmod 777` because
it grants unnecessary access.

## 7. Two containers cannot communicate. How do you troubleshoot the network?

Confirm that both containers are attached to the same user-defined network and that
the client uses the target container's service name and container port.

```bash
docker network ls
docker network inspect food-network
```

### Example

The backend incorrectly uses:

```text
mongodb://localhost:27017/food
```

Inside the backend container, `localhost` means the backend container itself. On a
user-defined network, use:

```text
mongodb://mongodb:27017/food
```

Docker DNS resolves `mongodb` to the database container.

## 8. Overlay network traffic fails between Docker hosts. What do you check?

First compare same-node and cross-node communication. If traffic works on one node
but fails across nodes, focus on the network path between hosts.

Check:

- Docker Swarm node status;
- service and overlay-network membership;
- required firewall ports;
- host routing;
- MTU and packet fragmentation;
- DNS and service discovery.

```bash
docker node ls
docker network inspect <overlay-network>
docker service ps <service-name>
```

### Example

Backend and Redis communicate when scheduled on the same node but fail on different
nodes. The host firewall is blocking overlay VXLAN traffic.

## 9. Compose starts the backend before the database is ready. How do you fix it?

Container startup order is not the same as application readiness. A database
process can be running before it accepts connections.

Use:

- a database health check;
- `depends_on` with a health condition when supported;
- application retry with exponential backoff.

The health check helps initial startup. Retry logic also handles a database restart
after the application is already running.

## 10. Docker has filled the host disk. How do you troubleshoot it safely?

Inspect usage before deleting anything:

```bash
docker system df
docker system df -v
```

Possible consumers include images, stopped containers, build cache, container logs,
and volumes.

### Safe process

1. Identify the exact source of disk usage.
2. Confirm which images and containers are unused.
3. Protect volumes containing application data.
4. Remove only confirmed unused resources.
5. Configure log rotation and regular cleanup.

**Warning:** Do not run broad prune commands without checking their scope. Never
delete an unknown volume to free space.
