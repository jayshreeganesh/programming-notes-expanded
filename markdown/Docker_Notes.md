# Docker Notes - Expanded Edition

> **Docker Containers, Dockerfiles, Multi-Stage Builds, BuildKit, Compose, Networking & Security**  
> Source PDF: [`Docker_Notes_Expanded.pdf`](../Docker_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** Docker, Containers, Dockerfile, Multi-Stage, BuildKit, Compose, Volumes, Bridge Network

## Table of Contents

- [Page 1 — Docker & Container Philosophy](#page-1--docker--container-philosophy)
- [Page 2 — Docker Architecture & Daemon](#page-2--docker-architecture--daemon)
- [Page 3 — Installation & Dev Setup](#page-3--installation--dev-setup)
- [Page 4 — Core Container Lifecycle](#page-4--core-container-lifecycle)
- [Page 5 — Images, Layers & OverlayFS](#page-5--images-layers--overlayfs)
- [Page 6 — Interactive Container Lab](#page-6--interactive-container-lab)
- [Page 7 — Live Container Debugging](#page-7--live-container-debugging)
- [Page 8 — Dockerfile Instructions](#page-8--dockerfile-instructions)
- [Page 9 — Layer Caching Mastery](#page-9--layer-caching-mastery)
- [Page 10 — ENTRYPOINT, CMD & PID 1](#page-10--entrypoint-cmd--pid-1)
- [Page 11 — ENV, ARG & Build Secrets](#page-11--env-arg--build-secrets)
- [Page 12 — .dockerignore & Context](#page-12--dockerignore--context)
- [Page 13 — COPY vs ADD & Workdirs](#page-13--copy-vs-add--workdirs)
- [Page 14 — Tagging & Registries](#page-14--tagging--registries)
- [Page 15 — Multi-Stage Builds](#page-15--multi-stage-builds)
- [Page 16 — Base Image Selection](#page-16--base-image-selection)
- [Page 17 — BuildKit Power Features](#page-17--buildkit-power-features)
- [Page 18 — Multi-Arch Builds (buildx)](#page-18--multi-arch-builds-buildx)
- [Page 19 — Volumes, Binds & tmpfs](#page-19--volumes-binds--tmpfs)
- [Page 20 — Volume Backup & Ops](#page-20--volume-backup--ops)
- [Page 21 — Networking & Service DNS](#page-21--networking--service-dns)
- [Page 22 — Port Mapping & Firewalls](#page-22--port-mapping--firewalls)
- [Page 23 — Compose v2 Basics](#page-23--compose-v2-basics)
- [Page 24 — Compose Health & Startup](#page-24--compose-health--startup)
- [Page 25 — Compose Dev & Profiles](#page-25--compose-dev--profiles)
- [Page 26 — Language Dockerfiles](#page-26--language-dockerfiles)
- [Page 27 — Resource Limits & Restarts](#page-27--resource-limits--restarts)
- [Page 28 — Container Security Core](#page-28--container-security-core)
- [Page 29 — CVE Scanning & SBOMs](#page-29--cve-scanning--sboms)
- [Page 30 — Logging & Disk Hygiene](#page-30--logging--disk-hygiene)
- [Page 31 — Forensics & Tools](#page-31--forensics--tools)
- [Page 32 — Advanced Host Security](#page-32--advanced-host-security)
- [Page 33 — Podman & Ecosystem](#page-33--podman--ecosystem)
- [Page 34 — Testcontainers in Testing](#page-34--testcontainers-in-testing)
- [Page 35 — Docker in CI/CD Pipelines](#page-35--docker-in-cicd-pipelines)
- [Page 36 — Scaling & Orchestration](#page-36--scaling--orchestration)
- [Page 37 — Reverse Proxy & HTTPS](#page-37--reverse-proxy--https)
- [Page 38 — Running Databases Safely](#page-38--running-databases-safely)
- [Page 39 — Build & Pull Performance](#page-39--build--pull-performance)
- [Page 40 — Dev Containers & Tooling](#page-40--dev-containers--tooling)
- [Page 41 — Top 10 Mistakes Decoded](#page-41--top-10-mistakes-decoded)
- [Page 42 — Docker Mastery Checklist](#page-42--docker-mastery-checklist)

---

## Page 1 — Docker & Container Philosophy

*Containers vs Virtual Machines, OS Isolation (Namespaces & cgroups) & Portability*

### 1. Why Docker Exists ('Works on My Machine' Solved)

- Packages your **app code + runtime + OS libraries + env configs** into one standardized immutable artifact (**Image**).
- Eliminates environment drift between Laptop Dev, CI Runner & Production Linux Servers!
- Runs isolated processes (**Containers**) directly on the shared Linux kernel in **milliseconds** instead of minutes.

### 2. Containers vs Virtual Machines (VMs)

| Aspect | Docker Container | Virtual Machine |
|---|---|---|
| Isolation Level | Linux Namespaces + cgroups | Hypervisor + Full Guest OS |
| Image Size | ~15 MB - 200 MB | ~2 GB - 20 GB |
| Boot Speed | < 1 Second (Milliseconds) | 30 - 90 Seconds |
| RAM Overhead | Minimal (Native process) | Dedicated Guest Kernel RAM |
| Kernel | Shares Host Linux Kernel | Separate Guest OS Kernel |

### 3. Linux Isolation Primitives Under Every Container

```mermaid
flowchart LR
    N0["PID / NET / MNT — Namespaces Isolate View"] --> N1["cgroups v2 — Caps CPU & RAM Usage"]
    N1 --> N2["OverlayFS — Layered Image + RW"]
    N2 --> N3["Isolated Container — Runs Like Lightweight Box!"]
```

> [!NOTE]
> **Key Secret:** Containers are NOT tiny VMs — under Linux, a container is just a regular host process isolated cleanly via **Namespaces**, **cgroups**, and **seccomp**!

### 4. Where Docker Runs Today

- **Local Dev:** Consistent Toolchains
- **Docker Compose:** API + DB + Redis Stack
- **CI Pipelines:** GitHub Actions Builds
- **Cloud Run / ECS:** Zero-Ops Containers
- **Kubernetes:** Multi-Node Clusters
- **Testcontainers:** Real DB Integration Tests

### 5. Run Your First Container Cleanly

**Terminal — Instant Hello World & Nginx Web Server:**

```bash
$ docker run --rm hello-world
$ docker run -d -p 8080:80 --name web nginx:alpine
# Visit http://localhost:8080 immediately!
```

- `--rm` auto-deletes stopped one-off containers cleanly.

### 6. OCI Open Container Standards

- ✅ Images built with Docker follow the **Open Container Initiative (OCI)** spec — run identically across Docker, Podman, containerd & Kubernetes!

### 7. Key Takeaways

- ✅ **Build once, run identically** across laptop, CI & production clouds.
- ✅ Containers share the host kernel (way leaner & faster than VMs).
- ✅ An **Image** is read-only blueprint; a **Container** is a live running instance.

---

## Page 2 — Docker Architecture & Daemon

*Docker CLI -> REST API -> dockerd -> containerd -> runc Flow & Registries*

### 1. How Docker Commands Execute End-to-End

```mermaid
flowchart LR
    N0["docker CLI — docker run / build"] --> N1["dockerd Daemon — REST API + Images"]
    N1 --> N2["containerd — Lifecycle Manager"]
    N2 --> N3["runc Shim — Spawns Linux PID"]
```

> [!NOTE]
> **Modular Design:** `dockerd` delegates container lifecycle to CNCF **containerd**, which spawns **runc** to configure Linux Namespaces & exit leaving containers lightweight!

### 2. Client-Server Socket Communication

- **Linux Socket:** `/var/run/docker.sock` (UNIX socket owned by `root` / `docker` group).
- **macOS & Windows:** `Docker Desktop` runs a hidden lightweight **Linux VM** (WSL2 on Windows; Hypervisor/VirtioFS on Mac) hosting `dockerd`!
- Use **Contexts** (`docker context use remote`) cleanly to point local CLI at remote servers over SSH!

### 3. Registries: Storing & Sharing Images

| Registry | Example URL Prefix |
|---|---|
| Docker Hub (Default) | nginx:alpine (hub.docker.com) |
| GitHub Container (GHCR) | ghcr.io/org/api:1.2 |
| AWS ECR / GCP Artifact | 123.dkr.ecr.../app:sha |

**Terminal — Registry Auth:**

```bash
$ docker login ghcr.io
$ docker pull postgres:17-alpine
```

### 4. Check Running Docker Environment

**Terminal — Engine Inspection Commands:**

```bash
$ docker version    # Client + Server versions
$ docker info       # Drivers, RAM, WSL2 & Plugins
$ docker system df  # Real disk space usage!
```

### 5. Key Takeaways

- ✅ Docker CLI talks to `dockerd` via local socket or remote SSH context.
- ✅ **Windows/Mac** run Linux containers seamlessly via **WSL2** / lightweight VM.
- ✅ **containerd + runc** follow industry-standard OCI runtime specs.

---

## Page 3 — Installation & Dev Setup

*Linux Engine vs Windows WSL2, File Sync Speed Traps & Docker Contexts*

### 1. Recommended Setup per Operating System

| OS | Recommended Setup | Performance & File Sync Rule |
|---|---|---|
| Linux (Ubuntu/Debian) | Native Docker Engine + compose-plugin | Fastest! Add user to docker group (or Rootless) |
| Windows 11 / 10 | Docker Desktop + WSL2 Backend | Put repo inside WSL2 Ubuntu ext4 (~/code), NOT C:\!! |
| macOS (Apple Silicon) | Docker Desktop (VirtioFS) / OrbStack / Colima | Enable VirtioFS for 5x faster bind mounts; arm64 images! |

### 2. THE #1 Windows WSL2 Speed Trap!

- ❌ Bind-mounting Windows `C:\Users\you\app` into Linux containers crosses slow NTFS <-> Linux 9P protocol (`npm install` takes 10x longer!).

- ✅ Clone repos directly inside WSL2 **`~/projects/app`** and open VS Code via `code .` **Remote - WSL**!

### 3. Linux Rootless / Permissions Setup

**Terminal — Avoid Typing sudo docker Every Time:**

```bash
$ sudo usermod -aG docker $USER
$ newgrp docker
# Or true zero-root daemon:
$ dockerd-rootless-setuptool.sh install
```

> [!NOTE]
> Note: Adding a user to the `docker` group grants **root-equivalent host privileges** (can bind `/`!), so keep production hosts locked down cleanly!

### 4. Enable BuildKit Modern Engine

- Docker v23+ enables **BuildKit** by default (parallel stage builds, cache mounts & crisp progress logs!). Verify via `docker buildx version`.

### 5. Key Takeaways

- ✅ Always keep Windows dev repos inside **WSL2 native Linux filesystem**.
- ✅ Enable **BuildKit** + **VirtioFS** on macOS for snappy dev containers.
- ✅ Install **Docker Compose v2** (`docker compose`, NOT legacy Python `docker-compose`).

---

## Page 4 — Core Container Lifecycle

*pull, run, ps, stop, kill, rm, Images & Container State Transitions*

### 1. Container State Machine Flow

```mermaid
flowchart LR
    N0["Created — docker create"] --> N1["Running — docker run / start"]
    N1 --> N2["Stopped (Exited) — docker stop (SIGTERM)"]
    N2 --> N3["Removed — docker rm"]
```

### 2. Essential Container Lifecycle Commands

| Command | Action | Useful Flags |
|---|---|---|
| docker run `<img:tag>` | Create + start fresh container | -d (detach), --rm, -p 8080:80, --name web |
| docker ps [-a] | List running [or all stopped] containers | -q (IDs only), --format table |
| docker stop / kill `<id>` | Graceful SIGTERM (10s) vs instant SIGKILL | Always prefer stop so DBs flush! |
| docker start / restart `<id>` | Resume an existing stopped container | Keeps filesystem & mounts intact |
| docker rm [-f] `<id>` | Delete stopped container [-f kills running] | docker container prune removes all exited |
| docker images / rmi | List / remove cached local images | -a shows intermediate build cache |

### 3. docker run Important Flags Explained

**Terminal — Anatomy of Common docker run Flags:**

```bash
$ docker run -d --rm \
  --name api-server \
  -p 127.0.0.1:3000:3000 \
  -e NODE_ENV=production \
  myorg/api:1.4.2
```

### 4. Key Takeaways

- ✅ Use **`--rm`** cleanly for temporary test/CLI tasks so stopped containers don't pile up.
- ✅ Remember `docker run` ALWAYS creates a **NEW container** — use `docker start <name>` to resume an old one!
- ✅ Bind `-p 127.0.0.1:PORT:PORT` locally instead of exposing DB ports to the LAN.

---

## Page 5 — Images, Layers & OverlayFS

*Read-Only Stacked Layers, Content Hash Reuse & Writable Container Layer*

### 1. How Layered Image Filesystems Work

```mermaid
flowchart TB
    L0["Container Layer (Read/Write Ephemeral! Deleted on docker rm)"]
    L0 --> L1["Layer 4: COPY . /app (Your App Code — 2 MB, changes often)"]
    L1 --> L2["Layer 3: RUN npm ci --omit=dev (Dependencies — 40 MB, cached!)"]
    L2 --> L3["Layer 2: RUN apk add curl (Tools — 5 MB, cached!)"]
    L3 --> L4["Layer 1: node:22-alpine Base OS (Read-Only Shared Across 10 Apps!)"]
```

### 2. Copy-on-Write (CoW) & Layer Sharing Magic

- **Shared Base Layers:** Launching 10 Node containers reuses the **EXACT same cached base layers** on disk & RAM — zero 10x duplication!
- **Ephemeral Top Layer:** Any file written inside `/app/tmp.txt` goes into the tiny **writable container layer** -> wiped cleanly when `docker rm` runs!
- Need data to survive `docker rm`? Always attach a **Docker Volume** (`-v`)!

### 3. Inspect Layers & Image History

**Terminal — See Which Dockerfile Step Cost 500MB!:**

```bash
$ docker history my-app:latest
# Lists exact MB size per RUN / COPY layer
# Great tool: `dive my-app:latest` UI inspector
```

- ❌ Deleting a giant file in a LATER `RUN rm big.tar` step does **NOT shrink the previous read-only layer!** Always delete temp files inside the **SAME `RUN` step**!

### 4. Content-Addressable SHA256 Digest

- Every layer has a cryptographic `sha256:...` digest — if step N hasn't changed, Docker reuses layer N instantly from cache!

### 5. Key Takeaways

- ✅ Images = **immutable read-only layers** stacked via OverlayFS.
- ✅ Container filesystem edits vanish permanently upon `docker rm`.
- ✅ Clean apt/apk/tar caches inside the **same `RUN`** command (or multi-stage!).

---

## Page 6 — Interactive Container Lab

*Running Services Detached (-d), Interactive Shells (-it), Port Binding & Logs*

### 1. Running Postgres Database in 1 Command

**Terminal — Zero Local Install Database Sandbox:**

```bash
$ docker run -d --name dev-pg \
  -p 127.0.0.1:5432:5432 \
  -e POSTGRES_PASSWORD=secret \
  -v pg_data:/var/lib/postgresql/data \
  postgres:17-alpine
```

- ✅ `-v pg_data:...` keeps tables safe even if you upgrade or delete `dev-pg`!

### 2. Attaching Shell & Viewing Live Logs

**Terminal — Inspect Running Postgres Logs & Shell:**

```bash
$ docker logs -f --tail 50 dev-pg
$ docker exec -it dev-pg psql -U postgres
# Inside container, exit cleanly:
\q
```

- `-i` keeps STDIN open; `-t` allocates pseudo-TTY (`-it` = interactive terminal!).

### 3. Ephemeral One-Shot Tool Container (-it --rm)

**Terminal — Run Any CLI Tool Without Polluting Host OS:**

```bash
$ docker run --rm -it -v "$PWD:/work" \
  -w /work node:22-alpine sh
# Runs clean Node 22 mounted at /work, auto-deletes on exit!
```

### 4. Run vs Exec Critical Difference!

| Command | Creates Container? | Best Use |
|---|---|---|
| docker run -it img sh | YES (Brand new!) | Test one-off images cleanly |
| docker exec -it name sh | NO (Enters running!) | Debug/inspect a live web/DB container! |

### 5. Copy Files Between Host & Container

**Terminal — Quick Rescue File Extraction:**

```bash
$ docker cp api:/app/crash.log ./crash.log
$ docker cp ./seed.sql dev-pg:/tmp/seed.sql
```

### 6. Key Takeaways

- ✅ Use **`docker run -d`** + **`-v`** for background DBs; **`docker run --rm -it`** for tools.
- ✅ Always use **`docker exec -it`** (NOT `run`) to shell into a running service.
- ✅ Always tail logs cleanly with `docker logs -f --tail 100 <name>`.

---

## Page 7 — Live Container Debugging

*exec Root/Shell, Streaming Logs, JSON inspect Go-Templates & Resource stats*

> [!TIP]
> Distroless images have NO shell (sh/bash) inside! Debug them cleanly using `docker debug` or `docker logs` + temporary sidecar containers!

### 1. Opening an Interactive Shell Inside Running Services

**Terminal — Bash vs Alpine sh vs Explicit User:**

```bash
$ docker exec -it api sh               # Alpine/Slim fallback when no bash!
$ docker exec -it -u 0 api sh          # Temporary root inside non-root container
$ docker exec api env                  # Print exact runtime env vars!
```

### 2. Real-Time CPU / RAM Usage

**Terminal — Live Top Dashboard:**

```bash
$ docker stats --no-stream
$ docker top api-server
```

### 3. Filtering Container Logs Effectively

**Terminal — Tail, Follow & Timestamp Filters:**

```bash
$ docker logs -f -t --since 10m api
$ docker logs api 2>&1 | grep -i error
```

- Docker ONLY captures logs written to **stdout/stderr** — configure apps to log to stdout, not disk files inside the container!

### 4. Deep Container Forensics: docker inspect

**Terminal — Extract Exit Code, IP Address, Mounts & OOM Killed Flag:**

```bash
$ docker inspect api --format '{{.State.ExitCode}} OOM={{.State.OOMKilled}}'
$ docker inspect api --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
$ docker events --since 30m  # Live lifecycle event audit!
```

### 5. Decoding Common Container Exit Codes!

| Exit Code | Exact Meaning | Root Cause & Fix |
|---|---|---|
| 0 | Clean exit | Script finished normally (if unexpected: CMD exited too early!) |
| 1 | App runtime error | Unhandled exception / typo -> check docker logs! |
| 126 / 127 | Exec permission / Not Found | Forgot `chmod +x script.sh` OR CRLF `\r` shebang / missing binary! |
| 137 (128+9) | SIGKILL / OOM Killed! | Ran out of RAM! Raise --memory or fix app memory leak! |
| 143 (128+15) | SIGTERM Graceful Stop | Stopped cleanly by docker stop / Kubernetes |

### 6. Track Modified Files (diff)

**Terminal — See What Changed at Runtime:**

```bash
$ docker diff my-app
# A = Added, C = Changed, D = Deleted
```

### 7. App Exited Immediately With Code 0?

> [!NOTE]
> Docker stops a container as soon as **PID 1 exits**! Services like Nginx/Apache MUST run in the foreground (`nginx -g 'daemon off;'`), NEVER backgrounded!

### 8. Common Debugging Mistakes

- ❌ Logging app errors to `/var/log/app.log` inside the container -> `docker logs` stays blank AND fills OverlayFS disk silently!
- ❌ Ignoring `OOMKilled: true` (`Exit 137`) assuming the app crashed cleanly.

### 9. Key Points

- ✅ Always stream app logs to **stdout/stderr** cleanly.
- ✅ Inspect exit codes (`137` = OOM!) & IPs via `docker inspect`.
- ✅ Keep main container process (`PID 1`) running in the **foreground**.
- ✅ Use `docker exec -it <name> sh` cleanly when `bash` is missing on Alpine.

---

## Page 8 — Dockerfile Instructions

*FROM, WORKDIR, COPY, RUN, ENV, EXPOSE, USER & Complete Build Anatomy*

> [!TIP]
> Every FROM, COPY, and RUN creates a cached layer — keep instructions clean, minimal, and ordered from least-changing to most-changing!

### 1. Complete Production-Style Node.js Dockerfile

**Dockerfile Anatomy With Clean Best Practices:**

```dockerfile
FROM node:22-alpine
WORKDIR /app                          # Creates & sets cwd (never cd /app!)
COPY package*.json ./                 # Copy manifests BEFORE source for cache!
RUN npm ci --omit=dev                 # Reproducible clean deps install
COPY --chown=node:node . .            # Owned by non-root user!
ENV NODE_ENV=production
EXPOSE 3000                           # Documentation metadata ONLY!
USER node                             # Security: drop root privileges!
CMD ["node", "server.js"]             # JSON exec form (receives SIGTERM!)
```

### 2. Running docker build

**Terminal — Build From Current Context:**

```bash
$ docker build -t my-api:1.0 .
# Optional custom filename:
$ docker build -f Dockerfile.prod -t api .
```

### 3. Instruction Quick-Reference Table

| Directive | Runs When? | Critical Rule / Watchout |
|---|---|---|
| FROM img:tag | Build base start | ALWAYS pin specific version + variant (e.g. python:3.13-slim), NEVER :latest! |
| WORKDIR /app | Build & Runtime | Always use WORKDIR instead of `RUN cd /app` (which resets next line!) |
| RUN `<cmd>` | Build Time ONLY | Executes shell commands & commits image layer cleanly (apk/apt/npm ci) |
| COPY src dst | Build Time | Copies local build context files into image safely (add .dockerignore!) |
| EXPOSE 3000 | Metadata Docs | DOES NOT publish ports! Still requires `-p 3000:3000` at run time! |
| CMD [...] | Container Start | Default startup command (easily overridden via `docker run img override`) |

### 4. Combine apt-get Update + Install + Clean!

**Prevents Stale Apt Cache Bugs & Shrinks Layer Size Cleanly:**

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*
```

### 5. Label OCI Metadata Cleanly

**Standard Image Labels:**

```bash
LABEL org.opencontainers.image.source="..."
LABEL org.opencontainers.image.version="1.0"
```

### 6. Why `RUN cd /app` Fails!

> [!NOTE]
> Each `RUN` instruction executes in a fresh subshell starting back at `/` or `WORKDIR`! Always set **`WORKDIR /app`** once cleanly.

### 7. Common Dockerfile Mistakes

- ❌ Putting `RUN apt-get update` and `RUN apt-get install` on TWO lines (Docker caches the stale package list!).
- ❌ Assuming `EXPOSE 8080` opens host port `8080` without `-p`.

### 8. Key Points

- ✅ Pin explicit OS/runtime base tags (`node:22-alpine`, never bare `node`).
- ✅ Use `WORKDIR /app` (never `RUN cd ...`) and `--chown` on `COPY`.
- ✅ Always run production services as non-root (`USER node` / `USER 1000`).
- ✅ Clean package manager caches in the same `RUN` command.

---

## Page 9 — Layer Caching Mastery

*How Cache Invalidation Cascades, Dependency Order & Rebuilding Fast (5s vs 5m!)*

> [!TIP]
> If ONE file changes in a COPY step, Docker invalidates cache for THAT step AND EVERY line below it — put code COPY dead last!

### 1. Why Instruction Order Cuts Build Times From 4 Min -> 3 Sec!

```mermaid
flowchart LR
    N0["1. FROM Base OS — Changes Yearly"] --> N1["2. System Deps — Changes Monthly"]
    N1 --> N2["3. COPY package*.json — + RUN npm ci"]
    N2 --> N3["4. COPY . . Source! — Changes Every Edit"]
```

### 2. Wrong Order vs Right Order Side-by-Side

**Cache Busting Anti-Pattern vs 10x Faster Cache Reuse:**

```bash
# SLOW: Editing README.md invalidates `COPY . .`, forcing full 2m npm install!
# COPY . .
# RUN npm ci

# FAST: Copy ONLY lockfiles first -> edits to src/ skip npm ci in 0.1s!
COPY package.json package-lock.json ./
RUN npm ci
COPY src ./src
```

### 3. Python & Go Same Rule!

**Lockfiles First Everywhere:**

```bash
# Python:
COPY requirements.txt .
RUN pip install -r requirements.txt
# Go:
COPY go.mod go.sum ./
RUN go mod download
```

### 4. Copy ONLY Needed Files (Avoid COPY . . Early!)

- Even touching a test file or Markdown README busts `COPY . .` — copy `src/` and `tsconfig.json` explicitly when building!

### 5. Forcing Clean Cache Bust When Needed

**Terminal — Bypass Cache Cleanly:**

```bash
$ docker build --no-cache -t api:fresh .
# Pull latest base security patches first too:
$ docker build --pull -t api:fresh .
```

### 6. Bonus: BuildKit Cache Mounts!

> [!NOTE]
> With BuildKit `--mount=type=cache,target=/root/.npm`, even if `package-lock.json` changes, npm skips re-downloading already-cached tarballs (Page 17!).

### 7. Common Caching Mistakes

- ❌ Writing `COPY . .` BEFORE installing dependencies (`npm ci` / `pip install` / `dotnet restore`).
- ❌ Putting `ENV BUILD_DATE=...` at top of Dockerfile -> busts EVERY layer cache below it on every build!

### 8. Key Points

- ✅ Order lines cleanly: **Base -> OS tools -> Lockfiles + Install -> App Code**.
- ✅ Copy `package-lock.json` / `go.mod` / `*.csproj` before source folders.
- ✅ Combine with `.dockerignore` so `.git` & `node_modules` never bust cache!
- ✅ Use `--pull` on CI builds to fetch latest OS base security updates.

---

## Page 10 — ENTRYPOINT, CMD & PID 1

*Exec Array Form vs Shell Form, Graceful SIGTERM Shutdown & Combining Entrypoint + CMD*

> [!TIP]
> ALWAYS use JSON Exec Form CMD ["node", "app.js"] — Shell Form (`CMD node app.js`) wraps sh -c and swallows SIGTERM causing 10s slow shutdowns!

### 1. Exec Form [...] vs Shell Form Trap!

| Syntax | Process PID 1 | Receives SIGTERM? |
|---|---|---|
| CMD ["node", "app.js"] | node directly (Clean!) | YES! Stops in 50ms cleanly! |
| CMD node app.js | /bin/sh -c 'node app.js' | NO! Hangs 10s -> forced SIGKILL! |

- **Rule:** Write `CMD` & `ENTRYPOINT` as **JSON double-quoted arrays** (`["..."]`, never single quotes!).

### 2. Shell Expansion Need?

**Use `exec` Inside Wrapper:**

```bash
#!/bin/sh
# 'exec' replaces shell as PID 1!
exec node server.js
```

### 3. Combining ENTRYPOINT + CMD Power Pattern!

**Fixed Base Binary + Overridable Default Arguments:**

```bash
# Build CLI wrapper container:
ENTRYPOINT ["python", "manage.py"]
CMD ["runserver", "0.0.0.0:8000"]

# Default run -> python manage.py runserver 0.0.0.0:8000
# `docker run my-app migrate` -> overrides CMD cleanly -> python manage.py migrate!
```

### 4. Override Entrypoint in Emergency

**Terminal — Force Debug Shell Override:**

```bash
$ docker run --rm -it \
  --entrypoint sh my-app
```

### 5. How `--init` / `tini` Fixes Zombie Processes

- On Linux, **PID 1** must reap orphaned child processes and forward signals. Launching containers with `docker run --init ...` (or `init: true` in Compose!) injects lightweight **`tini`** as PID 1 cleanly!

### 6. Quick Syntax Rule

- ✅ Double quotes ONLY inside JSON array `["app", "--port"]` (single quotes fail silently as shell!).

### 7. Only LAST CMD / ENTRYPOINT Wins!

> [!NOTE]
> If a Dockerfile has multiple `CMD` lines, only the **last one** takes effect! Remember Child `CMD` may reset Parent `CMD` when overriding `ENTRYPOINT`.

### 8. Common Startup Mistakes

- ❌ Writing `CMD ['node', 'app.js']` with single quotes (fails JSON parsing & launches broken `/bin/sh -c`!).
- ❌ Waiting 10 seconds every time you stop a container because PID 1 was `/bin/sh -c` ignoring `SIGTERM`.

### 9. Key Points

- ✅ Always use **JSON double-quoted Exec Form** `["bin", "arg"]` for `CMD`/`ENTRYPOINT`.
- ✅ Combine `ENTRYPOINT ["tool"]` + `CMD ["default"]` for smart CLI images.
- ✅ Use **`exec "$@"`** at end of shell entrypoint scripts so app keeps PID 1.
- ✅ Add **`--init`** / **`init: true`** cleanly for apps spawning child subprocesses.

---

## Page 11 — ENV, ARG & Build Secrets

*Build-Time ARG vs Runtime ENV, Why NEVER to Bake Secrets in Images & Secret Mounts*

> [!TIP]
> NEVER pass API keys, passwords, or SSH tokens via ARG or ENV inside a Dockerfile — anyone with docker history or inspect can read them forever!

### 1. ARG vs ENV Comparison (Build vs Runtime)

| Directive | Available During Build? | Persists Inside Final Image? | Best Use Case |
|---|---|---|---|
| ARG VERSION=22 | Yes (Passed via --build-arg) | Saved in docker history! | Node version tags, build flags, non-secrets |
| ENV PORT=3000 | Yes (Lines below it!) | Yes (Runtime default!) | Default non-secret PORT, LANG, PATH, NODE_ENV |
| --mount=type=secret | Yes (BuildKit temp RAM) | ZERO Trace Left in Layers! | NPM_TOKEN, GitHub SSH keys, pip netrc! |

### 2. ARG Before FROM Rule!

**Re-Declare After FROM if Reused:**

```dockerfile
ARG NODE_VER=22
FROM node:${NODE_VER}-alpine
# Any ARG before FROM disappears after FROM unless repeated!
```

### 3. Secure Private Package Installs: BuildKit `--mount=type=secret`!

**Zero Secrets Baked Into Any Image Layer or History:**

```bash
# syntax=docker/dockerfile:1
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci
# After RUN finishes, /root/.npmrc is NEVER saved in the image!
```

**Terminal — Build Passing Secret Securely:**

```bash
$ docker build --secret id=npmrc,src=$HOME/.npmrc -t priv-app .
```

### 4. Runtime Secrets (Always Pass at Run!)

**Terminal — Inject at Container Startup:**

```bash
$ docker run --env-file .env api
# Even better: Compose `secrets:` / Vault / AWS IAM!
```

### 5. Why `RUN echo $KEY` + `rm key` STILL Leaks!

- ❌ Even if you `COPY .npmrc .`, `npm ci`, and `RUN rm .npmrc`, the previous `COPY` layer STILL holds your token inside registry history forever!

### 6. Vite / React Frontend Public Env Timing Note

- Static React/Vite apps compile `VITE_*` **at `docker build` time** (`ARG VITE_API_URL` -> `ENV`) into JS files, whereas Node/Python/Go servers read `ENV` **at `docker run` time** cleanly!

### 7. Remember `${VAR}` Build Expansion

**Prepending PATH Cleanly:**

```dockerfile
ENV PATH="/app/.venv/bin:${PATH}"
```

### 8. Common Secret Mistakes

- ❌ Putting `ENV DB_PASS=secret123` or `ARG NPM_TOKEN` inside `Dockerfile` committed to Git!
- ❌ Baking `.env` inside `COPY . .` instead of adding `.env` to `.dockerignore`!

### 9. Key Points

- ✅ Use **`ARG`** only for non-secret build params (`VERSION`), **`ENV`** for safe runtime defaults.
- ✅ Use BuildKit **`--mount=type=secret`** cleanly for private package registries.
- ✅ Always exclude `.env*` & SSH keys inside **`.dockerignore`**!
- ✅ Inject real runtime DB/API secrets cleanly at `docker run` / orchestrator launch.

---

## Page 12 — .dockerignore & Context

*Shrinking Build Context From 2 GB -> 2 MB, Stopping node_modules/Secret Leaks*

> [!TIP]
> Always create a .dockerignore alongside every Dockerfile — otherwise docker build sends your entire .git & node_modules folder to the daemon every build!

### 1. What Happens Before Line 1 of Dockerfile Runs

```mermaid
flowchart LR
    N0["Local Folder — With .git & node_modules"] --> N1["Apply .dockerignore — Strip Bloat & Secrets!"]
    N1 --> N2["Tar Context -> Daemon — Fast 1 MB Upload!"]
```

- Notice `.dockerignore` runs BEFORE `dockerd` starts executing `Dockerfile`, slashing build context upload & preventing secret files from copying in!

### 2. See Real Context Size!

- Watch the first build log line: `transferring context: 1.24GB` means your `.dockerignore` is missing `node_modules` or `.git`!

### 3. Production .dockerignore Template (Copy Everywhere!)

**Exclude Dependencies, VCS, Secrets & Build Artifacts:**

```bash
.git
.gitignore
node_modules
**/node_modules
.venv
__pycache__
dist
build
.next
.env*
Dockerfile*
docker-compose*.yml
*.log
coverage
```

### 4. Allowlist Exceptions (`!` Prefix)

**Ignore Everything EXCEPT Docs:**

```bash
*
!src/
!package*.json
!tsconfig.json
```

### 5. CRITICAL Security & Architecture Benefit

- ✅ **Stops Binary Mismatch:** Stops macOS/Windows `node_modules` native C++ binaries from overwriting Linux binaries inside the container when `COPY . .` runs!
- ✅ **Stops Secret Leaks:** Guarantees `.env.local`, `.git/config`, and AWS keys never land inside image layers!

### 6. Ignore Applies to Context ONLY

- Wait: inside **multi-stage** builds, `COPY --from=builder` copies between image stages cleanly (NOT affected by `.dockerignore`)!

### 7. Monorepo Shared .dockerignore

- Docker BuildKit also supports Dockerfile-specific ignore files like `apps/api/Dockerfile.dockerignore` when passing `-f`!

### 8. Common .dockerignore Mistakes

- ❌ Putting `.dockerignore` inside a subfolder instead of the root build context directory (`docker build .`).
- ❌ Omitting `.git` -> leaks commit history & bloats image size if running `COPY . .`!

### 9. Key Points

- ✅ Place `.dockerignore` right in the **build context root**.
- ✅ Always exclude `.git`, `.env*`, `node_modules`, `.venv`, `dist/`, `coverage`.
- ✅ Use strict `*` allowlist + `!src/` cleanly in massive monorepos.
- ✅ Stops cross-OS binary corruption & keeps image layers lean and fast.

---

## Page 13 — COPY vs ADD & Workdirs

*Why COPY Wins 99% of Time, Hidden ADD Surprises, Trailing Slashes & --chown*

> [!TIP]
> Always prefer transparent COPY over ADD — ADD implicitly auto-extracts .tar archives and fetches remote URLs with messy permissions!

### 1. COPY vs ADD Comparison

| Feature | COPY src dst | ADD src dst |
|---|---|---|
| Copy Local Files/Dirs | YES (Simple, predictable!) | Yes |
| Auto-Extracts Local .tar.gz | No (Transparent) | Yes (Surprise auto-unpack!) |
| Fetch Remote HTTPS URLs | No | Legacy URL fetch (no checksum check!) |
| Chmod Permissions Control | Clean via --chmod=755 | Remote URLs save 0600 root only |

### 2. Fetch Securely via curl/RUN Instead

- ✅ Download remote binaries inside `RUN curl -fsSL ...` + verify `sha256sum` cleanly instead of `ADD URL`!

### 3. CRITICAL Trailing Slash `/` Trap!

**Missing Trailing Slash Copies Contents vs Directory Differently:**

```dockerfile
WORKDIR /app
COPY dist dist    # Copies contents INTO /app/dist/
COPY dist/ .      # Copies contents DIRECTLY into /app/!

# Always put trailing `/` on destination directory when copying multiple files:
COPY package.json package-lock.json ./   # Required `/`! Fails without `/`!
```

### 4. Set Ownership Directly on COPY!

**Zero Duplicate Chown Layer Bloat!:**

```bash
# BAD: Doubles file size across layers!
# COPY . .
# RUN chown -R node:node /app

# GOOD (Same 1 Layer Size!):
COPY --chown=node:node . .
```

### 5. BuildKit Heredoc Clean Multi-Line Files! (No Echo Chains)

**Write Scripts or Configs Inline Without Extra Temp Files:**

```bash
# syntax=docker/dockerfile:1
COPY <<EOF /etc/app.conf
port=8080
workers=4
EOF
```

### 6. Executable Flag Without Extra Layer

**Modern --chmod Flag:**

```dockerfile
COPY --chmod=755 entry.sh /
# Avoids separate RUN chmod +x layer!
```

### 7. Why `chown` After `COPY` Doubles Image Size!

> [!NOTE]
> Because `COPY` already saved 100 MB in Layer A, running `RUN chown -R` later copies ALL 100 MB *again* as changed metadata in Layer B — ALWAYS use **`COPY --chown=...`**!

### 8. Common COPY/ADD Mistakes

- ❌ Trying `COPY ../shared ./` escaping the Docker build context directory (Build context root MUST encompass shared folders!).
- ❌ Writing `COPY package.json package-lock.json .` without trailing `/` (`./`) -> Build Error!

### 9. Key Points

- ✅ Always use **`COPY`** (reserve `ADD` only when intentionally unpacking a local tarball).
- ✅ Use **`COPY --chown=user:group`** & **`--chmod=755`** to avoid bloated duplicate layers.
- ✅ Always end multi-file destination folders cleanly with `/` (`./`).
- ✅ Never copy `../` above the build context root — run `docker build -f apps/api/Dockerfile .` from monorepo root!

---

## Page 14 — Tagging & Registries

*The :latest Floating Trap, Semantic & Git-SHA Tags, Digest Pinning & Push Flow*

> [!TIP]
> :latest does NOT auto-update inside Kubernetes or running servers and breaks rollbacks — ALWAYS tag prod builds with Git SHA or SemVer!

### 1. Anatomy of an Image Tag Name

```mermaid
flowchart LR
    N0["ghcr.io/ Registry Host"] --> N1["acme-org/ Namespace"]
    N1 --> N2["billing-api — Repository Name"]
    N2 --> N3[":v1.4.2-a9f3c — Immutable Tag!"]
```

- If registry is omitted (`nginx:1.27`), Docker defaults to **`docker.io/library/...`**; if tag omitted (`nginx`), it assumes **`:latest`**!

### 2. Tags Are Mutable Labels!

- ❌ `v1` or `latest` can be silently overwritten tomorrow — **SHA256 Digest (`@sha256:...`)** is 100% immutable forever!

### 3. Tagging Strategy Matrix

| Tag Style | Example | Where Recommended |
|---|---|---|
| :latest (Floating) | api:latest | Local play ONLY — breaks rollbacks & caching! |
| Exact SemVer + Variant | node:22.11-alpine3.20 | Awesome base image pinning! |
| Git Commit SHA Tag | ghcr.io/app:sha-9f41a2b | GOLD STANDARD for Production CI/CD Deploys! |
| Digest Pin (@sha256) | alpine@sha256:4bcff6... | Highest Supply-Chain Zero-Drift Security! |

### 4. Retagging & Pushing Cleanly

**Terminal — Tag Local Image + Push to Registry:**

```bash
$ docker tag api:build ghcr.io/acme/api:1.2.0
$ docker push ghcr.io/acme/api:1.2.0
```

### 5. Saving & Loading Offline Air-Gapped Tarballs

**Terminal — Transfer Image Without Registry Access:**

```bash
$ docker save api:1.0 | gzip > api_1.0.tar.gz
# Copy to offline air-gapped server cleanly:
$ docker load < api_1.0.tar.gz
```

### 6. Handling Docker Hub Rate Limits

- Anonymous CI pulls hit Docker Hub hourly rate limits! Authenticate CI with `docker login` or mirror via AWS ECR Public / GHCR!

### 7. `docker save` vs `docker export`!

> [!NOTE]
> Use **`docker save`** on *Images* (preserves layers, `ENV`, `CMD`, history!). Never confuse with `docker export` on containers (loses metadata!).

### 8. Common Tagging Mistakes

- ❌ Deploying `:latest` in Kubernetes/Compose — one server runs Tuesday's `:latest`, an auto-scaled node pulls Friday's broken `:latest`!
- ❌ Rebuilding from scratch on `docker tag` (`tag` is an instant 0ms pointer alias!).

### 9. Key Points

- ✅ Tag every CI production image cleanly with **Git SHA** and/or **SemVer**.
- ✅ Pin base OS tags specifically (`postgres:17.2-alpine`, never bare `:latest`).
- ✅ Verify immutable builds with `@sha256:...` digests in high-security deploys.
- ✅ Use `docker save` / `docker load` cleanly for offline image transfers.

---

## Page 15 — Multi-Stage Builds

*Separating Compilers From Production Runtime -> Shrinking 1.2 GB Images Down to 15 MB!*

> [!TIP]
> Multi-Stage Builds are the #1 Dockerfile best practice — keep gcc/TypeScript/Go/Maven compilers ONLY in Stage 1 and discard them cleanly!

### 1. How Multi-Stage Drops 95% Image Size & Attack Surface

```mermaid
flowchart LR
    N0["Stage 1: AS builder — SDK + Source (~900 MB)"] --> N1["Compile App — Build Binary / dist/"]
    N1 --> N2["COPY --from=builder — Copy ONLY Artifact!"]
    N2 --> N3["Stage 2: Runtime — Distroless / Alpine (~20 MB!)"]
```

### 2. Multi-Stage Node/TypeScript React or API Example

**Compile TS in Stage 1 -> Production Node/Nginx in Stage 2:**

```dockerfile
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine AS prod
COPY --from=builder /app/dist /usr/share/nginx/html
# Final image contains ZERO Node, ZERO TypeScript, ZERO source code!
```

### 3. Multi-Stage Benefits Checklist

- ✅ **90%–98% Smaller** pulls & cold starts.
- ✅ **Zero compilers/curl/shells** for attackers if compromised!
- ✅ Reuses **one single Dockerfile** for dev & prod (`--target dev`)!

### 4. Targeting Specific Stages (`--target`)

**Terminal — Use One Dockerfile for Dev Test & Prod:**

```bash
$ docker build --target builder -t app-test .
$ docker build --target prod    -t app:prod .
```

### 5. Copy From External Official Image Directly!

**No Package Manager Needed — Steal Clean Static Binary Directly:**

```dockerfile
FROM alpine:3.20
# Pull `caddy` or `composer` cleanly from any official image:
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
```

### 6. BuildKit Smart Unused-Stage Skipping!

- Under BuildKit, if you pass `--target test` or have unused branches, stages NOT reachable from the target are skipped completely!

### 7. Common Multi-Stage Mistakes

- ❌ Putting `FROM node:22` (1.1 GB full Debian SDK!) in final stage instead of `node:22-alpine` or `gcr.io/distroless/nodejs22`.
- ❌ Forgetting `--from=builder` copies files as root unless passing `COPY --from=builder --chown=app:app`!

### 8. Key Points

- ✅ Name stages clearly with **`AS builder`**, **`AS deps`**, **`AS prod`**.
- ✅ Copy **ONLY compiled artifacts** (`dist/`, binary, static assets) into final stage.
- ✅ Keep final runtime free of compilers, `.git`, devDependencies & secrets.
- ✅ Reuse `--from=<external-image>` cleanly for standalone CLI binaries.

---

## Page 16 — Base Image Selection

*Full Debian vs -slim vs -alpine (musl) vs Distroless vs Scratch Trade-Offs*

> [!TIP]
> For Python / Data Science / heavy C++ bindings, prefer `-slim` (glibc) over `-alpine` (musl) to avoid 10-minute C wheel builds & DNS quirks!

### 1. Base Image Family Comparison (Python / Node Example)

| Base Tag Family | Size | Libc | CVEs | Best Recommended Use |
|---|---|---|---|---|
| Full (e.g. python:3.13) | ~1.0 GB | glibc | High (hundreds) | Builder stage compiling C extensions ONLY! |
| -slim (python:3.13-slim) | ~130 MB | glibc (100% wheel compat!) | Low | BEST default for Python, Node & Java! |
| -alpine (node:22-alpine) | ~15–55 MB | musl libc | Very Low | Great for Go, pure JS, Nginx! (Watch Python wheels!) |
| Distroless (Google) | ~20 MB | glibc (No shell!) | Near ZERO! | High-security Prod APIs (Java, Node, Python, Go!) |
| scratch (Empty OS) | 0 MB! | None (Static only) | ZERO! | Static Go / Rust binaries ONLY (+ ca-certificates!) |

### 2. Why Alpine Fails Some Python & Native C Apps!

- ❌ **musl vs glibc:** Python PyPI wheels (`numpy`, `pandas`, `cryptography`) precompile for `glibc`. On `alpine`, `pip install` often downloads GCC and spends **10 minutes compiling from source**, creating a BIGGER slower image than `-slim`!

### 3. What About Alpine DNS / Memory?

- `musl` has smaller default thread stacks and subtle DNS search behavior compared to Debian `glibc` — `-slim` is safer unless pure JS/Go!

### 4. Running Static Binaries in `scratch` (~8 MB App!)

**Go / Rust With TLS Certs + Non-Root User Copied From Builder:**

```dockerfile
FROM scratch
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=builder /out/server /server
USER 65534:65534
ENTRYPOINT ["/server"]
```

### 5. Distroless Hardening Bonus

- ✅ Even if attackers exploit RCE, there is **NO `/bin/sh`, NO `curl`, NO `apt`** inside Distroless (`gcr.io/distroless/...`)!

### 6. Don't Forget CA Certs in `scratch`!

> [!NOTE]
> Empty `scratch` images lack SSL root certificates — outbound HTTPS `fetch()` fails with `x509 unknown authority` unless you copy `ca-certificates.crt`!

### 7. Common Base Image Mistakes

- ❌ Blindly forcing `python:alpine` everywhere -> huge bloated gcc builds & slower runtime memory allocator!
- ❌ Pulling sketchy unverified third-party hub images instead of **Docker Official Images**.

### 8. Key Points

- ✅ Choose **`-slim`** cleanly for Python, Node native addons & general glibc safety.
- ✅ Choose **`-alpine`** for Go builders, Nginx & pure JS.
- ✅ Graduate strict prod services cleanly to **Distroless** or **`scratch`**.
- ✅ Prefer **Docker Official Images** / **Chainguard** for timely CVE patches.

---

## Page 17 — BuildKit Power Features

*Cache Mounts (--mount=type=cache), Bind Mounts, Parallel Stages & Bake HCL*

> [!TIP]
> Adding --mount=type=cache on pip / npm / go mod / apt steps slashes rebuild time by keeping downloaded package caches persistent across Docker builds!

### 1. Persistent Package Cache Without Bloating Final Image!

**Cache Stays on Builder Host Disk — ZERO Bytes Saved Inside Image:**

```bash
# syntax=docker/dockerfile:1
FROM node:22-slim
WORKDIR /app
COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

# Python pip speed-up identical pattern:
# RUN --mount=type=cache,target=/root/.cache/pip pip install -r req.txt
```

### 2. How Cache Mount Differs From Layer Cache

- When `package-lock.json` adds 1 new lib, regular Docker re-downloads ALL 500 packages. With **`--mount=type=cache`**, 499 stay cached locally!

### 3. Go & Rust / Maven Cache Mount Examples

**Go Module + Compiler Cache:**

```dockerfile
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    go build -o /out/app ./cmd/api
```

### 4. Read-Only Bind Mount (`--mount=type=bind`) Skipping COPY!

**Read Lockfiles Directly From Build Context Without Emitting a COPY Layer:**

```dockerfile
RUN --mount=type=bind,source=package.json,target=package.json \
    --mount=type=bind,source=package-lock.json,target=package-lock.json \
    --mount=type=cache,target=/root/.npm \
    npm ci
```

### 5. Sharing Apt Cache Safely With `sharing=locked`

**Prevent Concurrent Apt Lock Collisions Across Parallel Builds:**

```dockerfile
RUN rm -f /etc/apt/apt.conf.d/docker-clean
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends jq
```

### 6. Inspecting Full Build Progress

**Terminal — Print Untruncated Build Logs:**

```bash
$ docker build --progress=plain .
```

### 7. Forwarding Private Git SSH Keys (`--ssh`)

- `RUN --mount=type=ssh git clone git@github.com:...` + `docker build --ssh default` clones private repos WITHOUT baking SSH keys into layers!

### 8. Common BuildKit Mistakes

- ❌ Putting `npm install` + `rm /root/.npm` alongside a cache mount (not needed — cache mounts NEVER commit to the image layer!).
- ❌ Leaving Debian's `docker-clean` apt hook active when trying to cache `/var/cache/apt`.

### 9. Key Points

- ✅ Include `# syntax=docker/dockerfile:1` at top of modern Dockerfiles.
- ✅ Speed up `npm`, `pip`, `go`, `cargo`, `maven` 5x with `--mount=type=cache`.
- ✅ Use `--mount=type=secret` & `--ssh` instead of insecure `ARG` keys.
- ✅ Debug opaque step errors cleanly using `docker build --progress=plain`.

---

## Page 18 — Multi-Arch Builds (buildx)

*Apple Silicon M1–M4 ARM64 vs Cloud x86_64 AMD64, Manifest Lists & Cross-Compile*

> [!TIP]
> Images built on Mac M1/M2/M3 default to linux/arm64 and crash with 'exec format error' on standard x86_64 servers unless built via buildx!

### 1. Why Multi-Architecture Manifest Lists Matter

```mermaid
flowchart TD
    P["myorg/api:1.2 (Manifest List)"] --> C0["linux/amd64 (Cloud Intel/AMD)"]
    P --> C1["linux/arm64 (Mac M-Series / AWS Graviton)"]
```

- When someone runs `docker pull myorg/api:1.2`, Docker automatically pulls ONLY the binary matching their CPU architecture!

### 2. Exec Format Error Trap!

- ❌ Seeing `exec /app/server: exec format error`? You deployed an **ARM64 Mac build** onto an **AMD64 x86 Linux** VM!

### 3. Building & Pushing Both Platforms With `docker buildx`

**Terminal — Create Multi-Platform Builder & Push Directly to Registry:**

```bash
$ docker buildx create --name multi --use --bootstrap
$ docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t ghcr.io/acme/api:1.2.0 --push .
# Note: Multi-platform manifests push directly to registry (--load handles 1 arch only!)
```

### 4. Quick Single Platform Fix on Mac

**Terminal — Force Target Arch Locally:**

```bash
$ docker build \
  --platform linux/amd64 \
  -t api:prod .
```

### 5. Zero-QEMU Native Cross-Compilation (10x Faster!)

**Use BuildKit Built-In $BUILDPLATFORM & $TARGETARCH for Go/Rust/JS:**

```dockerfile
FROM --platform=$BUILDPLATFORM golang:1.24 AS builder
ARG TARGETOS TARGETARCH
WORKDIR /src
COPY . .
# Compiles ARM64 binary cleanly at native CPU speed WITHOUT slow QEMU emulation!
RUN GOOS=$TARGETOS GOARCH=$TARGETARCH go build -o /out/app ./cmd/api
```

### 6. Inspect Remote Image Platforms

**Terminal — Verify Manifest Supported CPUs:**

```bash
$ docker buildx imagetools \
  inspect nginx:alpine
```

### 7. QEMU Emulation Speed Caveat

> [!NOTE]
> Compiling C++/Rust via QEMU (`--platform linux/amd64` on ARM Mac) is **5x–15x slower** — cross-compile natively with `$BUILDPLATFORM` or build on CI runners!

### 8. Common Multi-Arch Mistakes

- ❌ Trying `docker buildx build --platform linux/amd64,linux/arm64 --load` (`--load` only accepts a SINGLE architecture locally — use `--push`!).
- ❌ Downloading hardcoded `_amd64.tar.gz` URLs inside Dockerfile instead of using `${TARGETARCH}`!

### 9. Key Points

- ✅ Always check `--platform linux/amd64` if building on Apple Silicon for x86 servers.
- ✅ Build combined manifests cleanly with `docker buildx build --platform ... --push`.
- ✅ Replace hardcoded download arch strings with BuildKit **`$TARGETARCH`**.
- ✅ Prefer `--platform=$BUILDPLATFORM` native cross-compiles over QEMU.

---

## Page 19 — Volumes, Binds & tmpfs

*Where Persistent DB Data Lives, Bind Mounts for Local Dev & Read-Only Flags*

> [!TIP]
> Use Named Volumes (-v pg_data:/var/lib/...) for Databases & state in prod; use Bind Mounts (-v ./src:/app/src) ONLY for local live-reload dev!

### 1. The 3 Docker Storage Mount Types Compared

| Mount Type | Syntax Example | Managed By | Best Real-World Role |
|---|---|---|---|
| Named Volume | -v pgdata:/var/lib/postgresql/data | Docker Engine! | Databases (Postgres/MySQL/Redis), uploads |
| Bind Mount | -v "$PWD/src:/app/src" | Host OS File Path | Local dev hot-reload source code sync |
| tmpfs Mount | --tmpfs /tmp/cache:rw,size=64m | Host RAM ONLY! | Temporary secrets, sensitive scratch data (Linux!) |

### 2. Visualizing Where Mounts Point

```mermaid
flowchart LR
    N0["Named Volume — /var/lib/docker/volumes/"] --> N1["Container Restart? — Data 100% Preserved!"]
    N1 --> N2["Shared Across — Updated Containers!"]
```

### 3. Read-Only Bind Safety (`:ro`)

**Terminal — Block Container Writes to Config:**

```bash
$ docker run -v ./nginx.conf:/etc/nginx/nginx.conf:ro nginx
```

### 4. Modern Readable `--mount` Syntax!

**Terminal — Explicit Type, Source, Target & Fails Cleanly if Host Dir Missing:**

```bash
$ docker run --mount type=volume,src=pg_data,target=/var/lib/postgresql/data \
  postgres:17-alpine
$ docker run --mount type=bind,src="$PWD/cfg.json",dst=/app/cfg.json,readonly api
```

### 5. Populate Volume Behavior!

- Named Volume mounting over a **non-empty** image folder copies existing image files in; **Bind Mounts hide** underlying image files cleanly!

### 6. WATCH: Bind Mount Hiding `node_modules`!

> [!NOTE]
> Mounting `-v ./:/app` overwrites the container's compiled `/app/node_modules` with your host's empty folder — fix with anonymous volume `-v /app/node_modules` or Compose `watch`!

### 7. Common Storage Mistakes

- ❌ Running Postgres with ZERO `-v` mount -> `docker compose down` / upgrade deletes every database table cleanly gone!
- ❌ Mounting `-v .:/app` in production instead of baking code into an immutable image!

### 8. Key Points

- ✅ Always store DB files inside **Named Volumes** (`docker volume create`).
- ✅ Always mount config files / certs read-only (`:ro` / `readonly`).
- ✅ Use explicit `--mount` flag cleanly in scripts for clarity.
- ✅ Never bind-mount source code in production containers.

---

## Page 20 — Volume Backup & Ops

*Listing, Inspecting, Avoiding Accidental Prune Data Loss & Tar Backup/Restore*

> [!TIP]
> NEVER casually run `docker system prune --volumes` in production — it immediately destroys stopped Named Volumes containing unattached databases!

### 1. Named Volume Management Commands

**Terminal — Inspect, Create & Safely Clean Volumes:**

```bash
$ docker volume ls
$ docker volume inspect pg_data        # Shows Host Mountpoint path
$ docker volume create app_uploads
$ docker volume rm unused_vol          # Fails safely if attached!
```

### 2. Anonymous vs Named Volumes

- ❌ Dockerfile `VOLUME /data` creates ugly random-hash anonymous volumes that pile up silently unless explicitly named at `run`!

### 3. Portable Backup & Restore of ANY Docker Volume (Alpine Helper!)

**Terminal — Archive Any Volume Into backup.tar.gz + Restore to New Server Cleanly:**

```bash
# 1. Stop writes (or snapshot DB cleanly via pg_dump/mysqldump FIRST for live DBs!):
$ docker run --rm -v pg_data:/data:ro -v "$PWD:/bak" alpine tar czf /bak/vol.tar.gz -C /data .

# 2. Restore onto fresh target volume:
$ docker run --rm -v pg_data_new:/data -v "$PWD:/bak" alpine tar xzf /bak/vol.tar.gz -C /data
```

### 4. Always Prefer Logical Dumps on Live Databases!

**Zero-Corruption Live DB Backup Via docker exec:**

```bash
# Never raw-tar an actively writing Postgres/MySQL directory! Use DB tools:
docker exec dev-pg pg_dump -U postgres app_db > dump_$(date +%F).sql
# Restore cleanly:
docker exec -i dev-pg psql -U postgres app_db < dump.sql
```

### 5. UID Permission Fix on Host Bind Folders

- When container writes files as root (`0:0`), host user can't edit them! Run `--user "$(id -u):$(id -g)"` or match `USER 1000:1000`!

### 6. Why Compose Projects Prefix Names!

> [!NOTE]
> Compose names volumes `<folder>_pg_data`. Rename your project folder and Compose generates a *brand new empty* volume unless you set `external: true` or explicit `name:`!

### 7. Common Volume Data-Loss Mistakes

- ❌ Running `docker compose down -v` without thinking (`-v` DELETES all project named volumes!).
- ❌ Backing up running Postgres/MongoDB raw `/var/lib/...` files while DB writes are mid-flight (corrupt pages!).

### 8. Key Points

- ✅ Treat **`docker compose down -v`** & **`prune --volumes`** with extreme caution!
- ✅ Dump live running databases cleanly via **`pg_dump` / `mysqldump` / `mongodump`**.
- ✅ Migrate static upload volumes cleanly with temporary `alpine` tar containers.
- ✅ Pin explicit volume `name:` in `compose.yaml` to avoid folder-rename traps.

---

## Page 21 — Networking & Service DNS

*User-Defined Bridge vs Default Bridge, Internal DNS Names, Host & Host.Docker.Internal*

> [!TIP]
> On User-Defined Bridge networks (default in Compose), containers reach each other cleanly by service NAME (http://db:5432) — NEVER hardcode container IPs!

### 1. How User-Defined Bridge DNS Works

```mermaid
flowchart LR
    N0["api Container — fetch('http://redis:6379')"] --> N1["Docker Embedded DNS — 127.0.0.11 Resolves!"]
    N1 --> N2["redis Container — 172.18.0.3 Replies!"]
```

- Never rely on legacy default `bridge` (`docker0`) — it lacks automatic DNS resolution by container name!

### 2. Network CLI Commands

**Terminal — Create & Attach Custom Bridge:**

```bash
$ docker network create app-net
$ docker run -d --network app-net \
  --name cache redis:7-alpine
```

### 3. The 4 Core Docker Network Drivers

| Network Driver | Isolation & IP Behavior | Best Use Case |
|---|---|---|
| User Bridge (--network app-net) | Isolated virtual LAN + Automatic DNS by name! | 95% of apps & all Compose stacks! |
| host (--network host) | No network isolation — shares Host IPs directly! | Ultra-low-latency Linux networking (no Mac/Win port map!) |
| none (--network none) | Zero internet, zero LAN (loopback 127.0.0.1 ONLY) | Air-gapped untrusted batch parsers / security sandboxes! |
| overlay | Spans multiple physical Docker hosts encrypted | Docker Swarm multi-host clusters |

### 4. Calling a Host Service From Inside Container!

**Don't Use localhost Inside Container (`localhost` = Container Itself!):**

```bash
// Inside container, localhost:5432 connects to container port 5432 (FAILS!)
// Use special DNS alias host.docker.internal:
DATABASE_URL=postgres://user:pass@host.docker.internal:5432/mydb
// On Linux Engine: add `--add-host=host.docker.internal:host-gateway` cleanly!
```

### 5. Isolating Backend DBs Safely

- ✅ Put `db` on an `internal: true` network so `api` reaches `db`, while `db` has zero outbound internet access!

### 6. Server Inside Container MUST Bind `0.0.0.0`!

> [!NOTE]
> If your dev server (`vite`, `flask`, `uvicorn`) inside a container binds `127.0.0.1`, port mapping `-p 5173:5173` **REFUSES CONNECTIONS** — pass `--host 0.0.0.0`!

### 7. Common Networking Mistakes

- ❌ Connecting container -> host via `localhost` instead of `host.docker.internal`.
- ❌ Calling sibling container on `172.17.0.2` hardcoded IP (breaks after restart — use container/service name!).

### 8. Key Points

- ✅ Create **User-Defined Bridge** networks (automatic in Compose) for DNS.
- ✅ Reach sibling services by name (`redis://cache:6379`, `postgres://db:5432`).
- ✅ Always bind containerized web/dev servers cleanly to **`0.0.0.0`**.
- ✅ Lock untrusted worker jobs offline cleanly with **`--network none`**.

---

## Page 22 — Port Mapping & Firewalls

*-p Host:Container Syntax, 127.0.0.1 Local Binding & The UFW Public Exposure Trap*

> [!TIP]
> Always bind DB/internal ports as -p 127.0.0.1:5432:5432! Bare -p 5432:5432 binds 0.0.0.0 and can BYPASS Ubuntu UFW firewall rules publicly!

### 1. How Port Mapping Routes Traffic Into Containers

```mermaid
flowchart LR
    N0["Browser / Host — http://localhost:8080"] --> N1["Host Port :8080 — Maps -> :80"]
    N1 --> N2["Container Port :80 — Nginx Listens on 0.0.0.0"]
```

**Left = Host OS Side | Right = Container Side:**

```bash
docker run -p 8080:80 nginx            # Public 0.0.0.0:8080 -> Container :80
docker run -p 127.0.0.1:5432:5432 pg   # Localhost ONLY -> Container :5432!
```

### 2. Container-to-Container Port Rule!

- ✅ Containers on the **same Docker network** do NOT even need `-p` published ports to talk — `api` hits `db:5432` directly!

### 3. CRITICAL Security Trap: Docker Bypasses UFW Firewall!

- ❌ On Linux VPS servers with `ufw` blocking port 6379, running `-p 6379:6379` inserts direct **`iptables` NAT DOCKER rules BEFORE UFW**, exposing your Redis/DB to the entire public internet!!

- ✅ **Fix #1:** Omit `ports:` on DBs inside Compose completely (only proxy/API needs access!). **Fix #2:** Use **`127.0.0.1:6379:6379`**!

### 4. Dynamic Random Host Ports (-P)

**Terminal — Inspect Ephemeral Assigned Ports:**

```bash
$ docker run -d -P --name w nginx
$ docker port w
# 80/tcp -> 0.0.0.0:32768
```

### 5. Port Syntax Variations Reference

| Flag | Meaning | Protocol |
|---|---|---|
| -p 8080:80 | All interfaces 0.0.0.0:8080 -> :80 | TCP default |
| -p 127.0.0.1:8080:80 | Loopback ONLY! Safe on servers! | TCP default |
| -p 53:53/udp | Explicit UDP packet forwarding | UDP |

### 6. Fixing 'Bind Address Already in Use'

- Host port 80 busy? Change **left side only** (`-p 8081:80`) — Nginx inside stays at 80 cleanly!

### 7. Don't Publish Ports Twice!

> [!NOTE]
> Only ONE container at a time can bind host `:80` — put Nginx/Caddy/Traefik reverse proxy on `80/443` routing cleanly to 10 app containers by domain name!

### 8. Common Port Mistakes

- ❌ Swapping order (`-p 80:8080` when container listens on 8080 -> connection reset!). Remember **`Host:Container`** alphabetical `H` before `C`!
- ❌ Leaving `-p 5432:5432` open globally on cloud VPS instances.

### 9. Key Points

- ✅ Mnemonic: **`Host : Container`** (`-p hostPort:containerPort`).
- ✅ Omit `ports:` on internal DB/Redis services in multi-container Compose stacks.
- ✅ Prefix `127.0.0.1:` when publishing dev/admin ports locally or on VPS.
- ✅ Route multiple web apps through one reverse proxy (**Caddy / Nginx / Traefik**).

---

## Page 23 — Compose v2 Basics

*Declarative compose.yaml Stacks, up/down/logs/exec CLI & Auto Network Wiring*

> [!TIP]
> Use modern `compose.yaml` (no deprecated `version:` key!) and V2 CLI `docker compose` (with a space, not hyphenated docker-compose)!

### 1. How Docker Compose Wires a Multi-Container Stack

```mermaid
flowchart TD
    P["docker compose up -d (Default Bridge Net)"] --> C0["api (:3000)"]
    P --> C1["postgres (Volume)"]
    P --> C2["redis (Cache)"]
```

### 2. Deprecated Keys to Drop!

- ❌ Omit top-level **`version: '3.8'`** (obsolete warning in Compose v2!). Start straight at `services:`!

### 3. Clean Production-Ready compose.yaml Blueprint

**API + Postgres Database + Persistent Named Volume:**

```yaml
services:
  api:
    build: .
    ports: ["3000:3000"]
    environment:
      DATABASE_URL: postgres://app:pw@db:5432/shop
    depends_on:
      db: { condition: service_healthy }
  db:
    image: postgres:17-alpine
    environment: { POSTGRES_USER: app, POSTGRES_PASSWORD: pw, POSTGRES_DB: shop }
    volumes: [pg_data:/var/lib/postgresql/data]
volumes:
  pg_data:
```

### 4. Essential Compose Commands

| Command | Action |
|---|---|
| docker compose up -d --build | Rebuild & start stack detached |
| docker compose down | Stop + remove containers & net |
| docker compose logs -f api | Stream logs for api service |
| docker compose exec api sh | Open shell inside api service |
| docker compose ps | Check state & health of services |

### 5. Compose `up -d --wait` (CI Automation!)

- ✅ `docker compose up -d --wait` blocks until **all services pass healthchecks**, ideal before running Playwright/integration tests in CI!

### 6. Running One-Off Migrations With Compose

**Terminal — Execute Migration Task Cleanly With Attached Net & Env:**

```bash
$ docker compose run --rm api npx prisma migrate deploy
# Uses api's env vars + network cleanly, then auto-deletes container!
```

### 7. Multiple Compose Files (Overrides!)

- Keep base config in `compose.yaml`; Compose automatically merges **`compose.override.yaml`** in dev (or pass `-f compose.yaml -f compose.prod.yaml`)!

### 8. Common Compose Mistakes

- ❌ Running `docker compose down -v` unintentionally (deletes all named DB volumes!).
- ❌ Leaving `build: .` stale after `package.json` updates without passing `up --build`.

### 9. Key Points

- ✅ Name file **`compose.yaml`** and drop legacy `version:` headers.
- ✅ Services talk cleanly via service name (`db:5432`, `redis:6379`).
- ✅ Run migrations cleanly with `docker compose run --rm api ...`.
- ✅ Always pass `--build` when code/dependencies changed before `up`.

---

## Page 24 — Compose Health & Startup

*Why depends_on Alone Fails Race Conditions & Proper service_healthy Readiness Checks*

> [!TIP]
> Bare `depends_on: [db]` ONLY waits for the container process to start — NOT for Postgres/MySQL to finish booting! Always pair with condition: service_healthy!

### 1. The Classic DB Startup Race Bug vs Healthcheck Cure!

```mermaid
flowchart LR
    N0["1. db Container Starts — Postgres Still Booting..."] --> N1["2. healthcheck Probe — pg_isready Succeeds!"]
    N1 --> N2["3. healthy Status — Compose Unblocks api!"]
    N2 --> N3["4. api Connects OK — Zero ECONNREFUSED!"]
```

### 2. Without `service_healthy`

- ❌ App tries connecting at 0.3s while Postgres takes 2s -> **`ECONNREFUSED db:5432`** crash!

### 3. Ready-to-Copy DB Healthchecks + Condition Syntax

**Postgres / MySQL / Redis Verified Compose Probes:**

```yaml
services:
  api:
    depends_on:
      db: { condition: service_healthy }
  db:
    image: postgres:17-alpine
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d shop"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s
```

### 4. Redis & MySQL Probe Commands

**Quick Snippets:**

```yaml
# Redis:
test: ["CMD", "redis-cli", "ping"]
# MySQL:
test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
```

### 5. Dockerfile HEALTHCHECK for Web APIs

**Let Orchestrators Know When HTTP Service Is Actually Serving:**

```bash
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:3000/healthz').then(r=>process.exit(r.ok?0:1))"
```

- Tiny Node/Go inline check avoids installing `curl` just for healthchecks (keeps Distroless/Alpine minimal!)!

### 6. Also Retry DB in App Code!

- ✅ In distributed prod clouds, `api` & `db` start independently — add exponential startup connection retries in your app too!

### 7. `start_period` Grace Window

> [!NOTE]
> Always set `start_period: 15s–30s` on heavy JVM/Spring Boot or first-init databases so slow boot probes don't count toward `retries` failure limits!

### 8. Common Healthcheck Mistakes

- ❌ Testing `curl` inside a healthcheck when `curl` isn't installed inside `node:slim` / `alpine` -> perpetually stays `unhealthy`!
- ❌ Setting `depends_on: [db]` assuming database queries are immediately ready.

### 9. Key Points

- ✅ Pair **`depends_on`** cleanly with **`condition: service_healthy`**.
- ✅ Give slow services generous `start_period` before failing.
- ✅ Probe `127.0.0.1:PORT/healthz` via Node/Go/curl depending on tools present.
- ✅ Build resilient DB connection retry logic directly inside app startup.

---

## Page 25 — Compose Dev & Profiles

*Docker Compose develop.watch Sync, Bind Mount Traps & Optional Service Profiles*

> [!TIP]
> Modern Compose v2.22+ `develop.watch` syncs source code smoothly and auto-rebuilds ONLY when package.json changes — beating clunky node_modules volume hacks!

### 1. Modern Dev Hot-Reload With `develop: watch`!

**Smart File Sync vs Full Package Rebuild Rules:**

```yaml
services:
  web:
    build: { context: ., target: dev }
    develop:
      watch:
        - action: sync          # Copies changed files instantly without rebuild!
          path: ./src
          target: /app/src
        - action: rebuild       # Auto-rebuilds image if dependencies change!
          path: package.json
```

**Terminal — Start Live Watch Mode:**

```bash
$ docker compose watch
```

### 2. Classic Bind Mount Workaround

**Preserve Container Deps:**

```yaml
volumes:
  - ./src:/app/src
  - /app/node_modules # Guard!
```

### 3. Conditional Services With Compose `profiles`!

**Keep Heavy Admin/Debug UIs Disabled Until Requested:**

```yaml
services:
  pgadmin:
    image: dpage/pgadmin4
    profiles: ["tools"]    # Skipped during normal `docker compose up`!
    ports: ["5050:80"]
```

**Terminal — Activate Optional Tools Profile:**

```bash
$ docker compose --profile tools up -d
```

### 4. Compose `.env` Variable Substitution

**Read Automatic `.env` Next to compose.yaml:**

```yaml
image: postgres:${PG_VER:-17}
ports: ["${API_PORT:-3000}:3000"]
```

### 5. `env_file:` vs `environment:` Priority

- **`.env` file** populates `${VAR}` inside `compose.yaml` itself; **`env_file: [.env.app]`** injects variables directly INSIDE the container (where explicit `environment:` entries win!).

### 6. Split Large Monorepo Compose

**`include:` Directive (v2.20+):**

```yaml
include:
  - ./infra/db.yaml
  - ./infra/redis.yaml
```

### 7. Compose Variable Leak Tip

> [!NOTE]
> Putting `env_file: .env` loads secrets cleanly at runtime — still remember to keep `.env` listed inside **`.gitignore`** AND **`.dockerignore`**!

### 8. Common Dev Compose Mistakes

- ❌ Forgetting `--polling` / host watch limits (`fs.inotify.max_user_watches`) when file-watch misses edits.
- ❌ Confusing `.env` (substitutes `${VAR}` in yaml) with `env_file:` (loads inside container).

### 9. Key Points

- ✅ Try `docker compose watch` (`sync` + `rebuild`) for smooth containerized dev.
- ✅ Hide pgAdmin / Mailhog / Prometheus cleanly under `profiles: ["tools"]`.
- ✅ Provide fallback defaults `${PORT:-3000}` inside `compose.yaml`.
- ✅ Include modular infra files cleanly via `include:` in big stacks.

---

## Page 26 — Language Dockerfiles

*Production Multi-Stage Recipes for Node/React, Python, Go & Java/.NET*

> [!TIP]
> Notice every great language Dockerfile shares 4 rules: lockfiles first, cache mount / multi-stage, non-root USER & slim/distroless/scratch final stage!

### 1. Next.js / Node.js Standalone Production Image (~120 MB)

**Multi-Stage With Non-Root `node` User:**

```dockerfile
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder --chown=node:node /app/.next/standalone ./
USER node
CMD ["node", "server.js"]
```

### 2. Go Ultra-Tiny Static Binary (~12 MB!)

**CGO_ENABLED=0 Static Scratch:**

```dockerfile
FROM golang:1.24-alpine AS build
WORKDIR /src
COPY go.* ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build \
    -ldflags="-s -w" -o /app .
FROM scratch
COPY --from=build /app /app
USER 65534:65534
ENTRYPOINT ["/app"]
```

### 3. Fast Modern Python (uv + python:3.13-slim ~160 MB)

**No Root Pip Warnings, Fast Locked Install via uv:**

```dockerfile
FROM python:3.13-slim AS base
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/uv
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project
COPY . .
RUN useradd -m app && chown -R app /app
USER app
CMD ["uv", "run", "--no-sync", "uvicorn", "main:app", "--host", "0.0.0.0"]
```

### 4. Java / .NET Slim Runtime

- ✅ **Java:** Build JAR in `eclipse-temurin:21-jdk` -> copy ONLY `app.jar` into `21-jre-alpine`!
- ✅ **.NET:** `dotnet/sdk:8.0` -> `dotnet publish` -> `mcr.microsoft.com/dotnet/aspnet:8.0-chiseled`!

### 5. CRITICAL Python Env Vars (`PYTHONUNBUFFERED=1`)

- Without `PYTHONUNBUFFERED=1`, Python buffers `print()` in RAM and `docker logs` looks completely frozen during hangs!

### 6. Static SPA React/Vue -> Nginx Config Tip

- Always mount/copy an Nginx `try_files $uri /index.html;` config so SPA deep URLs (`/users/42`) don't `404` on browser refresh! Use `nginxinc/nginx-unprivileged:alpine` for zero-root security (`:8080`)!

### 7. Strip Binaries for Tiny Images

> [!NOTE]
> Adding `-ldflags="-s -w"` in Go (or `dotnet publish /p:PublishTrimmed=true`) strips debug symbols cleanly, cutting compiled image sizes by 30%–50%!

### 8. Common Language Image Mistakes

- ❌ Running `vite dev` or `flask run --debug` inside production Dockerfiles (`npm run build` + Nginx / Gunicorn / compiled binary!).
- ❌ Leaving `PYTHONUNBUFFERED` unset in Python services (invisible stdout logs!).

### 9. Key Points

- ✅ Always use **multi-stage builds** separating SDK compilers from thin runtimes.
- ✅ Always set `PYTHONUNBUFFERED=1` & `HOST=0.0.0.0` in web app images.
- ✅ Create a dedicated **non-root `USER`** in every production Dockerfile.
- ✅ For Node SPA frontends, build static `dist/` into **unprivileged Nginx**.

---

## Page 27 — Resource Limits & Restarts

*--memory, --cpus, Preventing Host RAM Starvation, Restart Policies & Graceful Stop*

> [!TIP]
> Always configure memory limits (`mem_limit`) on containers in shared servers — otherwise one runaway memory leak crashes the host Linux kernel!

### 1. Limiting Container CPU & RAM Safely

**Terminal — CLI Flags + Docker Compose v2 Limits:**

```bash
$ docker run -d --memory="512m" --cpus="1.5" \
  --restart unless-stopped api:1.0
```

**In compose.yaml deploy.resources:**

```yaml
services:
  api:
    deploy:
      resources:
        limits: { cpus: "1.50", memory: 512M }
        reservations: { memory: 128M }
```

### 2. Why Node/Java Need Flag Awareness!

- Old runtimes read **Host** RAM instead of container `cgroup` cap -> Modern Node 20+, Java 17/21+, & .NET 8+ respect container cgroups automatically (in Node you can still set `NODE_OPTIONS=--max-old-space-size=384`)!

### 3. The 4 Docker Restart Policies Compared

| Policy | On Crash (Non-Zero) | On Clean Exit 0 | On Host Server Reboot |
|---|---|---|---|
| no (default) | Never restarts | Never | Never |
| on-failure[:5] | Restarts (up to N) | Stays stopped | ONLY if crashed before reboot |
| unless-stopped | Restarts cleanly | Restarts unless `docker stop`! | Auto-starts! (GREAT for prod) |
| always | Always restarts | Always restarts! | Auto-starts even if manually stopped! |

### 4. Graceful Shutdown Window

**Give DB Time to Flush:**

```yaml
stop_grace_period: 30s
# Default is 10s before SIGKILL!
```

### 5. Preventing Fork-Bomb DoS (`--pids-limit`)

**Terminal — Cap Process Count Per Container:**

```bash
$ docker run --pids-limit=200 api
```

### 6. Live Memory Pressure Check

**Terminal — Catch Near-OOM Services Early:**

```bash
$ docker stats --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.MemPerc}}'
```

### 7. Wait: `mem_limit` Triggers Swap + Kill

> [!NOTE]
> By default `--memory 512m` implicitly allows `512m RAM + 512m Swap`. Pass `--memory-swap 512m` cleanly if strict hard RAM-only caps are needed!

### 8. Common Resource Mistakes

- ❌ Using `restart: always` on a broken container crashing in 10ms -> CPU 100% infinite restart loop filling disk logs!
- ❌ Setting `stop_grace_period` too short (5s) on heavy Postgres/Kafka containers forcing slow crash recovery next boot!

### 9. Key Points

- ✅ Cap **`memory`** & **`cpus`** on every production workload.
- ✅ Choose **`unless-stopped`** cleanly for daemons; **`on-failure:3`** for retry jobs.
- ✅ Grant generous **`stop_grace_period: 30s+`** on stateful databases.
- ✅ Monitor OOM Exit `137` (`State.OOMKilled`) & memory % regularly.

---

## Page 28 — Container Security Core

*Non-Root USER, Never Mount docker.sock, Read-Only RootFS & Dropping Capabilities*

> [!TIP]
> By default, container processes run as UID 0 (root)! Always create & switch to a dedicated non-root USER inside your Dockerfile!

### 1. Hardening Checklist: 5 High-Impact Controls

| Security Control | Flag / Directive | Attack Blocked |
|---|---|---|
| Non-Root USER | USER 10001:10001 (or USER node) | Prevents root escalation if app RCE + bind breakouts! |
| Drop All Linux Caps | --cap-drop=ALL (+ only needed net_bind) | Blocks kernel network sniffing, raw sockets & trace! |
| Read-Only RootFS | --read-only + --tmpfs /tmp | Stops malware dropping scripts/binaries onto disk! |
| No New Privs | --security-opt=no-new-privileges:true | Blocks setuid privilege escalation binaries |
| Never Mount Docker Socket! | AVOID -v /var/run/docker.sock:... | Socket access = FULL instant root access to host server! |

### 2. Creating Clean Non-Root User Across OSes

**Alpine & Debian Non-Root Standard Pattern:**

```bash
# Debian / Ubuntu / Slim:
RUN groupadd -r app && useradd -r -g app -u 10001 app
# Alpine:
RUN addgroup -S app && adduser -S -G app -u 10001 app

COPY --from=builder --chown=app:app /app /app
USER 10001:10001 # Numeric UID lets Kubernetes runAsNonRoot verify statically!
```

### 3. Why Numeric UID (`10001`) Beats Name!

- ✅ Kubernetes **`runAsNonRoot: true`** fails on string names (`USER node`) because it can't tell UID without booting — **`USER 10001`** works everywhere!

### 4. Compose Hardened Web Service Template

**Defense-in-Depth Production Service:**

```yaml
services:
  api:
    image: ghcr.io/acme/api:1.2.0
    read_only: true
    tmpfs: ["/tmp:size=32m"]
    cap_drop: ["ALL"]
    security_opt: ["no-new-privileges:true"]
```

### 5. Non-Root Ports Rule (`> 1024`)

- Non-root users can't bind port `80`/`443` directly — listen on `:3000`/`:8080` inside container and map `-p 80:8080` outside!

### 6. Wait: Need Docker Builds in CI Without Socket?

> [!NOTE]
> Need to build images inside CI? Use **Kaniko**, **BuildKit Rootless**, or isolated VM runners instead of passing `--privileged` or mounting `/var/run/docker.sock`!

### 7. Common Security Mistakes

- ❌ Adding `--privileged` to 'fix permission errors' (grants ALL host kernel/device hardware control cleanly breaking isolation!).
- ❌ Leaving default UID `0` (root) running exposed public Node/Python APIs.

### 8. Key Points

- ✅ Run every production service as numeric non-root **`USER 10001`** cleanly.
- ✅ Add **`--cap-drop=ALL`** + **`no-new-privileges:true`** + **`read_only`** cleanly.
- ✅ Listen on unprivileged high ports (`>= 1024`, e.g. `8080`).
- ✅ NEVER grant `--privileged` or mount `docker.sock` on public-facing services.

---

## Page 29 — CVE Scanning & SBOMs

*Docker Scout, Trivy CVE Scans, Fixing Base Image CVEs & Cosign Image Signing*

> [!TIP]
> Scan EVERY built container image in CI with Trivy or Docker Scout and fail builds cleanly on unpatched CRITICAL CVEs!

### 1. Container Supply-Chain Security Flow

```mermaid
flowchart LR
    N0["1. Build Minimal — Distroless / Slim"] --> N1["2. Scan CVEs — trivy / docker scout"]
    N1 --> N2["3. Generate SBOM — Software Inventory"]
    N2 --> N3["4. Sign Digest — cosign sign + Push"]
```

### 2. Scanning Images Instantly With Trivy & Docker Scout

**Terminal — CLI Vulnerability Audits:**

```bash
# 1. Docker built-in Scout CVE report:
$ docker scout cves my-api:1.2.0
$ docker scout recommendations my-api:1.2.0   # Shows newer patched base!

# 2. Aqua Security Trivy (Industry Standard Open Source CI Scanner!):
$ trivy image --severity HIGH,CRITICAL --exit-code 1 my-api:1.2.0
```

### 3. Ignore Unfixed Noise Flag

- ✅ Pass `--ignore-unfixed` to `trivy` in CI so builds fail ONLY on CVEs that actually have upstream fixes available!

### 4. Generate SBOM (Software Bill of Materials)

**Terminal — Audit Every OS & npm Library:**

```bash
$ docker sbom my-api:1.2.0
# Or CycloneDX via trivy:
$ trivy image -f cyclonedx api:1.0
```

### 5. How Distroless Eliminates 95% of CVEs

- Most container CVE alerts come from unused tools (`curl`, `openssl` CLI, `perl`, `bash`, `tar`, `git`) sitting inside full Ubuntu/Debian bases — moving to **Distroless** / **Chainguard Wolfi** removes the unused packages AND their CVEs completely!

### 6. Verify Upstream Base Updates Weekly!

> [!NOTE]
> A passing image from 6 months ago collects new zero-day OS CVEs! Schedule weekly CI rebuilds (`--pull`) + **Dependabot / Renovate** PRs bumping Dockerfile tags!

### 7. Common Scanning Mistakes

- ❌ Scanning ONLY `package.json` while missing Critical OpenSSL / glibc OS CVEs inside your container base layer!
- ❌ Leaving `docker build` cached without `--pull` -> re-using an ancient unpatched `node:22-slim` cached layer from months ago!

### 8. Key Points

- ✅ Scan images in CI using **Trivy** (`--ignore-unfixed`) or **Docker Scout**.
- ✅ Shrink CVE counts dramatically using **Distroless**, **Alpine**, or **Chainguard**.
- ✅ Automate base-tag updates via **Renovate / Dependabot** (`digest` pinning).
- ✅ Sign production digests cleanly with Sigstore **Cosign** where compliance demands.

---

## Page 30 — Logging & Disk Hygiene

*json-file Log Rotation Trap (max-size/max-file!), docker system df & Safe Pruning*

> [!TIP]
> By default Docker's json-file logger has NO size cap — a chatty API will fill 100% of your server SSD with multi-GB JSON logs and crash your database!

### 1. CRITICAL Production Trap: Unbounded `json-file` Logs!

**Always Cap Log File Size & Count in compose.yaml OR daemon.json:**

```yaml
services:
  api:
    logging:
      driver: "json-file"   # Or "local" (compressed fast Docker default!)
      options:
        max-size: "10m"     # Rotate file cleanly at 10 MB!
        max-file: "3"       # Keep max 3 rotated files (= 30 MB max total!)
```

### 2. Global Fix: `/etc/docker/daemon.json`

**Protect ALL Containers Server-Wide:**

```json
{
  "log-driver": "local",
  "log-opts": {
    "max-size": "10m",
    "max-file": "5"
  }
}
```

### 3. Auditing & Reclaiming Wasted Docker Disk Space

**Terminal — Inspect Usage BEFORE Pruning:**

```bash
$ docker system df -v                 # Exact MB by Images, Build Cache & Volumes
$ docker image prune -f               # Deletes <none> dangling layers ONLY
$ docker builder prune --keep-storage=5g  # Keep 5GB recent build cache, drop rest!
```

### 4. Docker `local` vs `json-file`

- ✅ The **`local`** driver compresses rotated logs natively & includes safe `max-size` caps out-of-the-box (`docker logs` still works!)!

### 5. Shipping Logs Centrally (Prod Clusters)

- In production clusters, keep Docker rotating local JSON/stdout files safely while lightweight agents (**Fluent Bit / Vector / Promtail / Datadog Agent**) tail `/var/lib/docker/containers/*/*.log` cleanly into Grafana Loki / CloudWatch / Datadog!

### 6. Safe Weekly Cron Maintenance

**Terminal — Drop Unused Old Builds (>7d):**

```bash
$ docker image prune -af \
  --filter "until=168h"
```

### 7. Prune Danger Warning!

> [!NOTE]
> `docker system prune -a` deletes **stopped** rollback images you might need if a deploy fails! **NEVER** add `--volumes` automatically in cron jobs!

### 8. Common Logging/Disk Mistakes

- ❌ Ignoring `/var/lib/docker` disk usage until EC2/VPS hits `100% full` breaking SSH & Postgres writes!
- ❌ Logging raw stack traces across 5 lines instead of single-line structured JSON (`pino` / `slog`).

### 9. Key Points

- ✅ Always set **`max-size`** & **`max-file`** in `/etc/docker/daemon.json`.
- ✅ Emit single-line **structured JSON logs** directly to `stdout` / `stderr`.
- ✅ Audit disk cleanly with `docker system df` and trim build cache via `docker builder prune`.
- ✅ Never schedule unattended `--volumes` pruning on stateful servers.

---

## Page 31 — Forensics & Tools

*Testing Images With Dive, Network Packet Sniffing Sidecars & Container Debuggers*

> [!TIP]
> When an ultra-minimal Distroless container has NO shell (`sh`), attach an ephemeral netshoot/busybox sidecar sharing its PID/network namespace!

### 1. Sharing Namespace Sidecar Trick (Debug Distroless / Scratch!)

**Terminal — Attach Network & Process Tools Directly Inside Any Tiny Container!:**

```bash
# Container `api` has zero sh/curl/tcpdump? Attach busybox/netshoot onto api's net!
$ docker run --rm -it --network container:api \
  nicolaka/netshoot curl -v http://127.0.0.1:3000/healthz
# Can even inspect filesystems via `docker debug` (Docker Desktop / Scout CLI)!
```

### 2. How `--network container:<name>` Works

- ✅ The sidecar literally sees the target's exact `127.0.0.1`, DNS resolvers & sockets (`tcpdump`/`ss`/`curl`) without bloating production images!

### 3. Visualizing Wasted Layer Bytes With `dive`

**Terminal — Inspect Every Image Layer Interactively:**

```bash
$ docker run --rm -it \
  -v /var/run/docker.sock:/var/run/docker.sock \
  wagoodman/dive my-api:1.0
```

### 4. Inspecting Network Connectivity Between Containers

**Terminal — Verify DNS, Networks & Firewall Path Step-by-Step:**

```bash
$ docker network inspect mystack_default   # Lists ALL connected containers + IPs
$ docker exec api getent hosts db            # Tests internal Docker DNS lookup!
$ docker exec api nc -zv db 5432             # Tests TCP port reachability!
```

### 5. Linting Dockerfiles Catching Antipatterns (Hadolint)

**Terminal — Catch Root Users, Unpinned Apt, Missing Workdir Before Build!:**

```bash
$ docker run --rm -i hadolint/hadolint < Dockerfile
# Flags DL3006 (untagged image), DL3008 (pin apt), DL3002 (no USER root), etc.!
```

### 6. LazyDocker Terminal Dashboard

- **`lazydocker`** gives a zero-mouse TUI for live logs, stats, restart, exec & pruning across stacks!

### 7. Validating Rendered Compose YAML

**Terminal — Resolve Variables & Overlays First:**

```bash
$ docker compose config
# Prints exact merged final config!
```

### 8. Common Debugging Mistakes

- ❌ Installing `vim`, `curl`, `iputils-ping`, and `strace` inside production `Dockerfile` permanently instead of debugging with ephemeral sidecars!
- ❌ Debugging Compose env issues blindly without checking `docker compose config`!

### 9. Key Points

- ✅ Debug slim/Distroless containers cleanly via **`--network container:<id>`** sidecars.
- ✅ Audit layer efficiency cleanly with **`dive`** and Dockerfile hygiene with **`hadolint`**.
- ✅ Verify resolved `.env` & Compose overrides first via **`docker compose config`**.
- ✅ Keep prod containers minimal — keep debuggers outside production images!

---

## Page 32 — Advanced Host Security

*Rootless Docker Daemon, Seccomp Syscall Profiles, Docker Secrets & Resource Defense*

> [!TIP]
> In Docker Compose / Swarm, file-based `secrets:` mounts sensitive keys into RAM (/run/secrets/db_pw) instead of exposing them via `docker inspect` ENV!

### 1. Why File Secrets Beat Environment Variables (`ENV`)!

**Mount Secrets Only in Container RAM (/run/secrets/):**

```yaml
services:
  api:
    image: api:1.2
    secrets: [db_password]
    environment:
      DB_PASS_FILE: /run/secrets/db_password  # App reads file securely!
secrets:
  db_password:
    file: ./secrets/db_password.txt
```

### 2. Why `* _FILE` Convention Rocks

- ✅ Postgres, MySQL, MariaDB & Redis official images natively support `POSTGRES_PASSWORD_FILE` so passwords NEVER appear in `env` dumps!

### 3. Defense-in-Depth Kernel Layers

```mermaid
flowchart TB
    L0["1. App runs as Unprivileged UID 10001 (No root inside container)"]
    L0 --> L1["2. Drop ALL Linux Capabilities (--cap-drop=ALL)"]
    L1 --> L2["3. Default Docker Seccomp Profile (Blocks ~44 dangerous syscalls!)"]
    L2 --> L3["4. AppArmor / SELinux Mandatory Access Control"]
    L3 --> L4["5. Read-Only RootFS + tmpfs scratch + PID/RAM caps"]
```

### 4. Rootless Daemon Engine Mode

- Runs `dockerd` AND containers inside unprivileged user namespaces — even a zero-day daemon escape lands only as unprivileged host user!

### 5. User Namespace Remapping (`userns-remap`)

- Even if an older image forces UID 0 internally, Docker's **`userns-remap`** maps container UID `0` cleanly to unprivileged host UID `100000`!

### 6. Private Registry Security

- ✅ Never run insecure `--insecure-registry` HTTP registries in prod — require TLS + short-lived OIDC CI tokens!

### 7. Don't Run SSH Inside Containers!

> [!NOTE]
> Containers are single-process units — NEVER bake an `openssh-server` daemon inside an image; use **`docker exec`** / Bastion host cleanly!

### 8. Common Advanced Security Mistakes

- ❌ Setting `--security-opt seccomp=unconfined` disabling default kernel syscall filtering permanently.
- ❌ Committing `./secrets/db_password.txt` straight into Git repo!

### 9. Key Points

- ✅ Adopt `*_FILE` mounted secrets (`/run/secrets/`) over plain `environment` passwords.
- ✅ Keep default Docker **seccomp** & **AppArmor/SELinux** active.
- ✅ Consider **Rootless Docker** on multi-tenant build/dev servers.
- ✅ Never embed SSH daemons inside application container images.

---

## Page 33 — Podman & Ecosystem

*Docker Desktop vs Podman (Daemonless/Rootless), OrbStack, Colima & containerd*

> [!TIP]
> Because OCI Image & Compose specs are open standards, ALL your Dockerfiles & compose.yaml stacks work across Podman, OrbStack & Colima!

### 1. Modern Container Engine & Desktop Alternatives

| Tool | Architecture | License / OS | Notable Strength |
|---|---|---|---|
| Docker Desktop | VM + dockerd + Nice GUI | Paid for big cos / Win/Mac/Linux | Polished UI, Docker Scout, Extensions & Dev Watch |
| Docker Engine CE | Native Linux daemon | Apache 2.0 Free / Linux & WSL2! | Zero license restrictions directly inside Linux / WSL2 |
| Podman | Daemonless + Rootless! | Apache 2.0 Free / All OSes! | `alias docker=podman`; systemd Quadlets; zero root daemon! |
| OrbStack / Colima | Lightweight Mac Linux VM | Mac only (OrbStack paid commercial) | Ultra-fast Mac battery & blazing VirtioFS I/O! |

### 2. How Daemonless Podman Compares

```mermaid
flowchart LR
    N0["Docker Model: CLI -> root dockerd -> containerd"] --> N1["Podman Model: CLI Fork-Execs Directly (Zero Daemon!)"]
```

- Podman uses exact identical CLI syntax (`podman build`, `podman compose up`) and runs cleanly rootless under Linux `systemd`!

### 3. nerdctl (Pure containerd CLI)

- Talks straight to Kubernetes' underlying **containerd** without Docker daemon overhead!

### 4. WSL2 Native Docker Engine on Windows (Zero Desktop App!)

**Terminal — Direct Linux Engine Inside WSL2 Ubuntu:**

```bash
# Inside WSL2 Ubuntu with systemd enabled:
$ sudo apt install docker.io docker-compose-v2
# Runs free, fast, zero Electron GUI overhead!
```

### 5. OCI Image Interop Guarantee

- ✅ An OCI image built via Podman or Buildah pulls & runs seamlessly in Docker, AWS ECS & Kubernetes!

### 6. Podman Socket Compat for Tools

> [!NOTE]
> Tools needing a Docker API socket (like Testcontainers) work cleanly with Podman via `systemctl --user enable --now podman.socket` + `DOCKER_HOST`!

### 7. Common Ecosystem Mistakes

- ❌ Assuming you must rewrite Dockerfiles when switching between Docker, Colima, OrbStack, or Podman (same `Dockerfile` works cleanly everywhere!).

### 8. Key Points

- ✅ **Docker Engine CE** on Linux/WSL2 & **Podman** are 100% free & open source.
- ✅ Mac devs seeking lower RAM/battery often prefer **OrbStack** or **Colima**.
- ✅ OCI standards keep Dockerfiles & Compose YAML portable across vendors.
- ✅ Remember `docker` & `podman` share near-identical commands!

---

## Page 34 — Testcontainers in Testing

*Spinning Up Clean Ephemeral Postgres, Redis & Kafka Containers Directly From Unit Tests*

> [!TIP]
> Stop mocking SQL databases with fragile SQLite/in-memory fakes — spin up real PostgreSQL/Redis inside Testcontainers right inside Vitest/JUnit/xUnit!

### 1. Testcontainers Execution Flow in Tests

```mermaid
flowchart LR
    N0["1. Test Starts — beforeAll()"] --> N1["2. Spins Up Clean DB — Random Port :55123"]
    N1 --> N2["3. Runs Migrations — + Real SQL Queries!"]
    N2 --> N3["4. Ryuk Reaps Container — Zero Leftover State!"]
```

### 2. Real Postgres Integration Test in Node/Vitest (TypeScript)

**No Shared Staging DB Contention — Works on Any Dev Laptop & CI:**

```bash
import { PostgreSqlContainer } from '@testcontainers/postgresql';

const pg = await new PostgreSqlContainer('postgres:17-alpine').start();
const dbUrl = pg.getConnectionUri(); // Dynamic free port avoids :5432 collisions!
// Run Drizzle/Prisma migrations -> test real queries & constraints!
await pg.stop();
```

### 3. Supported Languages

- ✅ **Java** (JUnit 5 `@Container`).
- ✅ **.NET** (`Testcontainers.PostgreSql`).
- ✅ **Go** (`testcontainers-go`).
- ✅ **Python** & **Node.js/TS**!

### 4. Why Testcontainers Beats H2 / SQLite / Mocks

- ✅ Catches **real Postgres `JSONB` operators, unique constraint codes, migrations & Deadlocks** that SQLite/mocks hide completely!
- ✅ Reproducible dynamic host ports allow running **parallel test suites** safely without conflicts!

### 5. Speed Tip: Reuse Container Across Suites

- Start ONE DB container per test worker and wrap tests in rolled-back Transactions or `TRUNCATE` between specs for **< 10ms per test**!

### 6. Docker-in-CI Requirement

> [!NOTE]
> GitHub Actions (`ubuntu-latest`) includes Docker preinstalled out-of-the-box cleanly — Testcontainers runs zero-config in standard runners!

### 7. Common Testcontainer Mistakes

- ❌ Starting a brand-new 2s Postgres container for EVERY `it(...)` test instead of once in `beforeAll` (suite takes 5 mins instead of 5 secs!).
- ❌ Using `:latest` tag instead of matching exact prod DB (`postgres:17.2-alpine`).

### 8. Key Points

- ✅ Test real DB engines cleanly using **Testcontainers**.
- ✅ Match exact production image tag (`postgres:17-alpine`, `redis:7`).
- ✅ Reuse one container per suite cleanly & isolate tests by table/TX reset.
- ✅ Ryuk sidecar cleans up orphan containers even on `Ctrl+C` aborts.

---

## Page 35 — Docker in CI/CD Pipelines

*GitHub Actions build-push-action, GHA Layer Cache (type=gha) & Pushing to GHCR*

> [!TIP]
> Enable BuildKit GitHub Actions caching (cache-from: type=gha, cache-to: type=gha,mode=max) so CI builds reuse multi-stage builder layers in seconds!

### 1. Complete GitHub Actions Build + Push -> GHCR Workflow

**.github/workflows/docker.yml:**

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: docker/setup-buildx-action@v3
  - uses: docker/login-action@v3
    with: { registry: ghcr.io, username: ${{ github.actor }}, password: ${{ secrets.GITHUB_TOKEN }} }
  - uses: docker/build-push-action@v6
    with:
      push: true
      tags: ghcr.io/${{ github.repository }}:sha-${{ github.sha }}
      cache-from: type=gha
      cache-to: type=gha,mode=max
```

### 2. Why `mode=max` Matters!

- ✅ Default `mode=min` only caches final stage! Adding **`mode=max`** caches intermediate **`AS builder`** layers too!

### 3. Auto-Tagging Cleanly With `metadata-action`

**Automatically Generates Git Branch, SemVer Tag & Commit SHA Tags:**

```yaml
- id: meta
  uses: docker/metadata-action@v5
  with:
    images: ghcr.io/${{ github.repository }}
    tags: | 
      type=semver,pattern={{version}}
      type=sha
```

### 4. Registry Cache Option (Giant Repos)

**When 10GB GHA Cap Is Tight:**

```yaml
cache-from: type=registry,ref=...:buildcache
cache-to: type=registry,ref=...,mode=max
```

### 5. Standard Secure CI Build -> Scan -> Push Gate

```mermaid
flowchart LR
    N0["1. Lint + Unit Tests — Fail Fast (< 1m)"] --> N1["2. Build Image (load) — GHA Buildx Cache"]
    N1 --> N2["3. Trivy CVE Scan — Block Critical CVEs"]
    N2 --> N3["4. Push + Tag SHA — ghcr.io + Deploy!"]
```

### 6. Wait: Cache Scope Separation!

> [!NOTE]
> Building 2 services in one workflow? Add unique **`scope=api`** / **`scope=web`** (`type=gha,scope=api`) so they don't overwrite each other's 10GB GHA cache!

### 7. Common CI/CD Docker Mistakes

- ❌ Missing `docker/setup-buildx-action@v3` (breaks `type=gha` caching!).
- ❌ Pushing untested broken images directly BEFORE running Trivy & unit tests!

### 8. Key Points

- ✅ Always include `setup-buildx-action` + `cache-to: type=gha,mode=max`.
- ✅ Use unique `scope=` per service when building monorepos.
- ✅ Push immutable **SHA tags** (`github.sha`) via `metadata-action`.
- ✅ Run **Trivy** vulnerability checks BEFORE pushing to prod registries.

---

## Page 36 — Scaling & Orchestration

*Single-Host Compose vs Managed PaaS (Cloud Run / ECS) vs Docker Swarm vs Kubernetes*

> [!TIP]
> Don't jump straight to managing 20 Kubernetes YAML manifests on day 1 — single-VM Compose, AWS ECS, or Cloud Run scales 90% of teams cleanly!

### 1. Orchestration & Deployment Ladder

| Platform / Tier | Host Nodes | Complexity | When to Choose |
|---|---|---|---|
| Docker Compose + Caddy | 1 Beefy Server | Super Low | MVPs, internal tools, <50k daily users, side projects |
| Serverless Containers (Cloud Run / Fly.io) | Managed Auto-Scale | Low (Zero Infra!) | Stateless HTTP APIs scaling 0 -> 100 instances cleanly! |
| Docker Swarm / Kamal | 2–10 VMs | Low–Medium | Zero-downtime multi-VM rolling deploys cleanly without K8s tax |
| Kubernetes (EKS / GKE / k3s) | 10–1000+ Nodes | High Ops Burden | Large multi-team microservices, custom operators & auto-healing |

### 2. Compose -> Kubernetes Terminology Translation

| Docker / Compose Concept | Kubernetes Equivalent |
|---|---|
| Container | Pod (1+ tight co-located containers) |
| Service + replicas: 3 | Deployment + ReplicaSet |
| Published Port + DNS Name | Service (ClusterIP / LoadBalancer) + Ingress |
| compose secrets / .env | Secret + ConfigMap |

### 3. Zero-Downtime Single-VM Tool!

- ✅ **Kamal** or **Traefik / Caddy** + Compose healthchecks achieves blue/green zero-downtime swaps on plain VPS VMs!

### 4. Stateless Apps Scale; Stateful DBs Stay Managed!

- Run **stateless APIs / workers** inside auto-scaled containers freely; prefer **managed Cloud DBs** (RDS, Cloud SQL, Atlas) or dedicated VMs for stateful Postgres/MySQL unless you run dedicated DB operators!

### 5. Replicas in Local Compose

**Terminal — Scale Local Workers Fast:**

```bash
$ docker compose up -d \
  --scale worker=4
```

### 6. 12-Factor Container Golden Rule

> [!NOTE]
> Store ALL config in env/secrets, write logs ONLY to stdout, persist files/DB outside containers cleanly, and handle `SIGTERM` gracefully!

### 7. Common Scaling Mistakes

- ❌ Putting file uploads (`./uploads`) inside container local disk -> breaks immediately once scaling to 2+ container replicas!
- ❌ Setting up Kubernetes prematurely for a 2-container app (`1 API + 1 DB`).

### 8. Key Points

- ✅ Keep application containers **100% stateless** (uploads in S3, sessions in Redis).
- ✅ Grow cleanly: **Compose -> Cloud Run / Kamal -> ECS / Kubernetes**.
- ✅ Compose knowledge transfers cleanly to Kubernetes Pods & Deployments.
- ✅ Ensure apps shut down gracefully on `SIGTERM` before adding auto-scaling.

---

## Page 37 — Reverse Proxy & HTTPS

*Caddy / Traefik Automatic Let's Encrypt SSL, Routing Multiple Containers Safely*

> [!TIP]
> Put Caddy or Traefik in front of your Docker Compose web containers — you get automatic zero-config HTTPS Let's Encrypt certificates cleanly!

### 1. Docker Reverse Proxy Architecture

```mermaid
flowchart LR
    N0["Internet :80/:443 — HTTPS Users"] --> N1["Caddy / Traefik Proxy — Auto SSL + Rate Limit"]
    N1 --> N2["Internal Network — (api:3000 & web:80)"]
    N2 --> N3["DB Isolated — No Host Ports!"]
```

### 2. Ultra-Clean Caddy Automatic HTTPS Stack

**Only Caddy Exposes Ports 80/443 — API & DB Stay Completely Private:**

```yaml
services:
  caddy:
    image: caddy:2-alpine
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data   # Persists Let's Encrypt TLS certs cleanly!
  api:
    build: .             # NO `ports:` key! Only reachable via `caddy` on same net!
volumes:
  caddy_data:
```

### 3. 3-Line Caddyfile!

**Auto TLS + HTTP->HTTPS:**

```bash
api.myapp.com {
  reverse_proxy api:3000
}
# Done! Auto HTTPS certs!
```

### 4. Traefik Label-Driven Routing Alternative

**Services Announce Domains Directly via Compose Labels:**

```yaml
services:
  web:
    image: web:1.0
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.web.rule=Host(`app.example.com`)"
```

### 5. Preserve Real Client IP!

- Set **`app.set('trust proxy', 1)`** (Express) or read **`X-Forwarded-For`** cleanly behind Caddy/Nginx so rate-limiters don't block the proxy itself!

### 6. Persist `caddy_data` Volume!

> [!NOTE]
> Always keep **`/data`** in a persistent volume for Caddy (`acme.json` for Traefik) — deleting certs repeatedly hits Let's Encrypt weekly rate limits cleanly!

### 7. Common Proxy Mistakes

- ❌ Publishing BOTH `api` (`3000:3000`) AND proxy (`443:443`) -> attackers bypass your proxy auth/rate-limiting cleanly by hitting `:3000` directly!
- ❌ Forgetting `trust proxy` making every request appear to come from `172.18.0.2`!

### 8. Key Points

- ✅ Expose **ONLY ports 80/443** on Caddy/Nginx/Traefik publicly.
- ✅ Keep backend APIs & databases completely un-published on internal Docker nets.
- ✅ Persist reverse-proxy TLS state volumes across upgrades.
- ✅ Configure `trust proxy` inside backend apps for accurate client IPs.

---

## Page 38 — Running Databases Safely

*Init Scripts, Major Version Upgrade Traps, shm_size Memory & Connection Resilience*

> [!TIP]
> Postgres major versions (16 -> 17) are NOT disk-binary compatible! Never blindly bump image tag postgres:16 to 17 on an existing volume — pg_dump & restore!

### 1. Clean Init Scripts (`/docker-entrypoint-initdb.d/`)

**Auto-Runs .sql / .sh ONLY When Volume Initializes Fresh:**

```yaml
services:
  db:
    image: postgres:17.2-alpine
    shm_size: 256mb          # Prevents parallel query out-of-shared-mem crashes!
    volumes:
      - pg_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/01-init.sql:ro
```

### 2. Major Upgrade Rule!

- ❌ Changing `postgres:16` -> `17` on old `pg_data` fails booting immediately (`database files incompatible`)! Dump before upgrade!

### 3. CRITICAL Gotcha: `shm_size` Default Is Tiny `64 MB`!

- Docker limits `/dev/shm` to **64 MB**! Chromium headless (Playwright) AND large Postgres parallel queries crash cleanly unless raising **`shm_size: 512mb`** (or `--ipc=host`)!

### 4. Wait: Init Scripts Skip Existing Volumes!

- Files in `/docker-entrypoint-initdb.d/` execute **ONLY once** when the volume is completely empty! For schema updates later, ALWAYS use real migrations (**Prisma / Alembic / Flyway / Drizzle**)!

### 5. Timezones & Locales Consistency

**Lock UTC Across DB & App:**

```yaml
environment:
  TZ: UTC
```

### 6. Redis Persistence & Eviction Config

**Append-Only Disk Safety OR Cache Eviction Policy:**

```yaml
  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes", "--maxmemory", "256mb"]
    volumes: [redis_data:/data]
```

### 7. Always Pin Minor DB Tags Too!

> [!NOTE]
> Pin at least major version explicitly (`postgres:17-alpine`, `mongo:8.0`, `mysql:8.4`) — NEVER leave stateful databases on floating `:latest`!

### 8. Common DB Container Mistakes

- ❌ Mounting Postgres data directly on Windows NTFS host folder -> corrupt permissions/fsync failures! Always use **Named Volume**!
- ❌ Running Playwright headless Chrome in default `64MB /dev/shm` causing random tab crashes.

### 9. Key Points

- ✅ Pin explicit DB major versions (`postgres:17-alpine`, `mysql:8.4`).
- ✅ Bump **`shm_size: 256mb+`** cleanly for Postgres & headless Chromium.
- ✅ Dump/restore across major DB upgrades — never hot-swap major version tags.
- ✅ Use migration tools (`Prisma`/`Flyway`) rather than init SQL scripts after boot 1.

---

## Page 39 — Build & Pull Performance

*Trimming 1 GB Images, Build Context Hygiene, Parallel Multi-Stage & Cold-Start Speed*

> [!TIP]
> Cutting a container image from 1.2 GB down to 40 MB makes autoscaling, CI pushes, and server cold starts 10x faster!

### 1. Top 6 Quick Wins to Slash Image & Build Times

| Bottleneck | How to Spot It | Instant Optimization Fix |
|---|---|---|
| Huge Build Upload | `transferring context: 800MB` | Add .dockerignore (.git, node_modules, dist, .venv)! |
| Full OS SDK in Prod | docker images shows > 700 MB | Multi-stage build -> alpine / slim / distroless / scratch! |
| Slow Re-Downloads | `npm ci` / `pip` runs on 1 line edit | COPY lockfile BEFORE code + BuildKit --mount=type=cache! |
| Orphan Temp Files | Big tarball downloaded & deleted later | Download + unpack + `rm` inside SINGLE RUN step! |
| Sequential Steps | Independent front/back steps waiting | Split into parallel Multi-Stage AS frontend / AS backend! |
| No Registry Cache | CI starts cold from layer 0 every PR | Configure `cache-to: type=gha,mode=max` in CI! |

### 2. Parallel BuildKit Multi-Stage Trick

```mermaid
flowchart LR
    N0["Stage A: ui-build — Runs in Parallel!"] --> N1["Stage B: api-build — Runs Simultaneously!"]
    N1 --> N2["Final Stage: prod — COPY Both Outputs!"]
```

- BuildKit detects independent `FROM` stages and builds **both concurrently** across CPU cores!

### 3. Disable Unwanted Docs/Recommends

- ✅ Always pass **`--no-install-recommends`** to Debian `apt-get` and `--no-cache` to Alpine `apk add`!

### 4. Enable zstd Fast Compression (Large Images!)

**Terminal — Decompress 3x Faster on Kubernetes / Cloud Pulls:**

```bash
$ docker buildx build --output type=image,name=ghcr.io/a/b:1,compression=zstd,push=true .
```

### 5. Compare Image Size Quickly

**Terminal — Sort Cached Images by Size:**

```bash
$ docker images --format \
  '{{.Size}}\t{{.Repository}}:{{.Tag}}'
```

### 6. Remember Virtual vs Unique Disk Size!

> [!NOTE]
> Ten 150 MB containers sharing a 100 MB Node base layer ONLY consume `100 MB + 10*50 MB` (`600 MB`, not `1.5 GB`) cleanly on disk!

### 7. Common Performance Mistakes

- ❌ Leaving `RUN apt-get upgrade` inside Dockerfiles (slows builds & causes non-reproducible drift — pull newer official base tag instead!).
- ❌ Putting debug/test suites & devDependencies into production final stages.

### 8. Key Points

- ✅ Start every repo with `.dockerignore` + Multi-Stage Build.
- ✅ Copy manifests first & attach `--mount=type=cache`.
- ✅ Pass `--no-install-recommends` (Debian) / `--no-cache` (Alpine).
- ✅ Profile layer sizes immediately using `docker history` or `dive`.

---

## Page 40 — Dev Containers & Tooling

*Consistent Team Onboarding via .devcontainer.json, VS Code Integration & Tools*

> [!TIP]
> Adding a 15-line .devcontainer.json lets any new hire open VS Code -> 'Reopen in Container' with exact Node, Python, Postgres & Extensions pre-configured!

### 1. VS Code Dev Container Workflow

```mermaid
flowchart LR
    N0["1. Clone Repo — .devcontainer.json"] --> N1["2. Reopen in Container — VS Code / Codespaces"]
    N1 --> N2["3. Exact Tools Ready — Go/Node + DB + Lint"]
    N2 --> N3["4. Zero 'Works on Mac' — 100% Identical Team!"]
```

### 2. Clean Starter `.devcontainer/devcontainer.json`

**Reproducible IDE + Toolchain + Compose Integration:**

```json
{
  "name": "Node + Postgres Dev",
  "dockerComposeFile": "../compose.yaml",
  "service": "api",
  "workspaceFolder": "/workspace",
  "features": { "ghcr.io/devcontainers/features/git:1": {} },
  "customizations": {
    "vscode": { "extensions": ["dbaeumer.vscode-eslint"] }
  }
}
```

### 3. One-Command GitHub Codespaces!

- ✅ The exact same `.devcontainer.json` powers cloud **GitHub Codespaces** with zero extra config!

### 4. Keep Host Tools & Secrets Clean

- VS Code automatically forwards your host **`~/.gitconfig`** and **SSH Agent socket** securely into the Dev Container so `git push` works seamlessly with zero copied keys!

### 5. Docker Init Generator CLI!

**Terminal — Scaffold Dockerfile + Compose:**

```bash
$ docker init
# Detects Node/Python/Go/.NET!
```

### 6. `postCreateCommand` Setup Hook

> [!NOTE]
> Put `"postCreateCommand": "npm ci && npx prisma generate"` inside `devcontainer.json` so dependencies auto-install once on initial container creation cleanly!

### 7. Common Dev Container Mistakes

- ❌ Checking machine-specific host file paths into shared `devcontainer.json` mounts.
- ❌ Forgetting `.git` or large `.venv` mounts inside named volumes on macOS/Windows.

### 8. Key Points

- ✅ Standardize team onboarding cleanly with **`.devcontainer.json`**.
- ✅ Point cleanly at existing **`compose.yaml`** so DB + API share setup.
- ✅ Bootstrap starter Dockerfiles effortlessly using **`docker init`**.
- ✅ Never copy personal SSH keys — let VS Code forward SSH Agent!

---

## Page 41 — Top 10 Mistakes Decoded

*Production Outages, Security Breaches, Slow Builds & Exact Root-Cause Fixes*

> [!TIP]
> When troubleshooting ANY broken container, check 4 commands first: `docker ps -a`, `docker logs`, `docker inspect State`, and `docker exec`!

### 1. Top 10 Most Costly Docker Mistakes & Exact Fixes

| Classic Docker Mistake | What Breaks in Production | Clean Production Fix |
|---|---|---|
| Running app as root (default UID 0) | RCE attacker owns container + risk to host | Create & run as non-root `USER 10001`! |
| No log rotation (`json-file` uncapped) | Chatty logs fill 100% SSD -> crashes DB! | Set `max-size: 10m`, `max-file: 3` globally! |
| Bare `-p 5432:5432` on VPS server | Bypasses UFW firewall -> DB exposed globally! | Omit `ports:` in Compose or bind `127.0.0.1:5432:5432` |
| Copying `.` before `npm ci / pip` | Every 1-line edit rebuilds deps for mins! | Copy `package*.json` / lockfiles FIRST! |
| Missing `.dockerignore` | Leaks `.env`/`.git` & uploads 2GB to daemon! | Add `.dockerignore` ignoring `.git`, `.env*`, deps |
| Using `:latest` floating image tags | Silent breaking drift & broken rollbacks! | Pin explicit version (`postgres:17.2-alpine`, Git SHA) |
| No DB volume (`docker compose down -v`) | Every rebuild/prune wipes database tables! | Attach Named Volumes (`-v pgdata:...`); avoid `-v`! |
| Shell form `CMD node app.js` | Wraps `/bin/sh -c` -> ignores `SIGTERM`, 10s stalls! | Use Exec Array `CMD ["node", "app.js"]`! |
| No `service_healthy` on `depends_on` | API crashes with `ECONNREFUSED` before DB boots | Add `healthcheck:` + `condition: service_healthy` |
| Baking secrets via `ARG` / `ENV` / `COPY` | Tokens stay readable forever in `docker history`! | Use BuildKit `--mount=type=secret` & runtime `secrets:` |

### 2. 5-Step Container Crash Diagnostic

1. `docker ps -a` -> Check Status & Exit Code (`137` OOM, `1` App Error, `127` Missing Bin).
2. `docker logs --tail 100 <name>` -> Read exact stdout/stderr stack trace.
3. `docker inspect <name> --format '{{json .State}}'` -> Verify `OOMKilled` & `Health`.
4. `docker network inspect <net>` & `docker exec ... getent hosts db` -> Check DNS.
5. `docker run --rm -it --entrypoint sh <img_only>` -> Test isolated file layout!

### 3. Clean CRLF Script Error Fix

> [!NOTE]
> Seeing `exec ./start.sh: no such file` on Windows-authored scripts? Line endings saved as Windows **CRLF (`\r\n`)**! Set `.gitattributes` `* text=auto eol=lf`!

### 4. Quick Health Sanity Commands

**Terminal — Instant Triage One-Liner:**

```bash
$ docker compose ps
$ docker system df
```

### 5. Watch ARM64 vs AMD64 Mismatch

- ✅ See `exec format error`? Rebuild cleanly for target server via `--platform linux/amd64`!

### 6. Remember Container Philosophy

- ✅ Containers should be **immutable, replaceable cattle** — NEVER SSH in to hot-patch code in production!

---

## Page 42 — Docker Mastery Checklist

*Production Readiness Audit Across Builds, Security, Compose, Networking & Operations*

> [!TIP]
> Great containers are minimal, non-root, multi-stage, stateless, cleanly logged to stdout, and verified automatically with Trivy + CI!

### 1. The Production Container Stack Visual Blueprint

- **1. .dockerignore:** Zero Secrets & Bloat
- **2. Multi-Stage Build:** Slim / Alpine / Scratch
- **3. BuildKit Caches:** --mount=type=cache/secret
- **4. Hardened Runtime:** USER 10001 + cap_drop ALL
- **5. Supply Chain:** Trivy + Digest + SHA Tag
- **6. Compose / Cloud:** Healthchecks + Log Caps

### 2. 1. Dockerfile & Image Audit

- ✅ Complete **`.dockerignore`** present (`.git`, `.env*`, `node_modules`).
- ✅ Base images pinned cleanly (`node:22-alpine`, never `:latest`).
- ✅ Multi-stage separating build tools from runtime.
- ✅ Exec JSON array `CMD ["..."]` + clean `WORKDIR`.
- ✅ `hadolint` + `trivy` passing zero critical CVEs.

### 3. 2. Security & Secrets Audit

- ✅ Runs as **non-root numeric UID (`USER 10001`)**.
- ✅ Zero passwords/keys in `ENV`, `ARG`, or `COPY` layers.
- ✅ `--cap-drop=ALL`, `no-new-privileges`, `read-only` rootfs.
- ✅ No raw `docker.sock` mount or `--privileged` flags.
- ✅ DB ports stay private (or `127.0.0.1` loopback bound).

### 4. 3. Reliability & Ops Audit

- ✅ Explicit CPU & RAM `limits` configured cleanly.
- ✅ Log rotation active (`max-size: 10m`, `max-file: 3`).
- ✅ `HEALTHCHECK` + `condition: service_healthy` active.
- ✅ Databases stored cleanly on persistent **Named Volumes**.
- ✅ Tested automated backups (`pg_dump`/`mysqldump`).

### 5. Essential Daily Commands Recall

**Terminal — 80/20 Command Toolkit:**

```bash
$ docker compose up -d --build --wait    # Start verified stack
$ docker compose logs -f api              # Tail stdout/stderr
$ docker compose exec api sh              # Debug inside container
$ docker system df && docker builder prune # Audit & reclaim cache
```

### 6. Final Container Mindset

> [!NOTE]
> **Keep builds declarative, layers cached, images tiny & stateless, and permissions least-privilege** — treat every container as disposable and reproducible!

---
