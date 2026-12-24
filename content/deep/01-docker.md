## Containers and virtual machines
### The problem containers solve
"It works on my machine" happens because machines differ in library versions, settings and installed tools. A container packages the application with everything it needs, so it behaves the same on a laptop, in testing and in production.

### Virtual machines
A **hypervisor** gives each VM virtual hardware, and each runs a full operating system with its own kernel. Isolation is strong, but images are gigabytes and booting takes a while.

### Containers
A container is an ordinary process that the kernel isolates:
- **Namespaces** give it its own view of processes, network, mounts and users.
- **cgroups** limit its CPU and memory.
- A **layered filesystem** supplies its files.

Because no extra kernel boots, containers start quickly and many fit on one host. On Windows and macOS, Docker runs a small Linux VM and puts containers inside it.

### Trade-off
A shared kernel means a kernel vulnerability affects all containers, so untrusted workloads are often placed in separate VMs.

## Images, containers and registry
### Image
A read-only stack of layers plus metadata (default command, environment, ports). It is identified by `name:tag` and, exactly, by a content **digest**.

### Container
An image plus a thin writable layer and a running process. Deleting the container throws that layer away.

### Registry
Docker Hub, GitHub's registry or a private one. `pull` downloads, `push` uploads, and only missing layers are transferred.

### Daily commands
```bash
docker images            # list images
docker ps -a             # all containers
docker exec -it web1 sh  # a shell inside
docker inspect web1      # full details
docker system prune      # remove unused things
```

### Lifecycle
created → running → stopped → removed. A container stops when its main process exits, which surprises people running a command that finishes immediately.

## Dockerfile and layer caching
### Main instructions
`FROM` base, `WORKDIR` folder, `COPY` files, `RUN` build-time command, `ENV` variables, `EXPOSE` documentation, `USER` identity, `ENTRYPOINT` and `CMD` what runs.

### Caching rule
Docker reuses a layer if the instruction and its inputs are unchanged; after the first change, everything below is rebuilt. So copy `pom.xml` and download dependencies before copying the source.

### Exec versus shell form
`["java","-jar","app.jar"]` makes Java process 1, so it receives the stop signal and shuts down cleanly. The shell form wraps it in `sh`, which may swallow the signal.

### Keep the context small
A `.dockerignore` excludes `.git`, `target` and secrets from the build.

## Multi-stage builds
### Why
Building needs compilers, package managers and source code; running needs only the result. Shipping all of it makes big images with more vulnerabilities.

### How
Several `FROM` lines define stages. `COPY --from=build` picks files out of an earlier one. Only the last stage becomes the image.

### Java tips
Use a JRE base, or build a custom runtime with `jlink`. Spring Boot can also build layered images without a Dockerfile using `mvn spring-boot:build-image`, which puts rarely changing libraries in their own layer so rebuilds and pushes are small.

### Also useful for
Running tests in one stage, and producing debug and production targets from one file with `docker build --target`.

## Volumes and bind mounts
### Three kinds of mount
- **Volume:** managed by Docker, the right choice for databases.
- **Bind mount:** a host directory appears in the container, great for live code editing.
- **tmpfs:** in memory only, for temporary secrets.

### Behaviour
Data in a volume survives removing and replacing the container. `docker compose down -v` deletes volumes, so be careful.

### Backup
Run a temporary container that mounts the volume and writes an archive, or better, use the database's own dump tool.

### Permissions
A non-root process needs ownership of the mounted folder, a frequent cause of "permission denied".

## Networking and ports
### Network types
`bridge` (default, private network on one host), `host` (share the host's network), `none`, and `overlay` for multi-host.

### Name resolution
On a **user-defined** bridge network Docker provides DNS, so `db:5432` works. The default bridge does not.

### localhost trap
Inside a container, `localhost` is the container itself. Use the service name, or `host.docker.internal` to reach the host on Docker Desktop.

### Publishing
`-p 8080:80` maps host to container. `-p 127.0.0.1:5432:5432` exposes a database only to your machine, which is safer.

## Docker Compose
### What it gives
One file describing services, networks and volumes, started with `docker compose up -d` and removed with `docker compose down`.

### Useful features
`build` or `image`, `environment` and `.env` files, `depends_on` with health conditions, `restart` policies, `profiles` for optional services, and `logs -f` to follow output.

### Where it fits
Excellent for development, CI and small single-host deployments. For many hosts, self-healing and rolling updates, use Kubernetes.

### Kubernetes in one paragraph
Its smallest unit is a **Pod**. A **Deployment** keeps the desired number running and rolls out updates, a **Service** gives a stable name, and **probes** decide when to restart or send traffic.

## Image security and good practice
### Checklist
- Small, trusted, maintained base image, pinned by version or digest.
- Run as a non-root `USER`.
- No secrets in `ENV`, `ARG` or copied files; use runtime secrets or build secret mounts.
- Scan in CI and rebuild regularly to pick up patches.
- Drop capabilities and use a read-only filesystem where possible.
- Never mount the Docker socket into an untrusted container: it grants control of the host.

### Operations
Log to standard output, add a health check, set memory limits, and handle the stop signal. The JVM respects container memory limits; tune with `-XX:MaxRAMPercentage`.
