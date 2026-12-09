# Lab 3 Submission — CI/CD with GitHub Actions

## 1. Pipeline Architecture (`.github/workflows/ci.yml`)
- **Triggers:** Runs automatically on every `push` and `pull_request` targeting `main`.
- **Jobs:**
  - `lint`: Validates Go code quality and formatting using `golangci-lint`.
  - `test-and-build`: Executes `go test -v -race` and verifies clean binary compilation across a matrix strategy.
- **Optimizations:** Enabled Go module caching (`cache: true`) via `actions/setup-go` to speed up subsequent workflow runs.

## 2. Security & OIDC Notes
- Configured least-privilege workflow permissions (`contents: read`).
- Explored OpenID Connect (OIDC) federation concepts to replace long-lived static cloud credentials with short-lived, workflow-scoped tokens.

## 3. Verification
- Verified all CI checks pass with a green status on Pull Request before merging to `main`.
