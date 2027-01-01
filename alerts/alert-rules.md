# Configured Grafana Alert Rules

All rules are evaluated against the Prometheus data source (`http://localhost:9090`) and routed to the `smtp` contact point via the default notification policy.

## 1. Server Down
- **PromQL Query:** `up{job="node_exporter"}`
- **Condition:** `WHEN last() IS BELOW 1`
- **Validation:** Temporarily stopped `node_exporter` (`sudo systemctl stop node_exporter`), confirmed firing email arrived, and restarted the service.

## 2. CPU Usage
- **PromQL Query:**
  ```promql
  100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
