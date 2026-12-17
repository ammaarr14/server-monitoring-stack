# Server Monitoring Stack

Monitoring and alerting for a Linux machine and an Nginx container, run with Docker Compose.

```mermaid
flowchart LR
  H[Linux host] --> NE[Node Exporter]
  N[Nginx] --> EX[Nginx Exporter]
  NE --> P[Prometheus]
  EX --> P
  P --> G[Grafana dashboard and alert]
```

## What it does

- Collects CPU, memory and disk stats from the host
- Watches an Nginx container
- Shows CPU, memory and disk usage on a Grafana dashboard
- Raises an alert in Grafana when Nginx goes down

## Run it

```bash
docker compose up -d
```

- Grafana: http://localhost:3000
- Prometheus: http://localhost:9090
- Nginx: http://localhost:8080

The Grafana data source (`http://prometheus:9090`), dashboard and alert rule are set up by hand in the UI.

## Screenshots

![Dashboard](screenshots/dashboard.png)
![Alert firing](screenshots/alert-firing.png)
