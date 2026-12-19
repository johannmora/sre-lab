# sre-lab

Hands-on lab to build, deploy, observe and operate a small service end to end, following Site Reliability Engineering practices.

## Roadmap

| Area | Scope |
|---|---|
| Linux and networking | Server hardening, package management, SSH with 2FA, what happens on `curl https://...` |
| Configuration | Ansible playbook that provisions the lab VM |
| Containers | Multi-stage Docker image, docker compose with an app and a database |
| Infrastructure as Code | AWS VPC and EC2 with Terraform, remote state in S3, modules |
| CI/CD | GitHub Actions that builds and publishes the image |
| Observability | Prometheus, Grafana, OpenTelemetry, Loki and Tempo; RED metrics; dashboards as code |
| Reliability | Availability and latency SLOs, error budgets, multiwindow burn-rate alerts, alert-to-ticket automation |
| Kubernetes | Local cluster with kind or k3d, Helm, probes, resource limits, failed rollouts |
| Chaos and postmortems | Injected failures and blameless postmortems |

## Structure

```
docs/        notes and postmortems
ansible/     VM configuration
app/         sample service
infra/       Terraform
k8s/         manifests and Helm charts
observability/ dashboards, alerts and collector config
```

## Status

Work in progress.
