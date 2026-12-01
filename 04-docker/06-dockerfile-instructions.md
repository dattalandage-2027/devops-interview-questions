# Dockerfile Instruction Interview Questions

```text
choose base -> copy files -> build app -> set runtime user -> start app
   FROM          COPY         RUN            USER             CMD
```

## 1. What is `FROM`?

It chooses the starting image and begins a build stage.

```dockerfile
FROM oven/bun:1.4-alpine AS build
```

This stage already has Bun, so it can install and build the application.

## 2. What is `WORKDIR`?

It sets the current folder for the instructions that follow. Docker creates the
folder if needed.

```dockerfile
WORKDIR /app
```

After this, relative paths such as `COPY . .` use `/app`.

## 3. What is `COPY`?

It copies files from the build context—or another stage—into the image.

```dockerfile
COPY --from=build /app/dist /usr/share/nginx/html
```

That example copies only the built website into the Nginx stage.

## 4. What is the difference between `COPY` and `ADD`?

Use `COPY` for normal files. `ADD` has extra behavior, such as automatically
extracting a local tar archive. Prefer the simpler `COPY` unless you truly need an
`ADD` feature.

## 5. What is `RUN`?

It executes a command while the image is built and saves the result in an image
layer.

```dockerfile
RUN bun install --frozen-lockfile
```

It does not run each time a container starts.

## 6. What is the difference between `ARG` and `ENV`?

- `ARG` is a build-time value.
- `ENV` stays available in the image and running container.

Neither should be used to bake secrets into an image. Give production credentials
to the container securely at runtime.

## 7. What is `USER`?

It chooses the user for later build steps and for the running container.

```dockerfile
USER node
```

Running as a non-root user limits damage if the application is compromised. Make
sure that user can read and write only the paths it needs.

## 8. What is `EXPOSE`?

It documents the port used inside the container. It does not publish that port.

```dockerfile
EXPOSE 3000
```

Use `docker run -p 8080:3000 ...` to publish it on host port 8080.

## 9. What is the difference between `CMD` and `ENTRYPOINT`?

`ENTRYPOINT` sets the main executable. `CMD` provides the default command or
arguments that users can replace more easily.

```dockerfile
ENTRYPOINT ["./migrate"]
CMD ["up"]
```

The default is `./migrate up`; supplying `down` changes the argument.

## 10. What is `LABEL`?

It adds searchable metadata to an image, such as its source repository, version,
or commit ID.

```dockerfile
LABEL org.opencontainers.image.revision="a1b2c3d"
```

This helps trace a running image back to its source.

## 11. What is `VOLUME`?

It marks a path as intended for external data. In practice, Compose or the runtime
configuration often makes the real storage source clearer.

**Example:** Mount `food-mongo-data` at `/data/db` so MongoDB data survives
container replacement.

## 12. What is `HEALTHCHECK`?

It tells Docker how to check whether the application inside a running container is
actually healthy—not merely running.

**Example:** A check calls `/health`. Repeated failures mark the container
unhealthy. The check's command must exist inside the image.

## 13. What are `STOPSIGNAL`, `SHELL`, and `ONBUILD`?

- `STOPSIGNAL` chooses the signal used for graceful shutdown.
- `SHELL` changes the shell used by shell-form instructions.
- `ONBUILD` stores an instruction that runs when another image uses this one as a base.

These are less common. Use them only when the behavior is needed and obvious to
future maintainers.

## 14. Why copy dependency files before source code?

To make caching useful:

```dockerfile
COPY package.json bun.lock ./
RUN bun install --frozen-lockfile
COPY . .
```

Editing application code now reuses the dependency layer. Dependencies are
reinstalled only when their files change.

## 15. Why use exec form for `CMD` and `ENTRYPOINT`?

Exec form starts the program directly, handles arguments clearly, and lets shutdown
signals reach the application correctly.

```dockerfile
CMD ["bun", "server.js"]
```

This is normally better than shell form: `CMD bun server.js`.

## 16. What is `.dockerignore`?

It stops unwanted files from being sent to the builder.

```text
node_modules
.git
dist
coverage
.env
```

This speeds builds and helps keep local dependencies, history, output, and secrets
out of the build context. It is an extra safety layer, not a replacement for proper
secret management.
