# Docker Learning Notes

## What is Docker?

Docker is a platform that isolates applications in **containers**. A container is a lightweight, portable process that brings along everything the application needs (runtime, libraries, configuration) — independent of the host system.

---

## The three core concepts

| Term | What is it? | Analogy | In detail |
|---|---|---|---|
| **Dockerfile** | Build instructions for an image | Blueprint for a machine | Build script — a sequence of file system operations that produce an image layer by layer |
| **Image** | Finished, immutable package | The finished machine as a template | Read-only file system made of stacked layers + metadata (entrypoint, env vars, ports). Immutable, versionable, shareable |
| **Container** | Running instance of an image | A running copy of that machine — as many at once as you like, each isolated | Isolated process on the host kernel. Its own file system (image layers + writable top layer), its own network namespace, its own PID hierarchy. No kernel of its own — it shares the host's |

---

## Dockerfile

### What it does

A Dockerfile describes step by step how source code becomes a runnable, isolated image. It is **not called directly** — it is processed by `docker build` or `docker compose up --build`.

### Important instructions

| Instruction | Purpose | Example |
|---|---|---|
| `FROM` | Set the base image | `FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build` |
| `WORKDIR` | Set the working directory inside the container | `WORKDIR /src` |
| `COPY` | Copy files from the host into the container | `COPY src/ src/` |
| `RUN` | Execute a command in the container (at build time) | `RUN dotnet restore` |
| `EXPOSE` | Documents the port (does not open it!) | `EXPOSE 8080` |
| `ENTRYPOINT` | Start command when the container starts | `ENTRYPOINT ["dotnet", "App.dll"]` |

### COPY — from where to where?

```dockerfile
COPY <host-source> <container-target>
```

- **Left side**: relative to the **build context** (= the directory containing the Dockerfile)
- **Right side**: relative to the **WORKDIR** inside the container

Example with `WORKDIR /src`:
```
COPY src/ src/
  → From: C:\MyProject\src\ (host)
  → To: /src/src/ (container)
```

### Multi-stage build

Separates the build environment from the runtime environment. Result: a lean production image.

```dockerfile
# Stage 1: Build (large SDK image, ~900 MB)
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /app

# Stage 2: Runtime (lean image, ~220 MB)
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app .        # ← Take only the artifacts from stage 1
ENTRYPOINT ["dotnet", "App.dll"]
```

- The SDK, the compiler and the source code do **not** end up in the final image
- `COPY --from=build` copies from a named stage, not from the host

## Docker Compose

### What it does

Docker Compose orchestrates **multiple containers** through a single YAML file. Instead of typing individual `docker run` commands with long parameter lists, you define everything declaratively.

### Who invokes the docker-compose.yml?

```
You: docker compose up --build
       │
       ▼
Docker Compose CLI    → Reads docker-compose.yml + .env
       │                 Resolves ${VARIABLES}
       ▼
Docker Engine         → Builds images, creates networks/volumes,
(dockerd)               starts containers in the right order
```

### Documentation — two sources

| What | Where |
|---|---|
| Compose syntax (`ports`, `volumes`, `healthcheck`, ...) | https://docs.docker.com/reference/compose-file/ |
| Image-specific (`POSTGRES_USER`, ports, volumes) | https://hub.docker.com → page of the respective image |

The Compose file is the **frame**. What goes into `environment` and `volumes` depends on the image — and that is documented on Docker Hub.

### Service names are freely chosen

```yaml
services:
  postgres:          # ← Not a keyword! A freely chosen name
  my-database:       # ← Would work just as well
```

The name determines:
1. **Docker-internal DNS** — other containers reach it via this name (e.g. `Host=postgres` in the connection string)
2. **Container name** in the `docker ps` output (with project prefix)

### Important service properties

| Property | Purpose | Example |
|---|---|---|
| `image` | Use a ready-made image from Docker Hub | `image: postgres:17-alpine` |
| `build` | Build the image from a Dockerfile | `build: .` |
| `ports` | Port mapping host:container | `"5432:5432"` |
| `environment` | Set environment variables | `POSTGRES_USER: gwent` |
| `volumes` | Persist data | `postgres_data:/var/lib/postgresql/data` |
| `depends_on` | Start order / healthcheck | `condition: service_healthy` |
| `restart` | Restart behaviour | `unless-stopped` |
| `healthcheck` | Readiness check | `pg_isready` every 5s |
| `profiles` | Optional services (only with a flag) | `profiles: ["dev"]` |

Sub-properties of each property: `docs.docker.com/reference/compose-file/services/#<property-name>`

### depends_on — two variants

```yaml
# Simple: order only (container started ≠ ready)
depends_on:
  - postgres

# With healthcheck: waits until the service is actually ready
depends_on:
  postgres:
    condition: service_healthy
```

### Profiles

```yaml
adminer:
  image: adminer:latest
  profiles: ["dev"]       # ← Does NOT start on a normal "up"
```

- `docker compose up` → Adminer is ignored
- `docker compose --profile dev up` → Adminer is started as well

### Named volumes

```yaml
volumes:
  - postgres_data:/var/lib/postgresql/data   # Service level: mount the volume
# ...
volumes:
  postgres_data:                             # Top level: declare the volume
```

- Data survives `docker compose down`
- Only `docker compose down -v` deletes volumes
- Docker manages the storage location automatically (on Windows: inside the WSL2 VM)

### Networking

Docker Compose automatically creates a **bridge network** (e.g. `gwent_default`). All services can reach each other via their **service name** used as a hostname:

```
Host=postgres  → Docker DNS resolves it to the container IP
```

No `localhost`, no IP address management needed.

---

## Sequence: `docker compose up --build`

1. **Compose CLI** parses `docker-compose.yml` + `.env`, resolves variables
2. **Network** `project_default` is created (bridge)
3. **Volume** `postgres_data` is created (if it does not exist yet)
4. **Pull the postgres image** from Docker Hub (if not available locally)
5. **Build the api image** — the Dockerfile is executed (layer by layer, with caching)
6. **Start the postgres container** — with env vars, volume, port mapping
7. **Healthcheck runs** — `pg_isready` every 5s, until "healthy"
8. **Start the api container** — only after postgres is healthy (because of `condition: service_healthy`)
9. **Stream logs** — both container logs interleaved into the terminal

Adminer is **not** started (because of `profiles: ["dev"]`).

---

## Containers = (almost) always Linux

| | Linux containers | Windows containers |
|---|---|---|
| **Adoption** | ~99% | Niche |
| **Runs on** | Linux, macOS (VM), Windows (WSL2) | Windows only |
| **Use case** | Everything modern | Legacy .NET Framework, IIS |

On Windows, Linux containers run inside a **WSL2 VM**. Docker Desktop handles that transparently.

You only need Windows containers for old .NET Framework (4.x) or Windows-specific APIs (COM, registry).

---

## Important commands

```bash
# Start containers (with build)
docker compose up --build

# Stop + remove containers (volumes are kept)
docker compose down

# Stop containers + delete volumes (DB data is gone!)
docker compose down -v

# Show logs
docker compose logs -f

# Rebuild a single service only
docker compose build containerName

# Show running containers
docker ps
```
