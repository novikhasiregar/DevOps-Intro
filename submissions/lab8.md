# Lab 8 Submission — SRE & Monitoring

## Task 1 — Prometheus + Grafana with a Provisioned Dashboard

### 1.1 Configuration Files

#### `monitoring/prometheus/prometheus.yml`
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "quicknotes"
    metrics_path: "/metrics"
    static_configs:
      - targets: ["quicknotes:8080"]


#### `monitoring/grafana/provisioning/datasources/datasource.yml`
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    uid: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: true


#### `monitoring/grafana/provisioning/dashboards/dashboard.yml`
apiVersion: 1

providers:
  - name: "QuickNotes Golden Signals"
    orgId: 1
    folder: "SRE"
    type: file
    disableDeletion: false
    updateIntervalSeconds: 15
    allowUiUpdates: true
    options:
      path: /var/lib/grafana/dashboards


#### `monitoring/grafana/dashboards/golden-signals.json`
{
  "uid": "quicknotes-golden-signals",
  "title": "QuickNotes - Four Golden Signals",
  "timezone": "browser",
  "schemaVersion": 39,
  "version": 1,
  "refresh": "10s",
  "panels": [
    {
      "id": 1,
      "title": "1. Latency (Proxy: Request Rate / sec)",
      "type": "timeseries",
      "gridPos": { "h": 8, "w": 12, "x": 0, "y": 0 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [
        {
          "expr": "rate(quicknotes_http_requests_total[1m])",
          "legendFormat": "req/s (proxy)",
          "refId": "A"
        }
      ]
    },
    {
      "id": 2,
      "title": "2. Traffic (Responses / sec by Status Code)",
      "type": "timeseries",
      "gridPos": { "h": 8, "w": 12, "x": 12, "y": 0 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [
        {
          "expr": "sum by (code) (rate(quicknotes_http_responses_by_code_total[1m]))",
          "legendFormat": "HTTP {{code}}",
          "refId": "A"
        }
      ]
    },
    {
      "id": 3,
      "title": "3. Errors (4xx + 5xx Ratio %)",
      "type": "timeseries",
      "gridPos": { "h": 8, "w": 12, "x": 0, "y": 8 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [
        {
          "expr": "(sum(rate(quicknotes_http_responses_by_code_total{code=~\"4..|5..\"}[1m])) or vector(0)) / clamp_min(sum(rate(quicknotes_http_requests_total[1m])), 0.001) * 100",
          "legendFormat": "Error Rate (%)",
          "refId": "A"
        }
      ]
    },
    {
      "id": 4,
      "title": "4. Saturation (Stored Notes Gauge)",
      "type": "timeseries",
      "gridPos": { "h": 8, "w": 12, "x": 12, "y": 8 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "targets": [
        {
          "expr": "quicknotes_notes_total",
          "legendFormat": "Total Notes",
          "refId": "A"
        }
      ]
    }
  ]
}


### 1.2 Verification 
--> Prometheus Target Health
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[].health'
"up"


### 1.3 Design Questions (a–d)
a) Pull vs Push: Because Prometheus uses a pull model, QuickNotes must be reachable by Prometheus over the Docker Compose network (http://quicknotes:8080/metrics). If Prometheus cannot reach QuickNotes, it records up == 0 for the target and leaves gaps in the time-series graphs for the duration of the outage.

b) scrape_interval: 15s vs 5s vs 5m: Setting it to 5s increases CPU/network overhead on the application and roughly triples Prometheus TSDB storage growth. Setting it to 5m delays incident detection significantly and breaks queries with shorter range vectors such as rate(...[1m]) because there are not enough samples inside the 1-minute window.

c) rate() vs irate() vs delta() for Traffic: rate() is the right choice because it computes the per-second average rate across the full range window (smoothing out noise) and handles counter resets gracefully on container restarts. irate() only looks at the last two samples (too spiky for general dashboards), and delta() is meant for gauges rather than monotonically increasing counters.

d) Why provision Grafana from files: File-based provisioning ensures the monitoring stack is reproducible and version-controlled in Git. Whenever Grafana is recreated or deployed to a fresh host, the Prometheus data source and Golden Signals dashboard load automatically without manual UI clicks.



## Task 2 — One Good Alert + Runbook
### 2.1 Alert Rule Defenition
- Name: QuickNotesHighErrorRate
- Folder/Group: SRE / quicknotes-alerts (evaluation interval: 10s)
- PromQL Query: (sum(rate(quicknotes_http_responses_by_code_total{code=~"4..|5.."}[1m])) or vector(0)) / clamp_min(sum(rate(quicknotes_http_requests_total[1m])), 0.001) * 100

- Condition: IS ABOVE 5 (%)
- Pending Period (For): 5m
- No Data Handling: OK (Normal)
- Labels: severity=page
- Annotations:
  - summary: QuickNotes error rate exceeded 5% for 5 minutes
  - runbook_url: docs/runbook/high-error-rate.md


### 2.2 Observed Alert Transition ( Pending -> Alerting -> Normal )
- 2026-12-18 10:02:20 — Pending (A=20.454545, C=1.000000)
- 2026-12-18 10:07:20 — Alerting (Firing) (A=24.022346, C=1.000000)
- 2026-12-18 10:09:10 — Normal (A=0.000000, C=0.000000)