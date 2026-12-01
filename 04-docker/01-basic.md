# Basic Docker Interview Questions

## 1. What is a Docker image and a container?

A Docker image is an immutable package containing the application code, runtime,
libraries, dependencies, and filesystem required to run an application.

A container is a running instance of an image.

```text
Dockerfile -> docker build -> Image -> docker run -> Container
```

### Example

Build an image:

```bash
docker build -t food-backend:1.0 .
```

Run two containers from the same image:

```bash
docker run -d --name food-api-1 -p 3001:3000 food-backend:1.0
docker run -d --name food-api-2 -p 3002:3000 food-backend:1.0
```

Both containers use the same application image, but each container has its own
processes, network, and writable container layer.

### Image vs container

| Feature | Image | Container |
|---|---|---|
| State | Read-only package | Running or stopped instance |
| Created with | `docker build` | `docker run` |
| Contains | Application and dependencies | Image plus runtime state |
| Can have multiple copies | Stored as one image | Many containers can use it |

**Easy way to remember:** Image is the packaged application. Container is the
running application.

## 2. What is a Dockerfile?

A Dockerfile is a text file containing ordered instructions that Docker uses to
build an image.

### Example

```dockerfile
FROM node:24-bookworm-slim

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY src ./src
COPY tsconfig.json ./
RUN npm run build

EXPOSE 3000
CMD ["npm", "start"]
```

### What happens during the build?

1. `FROM` selects the base Node.js image.
2. `WORKDIR` selects `/app` inside the image.
3. `COPY` adds dependency files.
4. `RUN npm ci` installs exact locked dependencies.
5. The source is copied and compiled.
6. `CMD` defines the default startup command.

Build it with:

```bash
docker build -t food-backend:1.0 .
```

The Dockerfile makes builds repeatable in developer machines and CI systems.

## 3. What is the difference between `RUN` and `CMD`?

`RUN` executes while Docker builds the image. `CMD` executes when a container
starts from that image.

### Example

```dockerfile
RUN npm ci
RUN npm run build

CMD ["npm", "start"]
```

`npm ci` and `npm run build` run once during `docker build`. `npm start` runs every
time Docker starts a new container.

### Key differences

| Feature | `RUN` | `CMD` |
|---|---|---|
| Execution time | Image build | Container startup |
| Main purpose | Install or build | Start the application |
| Result | Saved in an image layer | Runs as a container process |
| Number allowed | Multiple | Only the final `CMD` is used |

**Easy way to remember:** `RUN` prepares the image. `CMD` starts the container.

## 4. What does `EXPOSE` do?

`EXPOSE` documents the network port that the application expects to use inside the
container.

```dockerfile
EXPOSE 3000
```

It does not publish the port to the host and does not create a firewall rule.

### Example

Publish host port 8080 to container port 3000:

```bash
docker run -d -p 8080:3000 food-backend:1.0
```

The application is then available at:

```text
http://localhost:8080
```

If `EXPOSE 3000` is missing, the application can still work. You can still use
`-p 8080:3000`. `EXPOSE` mainly provides documentation and metadata.

**Easy way to remember:** `EXPOSE` documents the container port. `-p` publishes it.

## 5. What is a named volume?

A named volume is persistent storage created and managed by Docker. Its data exists
outside the container's writable layer, so it can survive container removal.

### Example with MongoDB

```bash
docker volume create food-mongo-data

docker run -d \
  --name mongodb \
  -v food-mongo-data:/data/db \
  mongo:8.0
```

MongoDB writes to `/data/db`, but Docker stores the data in
`food-mongo-data` on the host.

Remove and recreate the container:

```bash
docker rm -f mongodb

docker run -d \
  --name mongodb \
  -v food-mongo-data:/data/db \
  mongo:8.0
```

The database data remains because the same volume is attached again.

### Useful commands

```bash
docker volume ls
docker volume inspect food-mongo-data
docker volume rm food-mongo-data
```

**Warning:** Removing the volume can permanently remove its data. Volumes still
need backups.

## 6. What is a bind mount?

A bind mount maps an existing host file or directory into a container.

### Example

```bash
docker run -d \
  --name food-frontend \
  -v ./src:/app/src \
  food-frontend:dev
```

Changes made in the host `./src` directory immediately appear in `/app/src` inside
the container.

### Bind mount vs named volume

| Feature | Bind mount | Named volume |
|---|---|---|
| Source | Exact host path | Docker-managed storage |
| Common use | Source code and local configuration | Database and application data |
| Portability | Lower | Higher |
| Host access | Direct | Through Docker volume location |

Bind mounts are widely used in development. Named volumes are usually better for
persistent application data.

## 7. What are bridge, host, and overlay networks?

Docker network drivers control how containers communicate with other containers,
the host, and services on other machines.

### Bridge network

A bridge network connects isolated containers on one Docker host.

```bash
docker network create food-network

docker run -d --name mongodb --network food-network mongo:8.0
docker run -d --name backend --network food-network -p 3005:3000 food-backend
```

The backend connects using the container name:

```text
mongodb://mongodb:27017/food
```

Best for: applications with multiple containers on one machine.

### Host network

The container shares the host's network namespace.

```bash
docker run -d --network host food-backend
```

If the application listens on port 3000, it directly uses host port 3000. The `-p`
option is not used. Host networking reduces isolation and can cause port conflicts.

Best for: special cases requiring direct host network access.

### Overlay network

An overlay network connects Docker Swarm services across multiple hosts.

```bash
docker network create --driver overlay --attachable food-network
```

Best for: Docker Swarm applications running on multiple machines.

### Key differences

| Feature | Bridge | Host | Overlay |
|---|---|---|---|
| Machines | One | One | Multiple |
| Separate container network | Yes | No | Yes |
| Port publishing | Required for host access | Not used | Depends on service exposure |
| Common use | Docker Compose | Direct host networking | Docker Swarm |

**Easy way to remember:** Bridge means containers on one machine. Host means the
container uses the machine's network. Overlay means containers across machines.

## 8. What is Docker Compose?

Docker Compose defines and manages a multi-container application in a YAML file.
It can configure services, networks, volumes, environment variables, and health
checks together.

### Example

```yaml
services:
  backend:
    image: food-backend:1.0
    ports:
      - "3005:3000"
    environment:
      MONGO_URI: mongodb://mongodb:27017/food
    depends_on:
      - mongodb

  mongodb:
    image: mongo:8.0
    volumes:
      - food-mongo-data:/data/db

volumes:
  food-mongo-data:
```

Start the application:

```bash
docker compose up -d
```

### Useful commands

```bash
docker compose ps
docker compose logs -f
docker compose stop
docker compose down
```

Compose is widely used for local development, testing, and simpler single-host
deployments. It is not a complete multi-node orchestrator like Kubernetes.
