# Runbook: QuickNotes High Error Rate (> 5% for 5m)

## 1. What This Alert Means
QuickNotes is returning HTTP 4xx or 5xx error responses on more than 5% of all incoming requests continuously over the last 5 minutes, indicating active client/payload failures or server-side degradation.

## 2. Triage Steps
1. **Verify service health and container status:**
   ```bash
   docker compose ps
   curl -i http://localhost:8080/health
