# Endpoint Down Runbook

## Signal

The `EndpointDown` alert fires when the blackbox probe fails continuously for two minutes.

## Triage

1. Confirm the target and failure start time in Prometheus or Grafana.
2. Test DNS resolution, TCP connectivity, TLS validity, and the HTTP response from a second network.
3. Check recent deployments, load-balancer health, application logs, resource saturation, and upstream dependencies.
4. Determine whether the failure is regional, network-specific, or global.

## Mitigation

- Roll back the most recent risky deployment when evidence points to a release regression.
- Restore capacity or fail over traffic when the active service cannot recover safely.
- Update stakeholders with scope, impact, mitigation, and the next checkpoint.

## Resolution

Confirm stable probes for at least ten minutes, document the timeline, capture contributing factors, and create follow-up work for permanent prevention.
