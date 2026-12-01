# Intermediate Docker Interview Questions

## 1. Why use a multi-stage build?

A multi-stage build uses separate Dockerfile stages for building and running an
application. Only the required runtime files are copied into the final image.

### Example

```dockerfile
FROM node:24-bookworm-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:24-bookworm-slim AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --from=build /app/dist ./dist
USER node
CMD ["node", "dist/server.js"]
```

The build stage contains source code and development tools. The runtime stage
contains only production dependencies and compiled output.

### Benefits

- Smaller final image.
- Fewer unnecessary tools and packages.
- Reduced attack surface.
- Separate build and runtime dependencies.
- Faster image transfer and deployment.

**Easy way to remember:** Build everything in the first stage. Run only what is
required in the final stage.

## 2. How does Docker build caching work?

Docker can reuse the result of an unchanged Dockerfile instruction. If one step
changes, that step and the steps after it must run again.

### Recommended order

```dockerfile
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build
```

If only `src/server.ts` changes, Docker can reuse the `npm ci` layer because the
dependency files did not change.

### Poor order

```dockerfile
COPY . .
RUN npm ci
```

Any source-code change invalidates the `COPY` layer, so Docker runs `npm ci` again.

**Easy way to remember:** Copy rarely changed dependency files first. Copy
frequently changed source files later.

## 3. What is the difference between `CMD` and `ENTRYPOINT`?

`ENTRYPOINT` defines the main executable. `CMD` defines the default command or
arguments that a user can replace at runtime.

### Example

```dockerfile
ENTRYPOINT ["./migrate"]
CMD ["up"]
```

Default execution:

```bash
docker run migration-image
# Executes: ./migrate up
```

Override the default argument:

```bash
docker run migration-image down
# Executes: ./migrate down
```

### Key differences

| Feature | `ENTRYPOINT` | `CMD` |
|---|---|---|
| Purpose | Main executable | Default command or arguments |
| Easily replaced by command-line arguments | No | Yes |
| Common use | Purpose-built tool container | Application startup defaults |

## 4. What is the difference between `ARG` and `ENV`?

`ARG` provides a value during image build. `ENV` defines an environment variable
that remains in the image and is available when a container runs.

```dockerfile
ARG APP_VERSION
ENV NODE_ENV=production
```

Build with an argument:

```bash
docker build --build-arg APP_VERSION=1.4.0 -t food-backend:1.4.0 .
```

Override an environment variable at runtime:

```bash
docker run -e NODE_ENV=development food-backend:1.4.0
```

### Key differences

| Feature | `ARG` | `ENV` |
|---|---|---|
| Build time | Yes | Yes |
| Runtime | No | Yes |
| Set with | `--build-arg` | `-e` or Compose |
| Safe for secrets | No | No, not when baked into the image |

Use a secret manager or platform secret feature for passwords and tokens.

## 5. Why use a user-defined bridge network?

A user-defined bridge network provides container-name DNS, isolation from unrelated
containers, and easier network management.

### Example

```bash
docker network create food-network
docker run -d --name mongodb --network food-network mongo:8.0
docker run -d --name backend --network food-network food-backend:1.0
```

The backend can use:

```text
mongodb://mongodb:27017/food
```

It does not need the changing MongoDB container IP. MongoDB also does not require a
published host port for backend-to-database communication.

## 6. When should you use a volume or bind mount?

Use a named volume for Docker-managed persistent data. Use a bind mount when a
container must access an exact host file or directory.

| Requirement | Recommended mount |
|---|---|
| MongoDB data | Named volume |
| Local source-code editing | Bind mount |
| Shared application uploads | Named volume or external storage |
| Host configuration file | Read-only bind mount |

### Examples

```bash
# Named volume
docker run -v food-mongo-data:/data/db mongo:8.0

# Bind mount
docker run -v ./src:/app/src food-frontend:dev

# Read-only bind mount
docker run -v ./nginx.conf:/etc/nginx/nginx.conf:ro nginx:alpine
```

## 7. Does Compose `depends_on` mean a service is ready?

No. Basic `depends_on` controls startup order, but a started process may not yet be
ready to accept requests.

### Example

MongoDB may start before the backend but need several more seconds before accepting
connections. Add a health check and application retry logic.

```yaml
services:
  mongodb:
    image: mongo:8.0
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 5s
      timeout: 3s
      retries: 10

  backend:
    image: food-backend:1.0
    depends_on:
      mongodb:
        condition: service_healthy
```

Health checks help during startup. Application retry logic is still required for
temporary database failures after startup.

## 8. How should secrets be provided to containers?

Secrets should be supplied at runtime through a secret manager or the deployment
platform's secret mechanism. Do not copy `.env` files into production images or
write passwords in Dockerfiles.

### Bad example

```dockerfile
ENV DATABASE_PASSWORD=my-password
COPY .env /app/.env
```

The secret can be exposed through the image or its build history.

### Better production approach

CI builds the image without credentials. ECS, Kubernetes, Docker Swarm, or another
deployment platform supplies the secret when the container starts.

```text
AWS Secrets Manager -> ECS task -> DATABASE_PASSWORD -> application process
```

**Easy way to remember:** Build images without secrets. Inject secrets at runtime.
