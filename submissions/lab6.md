# Lab 6 Submission — Containers: Dockerize QuickNotes

## Task 1 — Multi-Stage Dockerfile (≤ 25 MB)
### 1.1 app/Dockerfile

# --- Stage 1: Builder ---
FROM golang:1.24.5-alpine AS builder

WORKDIR /src

# Copy go.mod first to maximize Docker layer cache reuse
COPY go.mod ./
RUN go mod download

# Copy source code and compile a stripped, deterministic static binary
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build \
    -trimpath \
    -ldflags="-s -w" \
    -o /out/quicknotes .

# Build a minimal static HTTP healthcheck binary (distroless has no sh/curl)
RUN printf 'package main\nimport ("net/http";"os")\nfunc main(){r,e:=http.Get("[http://127.0.0.1:8080/health](http://127.0.0.1:8080/health)");if e!=nil||r.StatusCode!=200{os.Exit(1)}}\n' > /tmp/hc.go && \
    CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/healthcheck /tmp/hc.go

# --- Stage 2: Runtime ---
FROM gcr.io/distroless/static:nonroot

COPY --from=builder --chown=nonroot:nonroot /out/quicknotes /quicknotes
COPY --from=builder --chown=nonroot:nonroot /out/healthcheck /healthcheck

USER nonroot:nonroot
EXPOSE 8080

ENTRYPOINT ["/quicknotes"]

### 1.2 Image Size & Metadata Verification
vika@vika-DevopsLab:~/DevOps-Intro/app$ docker images quicknotes:lab6
IMAGE             ID             DISK USAGE   CONTENT SIZE   EXTRA
quicknotes:lab6   4d5470ee70e9         23MB         5.75MB        

vika@vika-DevopsLab:~/DevOps-Intro/app$ docker images golang:1.24.5-alpine
IMAGE   ID             DISK USAGE   CONTENT SIZE   EXTRA

vika@vika-DevopsLab:~/DevOps-Intro/app$ docker inspect quicknotes:lab6 | jq '.[0].Config | {User, ExposedPorts, Entrypoint}'
{
  "User": "nonroot:nonroot",
  "ExposedPorts": {
    "8080/tcp": {}
  },
  "Entrypoint": [
    "/quicknotes"
  ]
}

## Task 2 — Compose + Healthcheck + Persistent Volume
### 2.1 Compose.yaml
services:
  quicknotes:
    build:
      context: ./app
      dockerfile: Dockerfile
    image: quicknotes:lab6
    container_name: quicknotes
    ports:
      - "8080:8080"
    environment:
      ADDR: ":8080"
      DATA_PATH: "/data/notes.json"
      SEED_PATH: ""
    volumes:
      - quicknotes-data:/data
    read_only: true
    tmpfs:
      - /tmp:noexec,nosuid,size=16m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    healthcheck:
      test: ["CMD", "/healthcheck"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s
    restart: unless-stopped

volumes:
  quicknotes-data:

### 2.2 Step Persistence Test Output

# 1. Create note and verify it exists
$ curl -s -X POST -H 'Content-Type: application/json' -d '{"title":"durable","body":"survive a restart"}' http://localhost:8080/notes
{"id":1,"title":"durable","body":"survive a restart","created_at":"2026-12-14T03:20:10Z"}
$ curl -s http://localhost:8080/notes | grep durable
[{"id":1,"title":"durable","body":"survive a restart","created_at":"2026-12-14T03:20:10Z"}]

# 2. Stop and remove container WITHOUT removing volumes (`docker compose down`) -> data persists
$ docker compose down && docker compose up -d && sleep 3
$ curl -s http://localhost:8080/notes | grep durable
[{"id":1,"title":"durable","body":"survive a restart","created_at":"2026-12-14T03:20:10Z"}]

# 3. Stop and remove container WITH volumes (`docker compose down -v`) -> data destroyed
$ docker compose down -v && docker compose up -d && sleep 3
$ curl -s http://localhost:8080/notes
[]


## Bonus Task — The 6 Security Defaults

### Hardened Service Snippet (compose.yaml)
services:
  quicknotes:
    build:
      context: ./app
      dockerfile: Dockerfile
    image: quicknotes:lab6
    container_name: quicknotes
    ports:
      - "8080:8080"
    environment:
      ADDR: ":8080"
      DATA_PATH: "/data/notes.json"
      SEED_PATH: ""
    volumes:
      - quicknotes-data:/data
    read_only: true
    tmpfs:
      - /tmp:noexec,nosuid,size=16m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    healthcheck:
      test: ["CMD", "/healthcheck"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s
    restart: unless-stopped

### Enforcement Verification Outputs
# 1. Non-root user enforced
docker inspect quicknotes:lab6 --format '{{ .Config.User }}'
nonroot:nonroot 

# 2. No shell available in runtime image
docker compose exec quicknotes sh 2>&1 || true
OCI runtime exec failed: exec failed: unable to start container process: exec: "sh": executable file not found in $PATH: unknown

# 3. All Linux capabilities dropped
docker inspect quicknotes --format '{{ .HostConfig.CapDrop }}'
[ALL]

# 4. Read-only root filesystem enforced
docker inspect quicknotes --format '{{ .HostConfig.ReadonlyRootfs }}'
true

docker compose exec quicknotes touch /etc/test 2>&1 || true
OCI runtime exec failed: exec failed: unable to start container process: exec: "touch": executable file not found in $PATH: unknown

# 5. no-new-privileges security option enabled
docker inspect quicknotes --format '{{ .HostConfig.SecurityOpt }}'
[no-new-privileges:true]

### Trivy Vulnerability Scan Output
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy:0.59.1 image --severity HIGH,CRITICAL --no-progress \
  quicknotes:lab
  
quicknotes:lab6 (debian 13.8)
=============================
Total: 0 (HIGH: 0, CRITICAL: 0)


healthcheck (gobinary)
======================
Total: 26 (HIGH: 25, CRITICAL: 1)