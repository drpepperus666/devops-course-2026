# PR14 — Prometheus and Grafana monitoring

This directory contains the Docker Compose stack, Prometheus scrape configuration, Grafana provisioning files, and the dashboard JSON for the PR14 monitoring exercise.

## Requirements

- Docker Engine with Docker Compose V2
- Grafana 13.4.0 (the pinned image version; the provisioned dashboard has been verified in the browser)
- Linux host / dedicated Ubuntu 24.04 VM with rootful Docker
- Ports 3000, 9090, 9100, and 18080 available on the host

The stack uses host networking and binds monitoring endpoints to `127.0.0.1`. Do not expose these interfaces to the public Internet. cAdvisor is privileged and has access to host/container metadata; use this configuration only on a dedicated lab VM.

## Start

From this directory:

```sh
docker compose config -q
docker compose up -d
docker compose ps
```

Open Grafana at `http://127.0.0.1:3000` and Prometheus at `http://127.0.0.1:9090` on the host (or use an SSH local port forward when running on a remote VM). Grafana provisions the `Prometheus` datasource and `DevOps VM - Шаломеенко` dashboard automatically. The `up` query should show Prometheus, Node Exporter, and cAdvisor as healthy targets after scrape intervals complete.

Grafana authentication remains enabled; configure a unique admin password on first login. Do not commit credentials or secrets.

## Stop and retain data

```sh
docker compose down
```

The `prometheus-data` and `grafana-data` named volumes retain time-series history and Grafana state. Do not use `docker compose down -v` unless you intend to delete that data.
