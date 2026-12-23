# Lab 9 Submission — DevSecOps: Scan QuickNotes with Trivy + ZAP

## Task 1 — Trivy: Image + Filesystem + Config + SBOM

### 1.1 Scan Outputs (Top Lines)

#### Image Scan (`quicknotes:lab6`)
head -n 30 reports/lab9/trivy-image.txt

quicknotes:lab6 (debian 13.8)
Total: 0 (HIGH: 0, CRITICAL: 0)


healthcheck (gobinary)
Total: 30 (HIGH: 29, CRITICAL: 1)

┌─────────┬─────────────────┬──────────┬────────┬───────────────────┬──────────────────────────────┬──────────────────────────────────────────────────────────────┐
│ Library │  Vulnerability  │ Severity │ Status │ Installed Version │        Fixed Version         │                            Title                             │
├─────────┼─────────────────┼──────────┼────────┼───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2025-68121  │ CRITICAL │ fixed  │ v1.24.5           │ 1.24.13, 1.25.7, 1.26.0-rc.3 │ crypto/tls: crypto/tls: Incorrect certificate validation     │
│         │                 │          │        │                   │                              │ during TLS session resumption                                │
│         │                 │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2025-68121                   │
│         ├─────────────────┼──────────┤        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│         │ CVE-2025-61726  │ HIGH     │        │                   │ 1.24.12, 1.25.6              │ golang: net/url: Memory exhaustion in query parameter        │
│         │                 │          │        │                   │                              │ parsing in net/url                                           │
│         │                 │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2025-61726                   │
│         ├─────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│         │ CVE-2025-61729  │          │        │                   │ 1.24.11, 1.25.5              │ crypto/x509: golang: Denial of Service due to excessive      │
│         │                 │          │        │                   │                              │ resource consumption via crafted...                          │
│         │                 │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2025-61729                   │
│         ├─────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-111943 │          │        │                   │ 1.26.10, 1.27.3              │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│         │                 │          │        │                   │                              │ via untrusted intermediate certificates                      │
│         │                 │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│         ├─────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-25679  │          │        │                   │ 1.25.8, 1.26.1               │ net/url: Incorrect parsing of IPv6 host literals in net/ur




### Filesystem Scan (trivy fs)
head -n 30 reports/lab9/trivy-fs.txt
2026-12-23T03:39:05Z    INFO    [vulndb] Need to update DB
2026-12-23T03:39:05Z    INFO    [vulndb] Downloading vulnerability DB...
2026-12-23T03:39:05Z    INFO    [vulndb] Downloading artifact...        repo="mirror.gcr.io/aquasec/trivy-db:2"
2026-12-23T03:39:17Z    INFO    [vulndb] Artifact successfully downloaded       repo="mirror.gcr.io/aquasec/trivy-db:2"
2026-12-23T03:39:17Z    INFO    [vuln] Vulnerability scanning is enabled
2026-12-23T03:39:17Z    INFO    [secret] Secret scanning is enabled
2026-12-23T03:39:17Z    INFO    [secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning
2026-12-23T03:39:17Z    INFO    [secret] Please see also https://aquasecurity.github.io/trivy/v0.59/docs/scanner/secret#recommendation for faster secret detection
2026-12-23T03:39:17Z    INFO    Number of language-specific files       num=1
2026-12-23T03:39:17Z    INFO    [gomod] Detecting vulnerabilities...



### Config Scan (trivy config)
head -n 30 reports/lab9/trivy-config.txt

app/Dockerfile (dockerfile)
Tests: 28 (SUCCESSES: 27, FAILURES: 1)
Failures: 1 (UNKNOWN: 0, LOW: 1, MEDIUM: 0, HIGH: 0, CRITICAL: 0)

AVD-DS-0026 (LOW): Add HEALTHCHECK instruction in your Dockerfile
════════════════════════════════════════
You should add HEALTHCHECK instruction in your docker container images to perform the health check on running containers.

See https://avd.aquasec.com/misconfig/ds026


### CycloneDX SBOM (First 30 Lines)
head -n 30 reports/lab9/quicknotes-sbom.cdx.json
{
  "$schema": "http://cyclonedx.org/schema/bom-1.6.schema.json",
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "serialNumber": "urn:uuid:b02cc7d4-fac6-4816-94ff-318037b6188b",
  "version": 1,
  "metadata": {
    "timestamp": "2026-12-23T03:25:28+00:00",
    "tools": {
      "components": [
        {
          "type": "application",
          "group": "aquasecurity",
          "name": "trivy",
          "version": "0.59.1"
        }
      ]
    },
    "component": {
      "bom-ref": "pkg:oci/quicknotes@sha256%3A184941835d664ad391f349dfe8569171a5ac18e5db413dce27c643535f7619f3?arch=amd64&repository_url=index.docker.io%2Flibrary%2Fquicknotes",
      "type": "container",
      "name": "quicknotes:lab6",
      "purl": "pkg:oci/quicknotes@sha256%3A184941835d664ad391f349dfe8569171a5ac18e5db413dce27c643535f7619f3?arch=amd64&repository_url=index.docker.io%2Flibrary%2Fquicknotes",
      "properties": [
        {
          "name": "aquasecurity:trivy:DiffID",
          "value": "sha256:0762a1f6557d1e88a761ab05aa7f65a10dc0e559913ea13befb873d907e1a396"
        },
        {
          "name": "aquasecurity:trivy:DiffID"
        }]
    }
    }
}

###  Triage every HIGH/CRITICAL
Across all three Trivy scans (image, fs, and config), 
HIGH/CRITICAL findings were only found in the Image scan—specifically 30 findings (29 HIGH, 1 CRITICAL) on the healthcheck Go binary (stdlib from golang:1.24.5-alpine), while both the FS scan and Config scan reported 0 HIGH/CRITICAL findings. 
  --> Disposition: ACCEPT — 
  the /healthcheck binary is an internal, single-purpose probe that only performs a local HTTP GET to [http://127.0.0.1:8080/health](http://127.0.0.1:8080/health) with no external network exposure or user input, making these findings low risk for now; this will be re-evaluated by 2027-06-23.


### Design Questions (a–d)
a. CVE severity is one input, not the answer. What else matters when triaging?
Selain skor severity (CVSS), tiga hal utama yang menentukan prioritas adalah: reachability (apakah kode kita benar-benar memanggil fungsi yang rentan), exploit availability (apakah sudah ada eksploitasi publik/aktif di dunia nyata), dan deployment context (apakah layanan terbuka langsung ke internet publik atau hanya internal, serta apakah sudah dibatasi sandbox/non-root/read-only).

b. Why is a minimal/distroless base image the strongest single security control?
Image distroless hanya membawa binary aplikasi dan dependensi runtime minimal—tanpa package manager (apt/apk), tanpa shell (bash/sh), dan tanpa utilitas OS tambahan. Ini memangkas drastis attack surface: komponen yang tidak ada di dalam image tidak akan pernah punya CVE untuk dieksploitasi dan tidak menyediakan perkakas bagi penyerang jika aplikasi berhasil dibobol.

c. When is .trivyignore the right move, and when is it security theater?
.trivyignore tepat dipakai untuk pengecualian yang terdokumentasi jelas, memang tidak dapat diperbaiki/tidak terjangkau (not reachable), dan diberi tanggal evaluasi ulang (misalnya ≤ 6 bulan). Sebaliknya, ia menjadi security theater jika dipakai hanya untuk membuat CI berubah hijau dengan membungkam CVE tanpa analisis risiko, tanpa rencana perbaikan, dan tanpa batas waktu tinjauan ulang.

d. What concrete future problem does having an SBOM today solve?
Saat muncul kerentanan zero-day berskala besar di masa depan (seperti kasus Log4Shell), tim tidak perlu panik memindai ulang ratusan server atau menebak-nebak dependensi setiap proyek. Cukup lakukan pencarian di arsip SBOM (.cdx.json) untuk langsung menjawab "layanan mana saja yang menggunakan library X versi rentan?" dalam hitungan detik.


## Task 2 — OWASP ZAP Baseline + Code Fix
### 2.1 ZAP Baseline Findings Triage
WARN-NEW: Storable and Cacheable Content [10049] x 3 
        http://localhost:8080 (404 Not Found)
        http://localhost:8080/robots.txt (404 Not Found)
        http://localhost:8080/sitemap.xml (404 Not Found)
FAIL-NEW: 0     FAIL-INPROG: 0  WARN-NEW: 1     WARN-INPROG: 0  INFO: 0 IGNORE: 0       PASS: 66
Automation plan warnings:
        Job spider error accessing URL http://localhost:8080 status code returned : 404 expected 200


### 2.2 Code Fix Summary
Implemented a `securityHeaders` middleware in `app/middleware.go` and wrapped `server.Routes()` in `app/main.go` (`Handler: securityHeaders(server.Routes())`) so every route—including `/health`, `/notes`, and `404` responses—returns:
- `Cache-Control: no-store`
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Content-Security-Policy: default-src 'none'`
- `Referrer-Policy: no-referrer`


### 2.3 Before / After ZAP Evidence
------- BEFORE -------
{
  "pluginid": "10049",
  "name": "Storable and Cacheable Content",
  "riskdesc": "Informational (Medium)",
  "count": "3"
}

-------- AFTER --------
{
  "pluginid": "10049",
  "name": "Non-Storable Content",
  "riskdesc": "Informational (Medium)",
  "count": "3"
}
{
  "pluginid": "10116",
  "name": "ZAP is Out of Date",
  "riskdesc": "Low (High)",
  "count": "1"
}


## 2.4 Design Questions (e–g)
e. Why a middleware and not per-handler header sets?
Middleware provides a single point of enforcement: every route (including newly added endpoints and 404/error responses) automatically receives the security headers without relying on developers remembering to call Header().Set in each handler.

f. Content-Security-Policy: default-src 'none' — what does it break, and why is it OK for QuickNotes?
It blocks browsers from loading or executing any resource (scripts, styles, images, fonts, frames, or XHR/fetch). That would break a normal HTML website, but QuickNotes is a pure JSON REST API that does not serve HTML/JS assets, so default-src 'none' is safe and prevents browsers from executing unexpected content if a response is misinterpreted.

g. What is the cost of marking all informational findings as "accepted" without reading them?
Blindly accepting informational findings creates alert blindness and can hide useful signals—such as leaked server versions, cacheable sensitive responses, or missing baseline headers—that attackers can chain together during reconnaissance.



## Bonus Task
### 1. CI Workflow Job (`.github/workflows/ci.yml`)
Added a dedicated `govulncheck` job to the Lab 3 CI workflow using a pinned `govulncheck` version (`v1.1.4`) so PRs are blocked if reachable Go vulnerabilities are detected:
  govulncheck:
    name: Vulnerability Check (govulncheck)
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Go 1.26
        uses: actions/setup-go@v5
        with:
          go-version: '1.26.x'
          cache: true
          cache-dependency-path: app/go.mod

      - name: Install pinned govulncheck
        run: go install golang.org/x/vuln/cmd/govulncheck@v1.1.4

      - name: Run govulncheck
        working-directory: app
        run: govulncheck ./...

### 2. Red → Green Verification
- Red run (Go 1.24.13 — EOL): govulncheck exited with code 3, catching 21 reachable vulnerabilities in the Go 1.24.13 standard library (e.g., GO-2026-7052, GO-2026-6859, GO-2026-6809, GO-2026-6617, GO-2026-6613, GO-2026-6612, GO-2026-6611, GO-2026-6608, GO-2026-6607, GO-2026-6603, etc.) called from quicknotes.main and Server.Routes. It also noted 16 vulnerabilities in imported packages and 12 in required modules that are not called by the application.

- Green run (after upgrading to Go 1.26.x): (tempel link/screenshot/log setelah job govulncheck lulus hijau di GitHub Actions)


### 3. Design Questions (h–j)
h. How is "this module has a CVE but we don't call the affected function" different from "this module has a CVE" — and what does that mean for triage workload?
A module listed in go.mod can contain many functions, and a CVE often affects only one function that an application never executes (unreachable). Through reachability analysis along the call graph, govulncheck filters out noise and reports only vulnerabilities that are actually reachable from our code—drastically reducing triage workload so teams can prioritize real risk.

i. Why pin the version of the scanner (govulncheck@<version>) instead of @latest?
Using @latest makes CI non-deterministic: upstream scanner releases can change behavior, add new checks, or break compatibility and turn pipelines red without any code changes. Pinning a specific version (@v1.1.4) keeps builds reproducible, predictable, and lowers supply-chain risk.

j. govulncheck only knows about Go. What will it NOT catch that Trivy (image scan) would?
govulncheck will not detect vulnerabilities in OS-level packages inside the container base image (such as openssl, glibc, or Linux utilities), dependencies from other languages, Dockerfile/compose.yaml misconfigurations, or accidentally committed secrets.