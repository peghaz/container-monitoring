# Grafana Container Logger

A local, zero-friction logging stack for Docker containers using Grafana, Loki, and Alloy.

This project is designed for quick local observability:
- Discover running Docker containers automatically
- Collect and enrich logs with useful labels
- Query and visualize logs in Grafana

## Why This Exists

Debugging multi-container applications is much easier when all logs are centralized and searchable.
This setup gives you a clean local pipeline:

Docker containers -> Alloy -> Loki -> Grafana

No app-side log agent setup is required.

## Quick Start

### 1. Prepare environment

```bash
cp .env.example .env
```

Defaults are ready to use.

### 2. Start the stack

```bash
docker compose up -d
```

### 3. Open Grafana

- URL: http://localhost:63000
- Username: mehdi
- Password: mehdi123

### 4. Verify ingestion (optional)

```bash
docker compose logs -f alloy
docker compose logs -f loki
```

## Services

| Service | Role | Default Host URL |
| --- | --- | --- |
| Grafana | UI for log exploration and dashboards | http://localhost:63000 |
| Loki | Log storage and query backend | http://localhost:63100 |
| Alloy | Docker log collection and forwarding | http://localhost:63200 |

All host bindings are restricted to `127.0.0.1` in compose for local-only access.

## Architecture

```mermaid
flowchart LR
    A[Docker containers] --> B[Alloy]
    B --> C[Loki]
    C --> D[Grafana]
```

### Log pipeline details

- Alloy discovers containers from the Docker socket every 5s
- Alloy relabels metadata into query-friendly labels
- Alloy pushes logs to Loki (`job="docker"` static label)
- Grafana has Loki auto-provisioned as the default datasource

## Configuration

### Environment variables

Copy `.env.example` to `.env` and modify values as needed:

| Variable | Default | Purpose |
| --- | --- | --- |
| `GRAFANA_EXPOSED_PORT` | `63000` | Host port for Grafana UI |
| `GRAFANA_ADMIN_USER` | `mehdi` | Grafana admin username |
| `GRAFANA_ADMIN_PASSWORD` | `mehdi123` | Grafana admin password |
| `LOKI_EXPOSED_PORT` | `63100` | Host port for Loki API |
| `ALLOY_EXPOSED_PORT` | `63200` | Host port for Alloy HTTP endpoint |

After changing `.env`, recreate services to apply updates:

```bash
docker compose down
docker compose up -d
```

### Key config files

- `docker-compose.yaml`: service orchestration, ports, volumes, dependencies
- `config/config.alloy`: discovery + relabel + forward pipeline
- `config/grafana/provisioning/datasources/loki.yml`: Grafana datasource provisioning

## Daily Operations

### Start

```bash
docker compose up -d
```

### Stop

```bash
docker compose down
```

### Follow logs

```bash
docker compose logs -f alloy
docker compose logs -f loki
docker compose logs -f grafana
```

### Restart collector after config changes

```bash
docker compose restart alloy
```

## Querying Logs In Grafana

In Explore, try:

```logql
{job="docker"}
```

Common labels available for filtering:
- `container`
- `image`
- `compose_project`
- `compose_service`

Example:

```logql
{job="docker", compose_service="api"}
```

## Persistence

Named volumes keep data between restarts:
- `grafana-data`
- `loki-data`
- `alloy-data`

Full reset (removes all persisted data):

```bash
docker compose down -v
```

## Troubleshooting

### Grafana does not open

- Check service status: `docker compose ps`
- Confirm host port availability (default 63000)
- Inspect logs: `docker compose logs grafana`

### No logs appear in Grafana

- Verify Alloy is running: `docker compose logs alloy`
- Ensure target containers are running and producing logs
- Verify Loki is healthy: `docker compose logs loki`

### Loki datasource issues

Datasource uses container-network URL `http://loki:3100` (not localhost) from inside Grafana.
If modified accidentally, reset `config/grafana/provisioning/datasources/loki.yml` and restart Grafana.

### Docker socket permission errors

Alloy is configured to run as root and mounts `/var/run/docker.sock` read-only.
If access fails, restart Alloy and check Docker daemon health.

## Project Structure

```text
.
├── docker-compose.yaml
├── .env.example
└── config
    ├── config.alloy
    └── grafana
        └── provisioning
            └── datasources
                └── loki.yml
```

## Notes

- `.env` is ignored by git on purpose to avoid committing local credentials.
- This stack targets local development and troubleshooting workflows.
