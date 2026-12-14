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