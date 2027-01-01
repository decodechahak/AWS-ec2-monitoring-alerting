# AWS EC2 Monitoring & Alerting with Prometheus, Grafana, Node Exporter & Gmail

An end-to-end infrastructure monitoring and alerting pipeline deployed on an **AWS EC2 (Ubuntu)** instance. System metrics are collected with **Node Exporter**, scraped and stored by **Prometheus**, visualized in **Grafana** (Dashboard ID `1860`), and routed to **Gmail** via SMTP for real-time alert notifications.

> **Note:** Reference configuration templates are provided in `configs/` (sanitized with placeholders). The AWS EC2 instance used for live testing has been terminated to avoid ongoing cloud charges.

---

## Architecture Overview

```text
EC2 Instance (Ubuntu)
 ├── Node Exporter (:9100)  ──▶ Exposes OS metrics (CPU, Memory, Disk, Network)
 ├── Prometheus    (:9090)  ──▶ Scrapes & stores time-series metrics
 └── Grafana       (:3000)  ──▶ Visualizes dashboards & evaluates alert rules
                                     │
                                     ▼ (SMTP / Port 587)
                               Gmail Alerts
