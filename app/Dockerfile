# --- Stage 1: Builder ---
FROM golang:1.24.5-alpine AS builder

WORKDIR /src

# Salin go.mod (dan go.sum jika ada) lebih dulu untuk memaksimalkan layer cache
COPY go.mod ./
RUN go mod download

# Salin seluruh source code dan build static binary QuickNotes
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build \
    -trimpath \
    -ldflags="-s -w" \
    -o /out/quicknotes .

# Build tiny static HTTP healthcheck binary (karena distroless tidak punya sh/curl)
RUN printf 'package main\nimport ("net/http";"os")\nfunc main(){r,e:=http.Get("http://127.0.0.1:8080/health");if e!=nil||r.StatusCode!=200{os.Exit(1)}}\n' > /tmp/hc.go && \
    CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/healthcheck /tmp/hc.go

# --- Stage 2: Runtime ---
FROM gcr.io/distroless/static:nonroot

COPY --from=builder --chown=nonroot:nonroot /out/quicknotes /quicknotes
COPY --from=builder --chown=nonroot:nonroot /out/healthcheck /healthcheck

USER nonroot:nonroot
EXPOSE 8080

ENTRYPOINT ["/quicknotes"]
