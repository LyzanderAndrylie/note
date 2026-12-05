# Docker: Containers, Images, Compose & DinD

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Dec 5, 2026                |
| Last Updated  | Dec 5, 2026                |

## References

- [Docker Official Documentation: Overview](https://docs.docker.com/get-started/docker-overview/): Client-server architecture, images, containers, and registries
- [Dockerfile Reference](https://docs.docker.com/reference/dockerfile/): Instructions, BuildKit mount types, multi-stage builds, and exec vs shell form
- [Docker Build Cache & Optimization](https://docs.docker.com/build/cache/): Layer caching mechanics, cache invalidation, and external registry caches
- [Docker Storage Overview](https://docs.docker.com/engine/storage/): OverlayFS copy-on-write, named volumes, bind mounts, and `tmpfs` mounts
- [Docker Networking Overview](https://docs.docker.com/engine/network/): Bridge, host, none, and overlay network drivers and container DNS
- [Docker Compose Specification](https://docs.docker.com/reference/compose-file/): Declarative multi-container stacks, healthchecks, profiles, and `develop.watch`
- [GitLab CI/CD: Use Docker to Build Docker Images](https://docs.gitlab.com/ci/docker/using_docker_build/): Docker-in-Docker (DinD), socket binding (DooD), and daemonless builders in CI
- [kubernetes.md](../kubernetes/kubernetes.md): Container orchestration across clusters once workloads outgrow single-host Docker
- [ci_cd.md](../tools/gitlab/ci_cd.md): Running Docker builds and `services` inside GitLab CI/CD pipelines
- [actions.md](../tools/github/actions.md): Building and pushing container images in GitHub Actions workflows
- [tmpfs_and_ramfs.md](../linux/tmpfs_and_ramfs.md): In-memory filesystems and the default 64 MiB `/dev/shm` container limit
- [error_handling_signals_and_jobs.md](../linux/bash/error_handling_signals_and_jobs.md): PID 1 signal handling (`SIGTERM` / `SIGKILL`) during `docker stop`

## Description

**Docker** packages an application and all of its dependencies into a portable, isolated unit called a **container** that runs identically across developer laptops, CI runners, and production servers. Instead of virtualizing an entire guest operating system like a virtual machine, Docker leverages Linux kernel primitives to run lightweight, isolated processes directly on the host kernel.

## Concepts

### 1. How Docker Works: Architecture & Linux Primitives

Docker is a **client-server platform** that uses Linux kernel features to isolate processes rather than booting a separate OS kernel per workload.

- **Client-Server Architecture**:
  - **`docker` CLI**: Translates commands (`docker run`, `docker build`) into REST API calls sent over a Unix socket (`/var/run/docker.sock`) or TCP/TLS endpoint (`DOCKER_HOST`).
  - **`dockerd` (Docker Daemon)**: Manages images, networks, volumes, and build pipelines, delegating container lifecycle management to `containerd`.
  - **`containerd` & `runc`**: `containerd` pulls images and manages container supervision; `runc` is the low-level **OCI (Open Container Initiative)** runtime that actually creates the Linux namespaces, applies cgroups, and spawns the container process.
- **Containers vs Virtual Machines**:
  - **VMs** run a hypervisor plus a full guest OS kernel per instance (gigabytes of RAM/disk, tens of seconds to boot).
  - **Containers** share the **host Linux kernel** and isolate only user-space processes (megabytes of overhead, millisecond startup). On macOS and Windows, Docker Desktop / Colima / OrbStack runs a lightweight Linux VM transparently under the hood.
- **Core Linux Kernel Primitives**:
  - **Namespaces** (what a process can _see_): `pid` (process tree), `net` (network interfaces/ports), `mnt` (filesystem mount points), `uts` (hostname), `ipc` (shared memory), `user` (UID/GID mapping), and `cgroup` (cgroup hierarchy view).
  - **cgroups v2** (what a process can _use_): Enforces hard and soft caps on CPU, memory, block I/O, and max PIDs so one container cannot starve the host.
  - **Union Filesystem (`overlay2`)**: Merges read-only image layers (`lowerdir`) with a per-container writable layer (`upperdir`) into a single unified root filesystem (`merged`).

#### Interaction

```mermaid
flowchart LR
    CLI["docker CLI"] -->|"REST API<br>(/var/run/docker.sock)"| Daemon["dockerd"]
    Daemon -->|"gRPC"| Containerd["containerd"]
    Containerd -->|"OCI spec"| Runc["runc"]
    Runc -->|"clone() + namespaces + cgroups"| Proc["Container Process<br>(Isolated on Host Linux Kernel)"]
```

---

### 2. Docker Images: Layers, Copy-on-Write & Registries

A **Docker image** is an immutable, read-only template containing the application filesystem and runtime metadata (default command, environment variables, working directory, user). A **container** is a runnable instance of an image.

- **Layered Filesystem & Copy-on-Write (CoW)**:
  - An image consists of stacked, read-only filesystem diffs (**layers**), each identified by a SHA-256 content digest.
  - When a container starts, Docker mounts a thin, **ephemeral writable layer** on top of the image's read-only layers via `overlay2`.
  - Multiple containers started from the same image share the read-only layers in memory and on disk. If a container modifies an existing file, `overlay2` copies the file up into the writable layer first (**Copy-on-Write**) and mutates the copy; removing the container deletes its writable layer.
- **Image References, Tags & Digests**:
  - Full format: `[registry/][namespace/]repository[:tag|@sha256:digest]` (e.g., `ghcr.io/org/api:1.4.2`, or `nginx:1.27-alpine` which defaults to `docker.io/library/`).
  - **Tags are mutable pointers**: `python:3.12` or `latest` can be overwritten with a newer build at any time.
  - **Digests are immutable**: Pinning `python:3.12-slim@sha256:...` guarantees byte-for-byte identical images across builds and environments.
- **Multi-Architecture Images**:
  - An OCI **image index** (manifest list) groups architecture-specific images (`linux/amd64`, `linux/arm64`) under one tag so `docker pull` automatically fetches the variant matching the host CPU.

#### Interaction

```mermaid
flowchart TB
    subgraph ContainerA["Container A"]
        WA["Writable Layer A<br>(Ephemeral CoW upperdir)"]
    end
    subgraph ContainerB["Container B"]
        WB["Writable Layer B<br>(Ephemeral CoW upperdir)"]
    end
    subgraph Image["Shared Read-Only Image Layers (lowerdir)"]
        L3["Layer 3: COPY ./app /app"]
        L2["Layer 2: RUN pip install -r requirements.txt"]
        L1["Layer 1: FROM python:3.12-slim"]
    end
    WA --> L3
    WB --> L3
    L3 --> L2 --> L1
```

---

### 3. Dockerfile & Build Steps: Caching, Instructions & Multi-Stage Builds

A **Dockerfile** is a declarative recipe for building an image. **BuildKit** (Docker's default builder) parses the Dockerfile into a dependency graph of **build steps**, executing independent stages in parallel and caching step outputs.

#### a. Core Instructions & Common Traps

| Instruction   | Build vs Runtime | Behavior & Gotchas                                                                                             |
| :------------ | :--------------- | :------------------------------------------------------------------------------------------------------------- |
| `FROM`        | Build            | Sets the base image and begins a new build stage (`FROM golang:1.23 AS builder`)                               |
| `WORKDIR`     | Build + Runtime  | Sets working directory for subsequent instructions and container startup; creates it if missing                |
| `ARG`         | Build only       | Build-time variable (`--build-arg`); **not** present in running containers (still visible in image history)    |
| `ENV`         | Build + Runtime  | Environment variable persisted into the final image and running container                                      |
| `COPY`        | Build            | Copies local files/directories (or files from another stage via `--from=builder`) into the image               |
| `ADD`         | Build            | Like `COPY`, but also auto-extracts local `.tar` archives and fetches remote URLs; prefer `COPY` unless needed |
| `RUN`         | Build            | Executes a command during build and commits filesystem changes as a new layer                                  |
| `USER`        | Build + Runtime  | Switches the UID/GID for subsequent `RUN` steps and the container's runtime process                            |
| `EXPOSE`      | Metadata only    | Documents the port the app listens on; does **not** publish the port to the host (`-p` does)                   |
| `ENTRYPOINT`  | Runtime          | Fixed executable run when the container starts; `docker run <image> <args>` appends `<args>` to it             |
| `CMD`         | Runtime          | Default command (if no `ENTRYPOINT`) or default arguments passed to `ENTRYPOINT`; overridden by CLI args       |
| `HEALTHCHECK` | Runtime          | Command Docker runs periodically to mark the container `healthy` or `unhealthy`                                |

- **Exec Form vs Shell Form (`ENTRYPOINT` / `CMD`)**:
  - **Always prefer JSON exec form** (`CMD ["./server", "--port", "8080"]`): runs `./server` directly as **PID 1**, so `SIGTERM` from `docker stop` reaches your app immediately.
  - **Shell form** (`CMD ./server --port 8080`) wraps the command in `/bin/sh -c "..."`. `/bin/sh` becomes PID 1 and often does **not** forward `SIGTERM` to child processes, causing a 10-second hang followed by `SIGKILL` (see [error_handling_signals_and_jobs.md](../linux/bash/error_handling_signals_and_jobs.md)).

#### b. Build Steps & Layer Cache Invalidation

- **How Cache Matching Works**: For each step, BuildKit checks whether a cached layer exists with the exact same **parent layer**, **instruction string**, and (for `COPY`/`ADD`) **file checksums + metadata**.
- **Cascade Invalidation**: The moment one step misses the cache, **every subsequent step in that stage re-executes**.
- **Ordering Rule (Least Volatile → Most Volatile)**:
  1. Base image (`FROM`) and system packages.
  2. Dependency lockfiles (`package-lock.json`, `go.sum`, `pyproject.toml`) + dependency install (`RUN npm ci` / `go mod download`).
  3. Application source code (`COPY . .`) and compilation.
- **`.dockerignore`**: Place a `.dockerignore` file next to the Dockerfile (excluding `.git`, `node_modules`, `.venv`, build artifacts, and `.env` files) to shrink the build context sent to BuildKit and prevent irrelevant file edits from busting `COPY . .` cache.
- **BuildKit Mounts**:
  - `--mount=type=cache,target=/root/.cache/pip`: Persists package manager caches across builds without bloating the image layer.
  - `--mount=type=secret,id=npmrc,target=/root/.npmrc`: Exposes build-time credentials only during that single `RUN` step so secrets are never written into image layers.

#### c. Multi-Stage Builds

Multi-stage builds use multiple `FROM` statements in one Dockerfile so heavy compilers, SDKs, and build tools stay in throwaway builder stages while only the compiled artifact is copied into a minimal runtime image (`distroless`, `alpine`, or `scratch`).

#### Interaction

```mermaid
flowchart LR
    Ctx["Build Context<br>(Filtered by .dockerignore)"] --> S1["Stage 1: builder<br>(golang:1.23-alpine)"]
    S1 -->|"1. COPY go.mod go.sum<br>2. RUN go mod download (Cached)"| S1B["3. COPY . .<br>4. RUN go build -o /out/app"]
    S1B -->|"COPY --from=builder /out/app"| S2["Stage 2: runtime<br>(gcr.io/distroless/static-debian12:nonroot)"]
    S2 --> Img["Final Image<br>(~15 MB, no shell or compiler)"]
```

```dockerfile
# syntax=docker/dockerfile:1

# --- Stage 1: Build ---
FROM golang:1.23-alpine AS builder
WORKDIR /src

# Copy dependency manifests first to maximize layer cache hits
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

# Copy application source and compile a static binary
COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/server ./cmd/server

# --- Stage 2: Minimal Runtime ---
FROM gcr.io/distroless/static-debian12:nonroot AS runtime
WORKDIR /app
COPY --from=builder /out/server /app/server

EXPOSE 8080
USER nonroot:nonroot
ENTRYPOINT ["/app/server"]
```

```shell
# Build for local architecture
docker build -t my-api:1.0.0 .

# Build with a build-time secret (never stored in image layers)
docker build --secret id=netrc,src=$HOME/.netrc -t my-api:1.0.0 .

# Build and push a multi-architecture image using BuildKit (buildx)
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t ghcr.io/org/my-api:1.0.0 \
  --push .
```

---

### 4. Container Lifecycle, Storage & Networking

Containers are designed to be **ephemeral and stateless**; persistent data and inter-container communication are wired explicitly through mounts and networks.

#### a. Lifecycle & Essential CLI

- **State Transitions**: `created` (`docker create`) → `running` (`docker start` / `docker run`) → `paused` (`docker pause`) or `exited` (`docker stop` / process exit) → `removed` (`docker rm`).
- **Graceful Shutdown**: `docker stop` sends `SIGTERM` to PID 1, waits 10 seconds (configurable via `-t`), and sends `SIGKILL` if the process has not exited. `docker kill` sends `SIGKILL` immediately.

```shell
# Run detached with port mapping, env var, memory cap, and auto-restart
docker run -d --name api \
  -p 127.0.0.1:8080:8080 \
  -e APP_ENV=production \
  --memory=512m --cpus=1.0 \
  --restart=unless-stopped \
  my-api:1.0.0

# Inspect, debug, and clean up
docker ps -a                          # List running and stopped containers
docker logs -f --tail 100 api         # Stream container stdout/stderr
docker exec -it api /bin/sh           # Open an interactive shell inside a running container
docker stats                          # Live CPU, memory, network, and I/O usage
docker inspect api                    # Full JSON metadata (IP, mounts, env, health)
docker system df                      # Disk usage by images, containers, volumes, build cache
docker system prune -f                # Remove stopped containers, unused networks, dangling images
```

#### b. Storage Mounts

| Mount Type        | Syntax (`--mount` / `-v`)                | Where Data Lives                              | Best For                                                                   |
| :---------------- | :--------------------------------------- | :-------------------------------------------- | :------------------------------------------------------------------------- |
| **Named Volume**  | `-v pgdata:/var/lib/postgresql/data`     | Managed by Docker (`/var/lib/docker/volumes`) | Databases, stateful app data, CI caches; fastest I/O on macOS/Windows VMs  |
| **Bind Mount**    | `-v "$(pwd)/src:/app/src:ro"`            | Specific host filesystem path                 | Local dev hot-reload, injecting host config files (`:ro` for read-only)    |
| **`tmpfs` Mount** | `--tmpfs /tmp:rw,noexec,nosuid,size=64m` | Host RAM only (never hits disk)               | Ephemeral secrets, scratch files; wiped automatically when container stops |

> [!NOTE]
> Containers default to a **64 MiB** `tmpfs` at `/dev/shm`. Workloads using POSIX shared memory (PyTorch DataLoaders, Chromium/Playwright, PostgreSQL parallel workers) can fail with `No space left on device` or `SIGBUS` unless enlarged via `--shm-size=1g` (see [tmpfs_and_ramfs.md](../linux/tmpfs_and_ramfs.md)).

#### c. Networking Drivers

| Network Driver            | Scope       | Container DNS? | Behavior & Use Case                                                                 |
| :------------------------ | :---------- | :------------- | :---------------------------------------------------------------------------------- |
| **Default `bridge`**      | Single host | No (IP only)   | Legacy default network; containers cannot resolve each other by name                |
| **User-Defined `bridge`** | Single host | Yes (by name)  | Recommended default; automatic DNS (`api` → `postgres:5432`) and network isolation  |
| **`host`**                | Single host | N/A            | Removes network isolation; container binds directly to host interfaces (Linux only) |
| **`none`**                | Single host | No             | Loopback (`lo`) only; air-gapped batch jobs or security-sensitive transforms        |
| **`overlay`**             | Multi-host  | Yes            | VXLAN tunnel connecting containers across Docker Swarm nodes                        |

> [!WARNING]
> Binding `-p 8080:80` exposes port `8080` on `0.0.0.0` (all interfaces) and Docker's `iptables` rules can bypass host firewalls like `ufw`. Bind to localhost (`-p 127.0.0.1:8080:80`) whenever a service should not be publicly reachable.

---

### 5. Docker Compose: Multi-Container Stacks

**Docker Compose** (`docker compose` V2 plugin) defines and runs multi-container applications from a single declarative `compose.yaml` file (formerly `docker-compose.yml`).

- **Automatic Wiring**: Running `docker compose up` creates a dedicated **user-defined bridge network** for the project so every service reaches other services using its YAML service name as the hostname (e.g., `postgres:5432`, `redis:6379`).
- **Startup Ordering vs Readiness**:
  - `depends_on: [db]` only waits for the `db` container to _start_, not for PostgreSQL to finish initializing.
  - Pair `depends_on` with `condition: service_healthy` and a `healthcheck:` on the dependency so the app waits until the database is actually accepting queries.
- **Workflow Features**:
  - **Environment files**: Compose automatically loads `.env` in the project directory for `${VAR}` interpolation; use `env_file:` to inject variables into a container's runtime environment.
  - **Overrides & Merging**: Compose automatically merges `compose.override.yaml` on top of `compose.yaml` for local dev, or accepts explicit stacks (`docker compose -f compose.yaml -f compose.prod.yaml up -d`).
  - **`profiles`**: Mark optional services (e.g., `pgadmin`, seeders, observability stacks) with `profiles: [debug]` so they only start when invoked with `--profile debug`.
  - **`develop.watch`**: Replaces brittle bind-mount hacks with declarative file sync (`action: sync`) or automatic rebuilds (`action: rebuild`) via `docker compose watch`.

#### Interaction

```mermaid
flowchart LR
    Host["Host Browser<br>(localhost:8080)"] -->|"127.0.0.1:8080 -> 8080"| API["Service: api"]
    subgraph Net["Compose Network: app_default (Internal DNS)"]
        API -->|"postgres:5432"| DB["Service: postgres<br>(healthcheck: pg_isready)"]
        API -->|"redis:6379"| Redis["Service: redis"]
    end
    DB --- Vol["Named Volume: pgdata"]
```

```yaml
# compose.yaml
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "127.0.0.1:8080:8080"
    environment:
      DATABASE_URL: postgres://app:${POSTGRES_PASSWORD:-devpass}@postgres:5432/appdb
      REDIS_URL: redis://redis:6379/0
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
    restart: unless-stopped

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-devpass}
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 5s
      timeout: 3s
      retries: 10

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--save", "", "--appendonly", "no"]

  pgadmin:
    image: dpage/pgadmin4:8
    profiles: ["debug"]
    ports:
      - "127.0.0.1:5050:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@local.dev
      PGADMIN_DEFAULT_PASSWORD: admin

volumes:
  pgdata:
```

```shell
docker compose up -d --build          # Build images and start all default services
docker compose --profile debug up -d  # Include optional 'debug' profile services
docker compose logs -f api            # Follow logs for a single service
docker compose exec postgres psql -U app -d appdb
docker compose down                   # Stop and remove containers + networks (keeps named volumes)
docker compose down -v                # Also delete named volumes (destructive)
```

---

### 6. Docker-in-Docker (DinD), DooD & Daemonless CI Builds

CI/CD runners (GitLab Runner, Kubernetes runners, Jenkins agents) execute jobs **inside containers**—which creates a chicken-and-egg problem when a job itself needs to build a Docker image or run `docker compose` integration tests. There are three standard patterns, each with distinct security and caching trade-offs.

| Approach                                                 | How It Works                                                                          | Requires `--privileged`? | Layer Cache Reuse                 | Can Run `docker compose`?  | Security Risk                                                  |
| :------------------------------------------------------- | :------------------------------------------------------------------------------------ | :----------------------- | :-------------------------------- | :------------------------- | :------------------------------------------------------------- |
| **DinD (Docker-in-Docker)**                              | Runs an isolated `dockerd` inside a sidecar container (`docker:27-dind`) over TCP+TLS | **Yes**                  | Cold per job (use registry cache) | Yes                        | High (`privileged` container can escape to host)               |
| **DooD (Docker-out-of-Docker)**                          | Mounts host's `/var/run/docker.sock` into the job container                           | No                       | Warm (shares host daemon cache)   | Yes (with path caveats)    | **Critical** (root-equivalent control over host Docker daemon) |
| **Daemonless / Rootless (`buildkitd`, Buildah, Kaniko)** | Builds OCI images in userspace without `dockerd`                                      | **No**                   | Registry cache or PVC cache       | No (image build/push only) | **Low** (best for multi-tenant Kubernetes CI)                  |

#### a. Docker-in-Docker (DinD)

- **Mechanics**: The job container runs only the `docker` CLI (`docker:27`), while a companion **service container** (`docker:27-dind`) runs a full `dockerd` daemon. Both containers share a `/certs` volume so the daemon auto-generates TLS certificates and the CLI connects securely over `tcp://docker:2376`.
- **Pros**: Clean, isolated daemon per job; no container name or port collisions between concurrent CI jobs; bind mounts inside the job work as expected within the job's DinD filesystem.
- **Cons**: Requires `--privileged` on the runner; starts with an empty layer cache on every job unless paired with external registry caching (`--cache-from` / `--cache-to`).

#### b. Docker-out-of-Docker (DooD / Socket Binding)

- **Mechanics**: The host's `/var/run/docker.sock` is bind-mounted into the CI container (`-v /var/run/docker.sock:/var/run/docker.sock`). Containers started by the job are actually **sibling containers** on the host daemon, not nested children.
- **Pros**: Zero nested storage-driver overhead; immediately reuses the host's cached layers and images.
- **Cons**:
  - **Host root equivalent**: Any job that can talk to the host socket can run `docker run -v /:/host ...` and read/modify the entire host filesystem. Never use DooD on untrusted or multi-tenant runners.
  - **Bind-mount path mismatch**: `-v $(pwd)/app:/app` tells the _host_ daemon to mount `$(pwd)/app` from the **host's** filesystem, which usually does not exist or points to the wrong directory.
  - **Concurrency collisions**: Parallel jobs share the same daemon namespace (container names, networks, ports).

#### c. Daemonless & Rootless Builders

- **Mechanics**: Tools like **Rootless BuildKit** (`moby/buildkit:rootless`), **Buildah**, or **Kaniko** parse Dockerfiles and push OCI images directly to a registry in userspace without a privileged daemon.
- **Best For**: Building and pushing images inside locked-down Kubernetes CI clusters where `--privileged` and host socket mounts are forbidden.

#### Interaction

```mermaid
flowchart TB
    subgraph DinD["DinD (Isolated Sidecar Daemon)"]
        Job1["CI Job Container<br>(docker CLI)"] -->|"TCP + TLS :2376"| Sidecar["docker:dind Service<br>(Privileged dockerd)"]
        Sidecar --> Nested["Nested Build / Containers"]
    end

    subgraph DooD["DooD (Host Socket Mount)"]
        Job2["CI Job Container<br>(docker CLI)"] -->|"/var/run/docker.sock"| HostD["Host dockerd"]
        HostD --> Sibling["Sibling Container on Host"]
    end

    subgraph Daemonless["Daemonless / Rootless BuildKit"]
        Job3["CI Job Container<br>(buildctl / buildah)"] -->|"Userspace OCI build"| Reg["Container Registry"]
    end
```

```yaml
# GitLab CI example: DinD with TLS + BuildKit registry layer cache
build-image:
  stage: build
  image: docker:27
  services:
    - docker:27-dind
  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_CERTDIR: "/certs"
    DOCKER_TLS_VERIFY: "1"
    DOCKER_CERT_PATH: "/certs/client"
  before_script:
    - docker login -u "$CI_REGISTRY_USER" -p "$CI_JOB_TOKEN" "$CI_REGISTRY"
  script:
    - docker buildx create --use
    - docker buildx build
      --cache-from type=registry,ref=$CI_REGISTRY_IMAGE:buildcache
      --cache-to type=registry,ref=$CI_REGISTRY_IMAGE:buildcache,mode=max
      -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
      --push .
```

---

### 7. Security Best Practices & Production Gotchas

Hardening containers reduces blast radius if an application vulnerability is exploited and prevents common operational outages.

- **Run as Non-Root**: Containers run as `root` (`UID 0`) by default. Always create and switch to an unprivileged `USER` in the Dockerfile (or use `nonroot` distroless images).
- **Drop Capabilities & Lock the Root Filesystem**:
  - Strip all Linux capabilities and add back only what is strictly required: `--cap-drop=ALL --cap-add=NET_BIND_SERVICE`.
  - Mount the container root filesystem read-only (`--read-only`) with explicit writable `--tmpfs /tmp` mounts so attackers cannot drop binaries or modify scripts.
- **Never Bake Secrets into Images**:
  - Deleting a secret in a later `RUN rm` step does **not** remove it—it remains in the earlier read-only layer and `docker history`.
  - Use BuildKit `--mount=type=secret` at build time and runtime secret mounts / environment injection at run time.
- **Prevent Disk Exhaustion from Logs**:
  - The default `json-file` logging driver has **no size limit** by default; a chatty container can fill the host disk. Configure daemon-wide or per-container rotation (`--log-opt max-size=10m --log-opt max-file=3`).
- **Handle PID 1 & Zombie Processes**:
  - Use JSON exec form for `ENTRYPOINT`/`CMD` so your process receives `SIGTERM`. If your app spawns subprocesses without reaping them, pass `--init` (which injects lightweight `tini` as PID 1).
- **Set Resource Limits & Pin Base Images**:
  - Always set `--memory`, `--cpus`, and `--pids-limit` in production (or Kubernetes `resources.limits`) to stop memory leaks or fork bombs from taking down the host.
  - Pin base images to specific versions/digests and scan them in CI with `docker scout cves` or `trivy image`.

```shell
# Hardened container run example
docker run -d --name api \
  --init \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop=ALL \
  --security-opt no-new-privileges:true \
  --memory=512m --cpus=1.0 --pids-limit=100 \
  --log-opt max-size=10m --log-opt max-file=3 \
  -p 127.0.0.1:8080:8080 \
  my-api:1.0.0
```
