# Cloud Observability Stack

A containerized monitoring and alerting lab by **Levi N** using Prometheus, Grafana, and the Blackbox Exporter.

## What this demonstrates

- Metrics collection and target health monitoring
- External HTTP probing and availability alerts
- Infrastructure-style configuration validation in GitHub Actions
- Grafana datasource provisioning
- Alert annotations linked to an operational runbook
- Secure configuration practices without committed passwords

## Architecture

```text
Target endpoint <- Blackbox Exporter <- Prometheus -> Grafana
                                           |
                                           +-> Alert rules -> Runbooks
```

## Start the stack

```bash
cp .env.example .env
# Replace the example password in .env
docker compose up -d
```

Open Prometheus at `http://localhost:9090` and Grafana at `http://localhost:3000`.

## Validate configuration

```bash
GRAFANA_ADMIN_PASSWORD=validation-only docker compose config --quiet
docker run --rm --entrypoint /bin/promtool \
  -v "$PWD/prometheus:/etc/prometheus:ro" \
  prom/prometheus:v3.5.0 check config /etc/prometheus/prometheus.yml
```

## Customize monitoring

Replace `https://example.com` in `prometheus/prometheus.yml` with an endpoint you are authorized to monitor. Never commit production credentials or confidential internal hostnames.

## Production roadmap

- Add Alertmanager with email, Slack, or PagerDuty routing
- Add node and container exporters
- Define service-level indicators and error-budget alerts
- Store Grafana dashboards as version-controlled JSON
- Add authentication, TLS, backups, and persistent-volume monitoring

## Author

**Levi N** — DevOps & Cloud Engineer
