# STOA Platform - Quick Start

<p align="center">
  <img src="docs/assets/quickstart-demo.gif" alt="Terminal recording: docker compose up -d starts the STOA quickstart stack, docker compose ps lists the services healthy, then the control plane /health returns healthy, the gateway /health returns OK, and the portal returns HTTP 200" width="900"><br>
  <sub>A real run of <code>docker compose up -d</code>, <code>docker compose ps</code> and the health checks of the control plane, the gateway and the portal, recorded in December 2026 with startup waits shortened. Recorded in an isolated Compose project, with the control plane published on host port 28080 because 8080 was already in use.</sub>
</p>

> **Get STOA running in under 5 minutes** 🚀

STOA — **Sovereign iPaaS — API & integration platform** — lets you define APIs once and expose them everywhere (REST, MCP, GraphQL, gRPC).

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) (v24+)
- [Docker Compose](https://docs.docker.com/compose/install/) (v2+)
- **4GB RAM minimum** (8GB recommended for full observability stack)
- Works on: macOS (Intel/Apple Silicon), Linux, Windows (WSL2)

## 🏃 Quick Start (3 steps)

```bash
# 1. Clone the quickstart repo
git clone https://github.com/stoa-platform/stoa-quickstart
cd stoa-quickstart

# 2. Start STOA
docker compose up -d

# 3. Open the Portal
open http://localhost:3000
```

**That's it!** STOA is now running locally.

## 📍 Access Points

| Service | URL | Credentials |
|---------|-----|-------------|
| **Portal** | http://localhost:3000 | `admin` / `admin` |
| **MCP Gateway** | http://localhost:8082 | — |
| **Grafana** | http://localhost:3001 | `admin` / `stoa-demo` |
| **API** | http://localhost:8080 | — |
| **Prometheus** | http://localhost:9090 | — |
| **Keycloak** | http://localhost:8081 | `admin` / `admin` |
| **Redpanda** | localhost:19092 | — |

## 👤 Demo Users

### Platform Users
| Username | Password | Role | Tenant |
|----------|----------|------|--------|
| `admin` | `admin` | Platform Admin | ACME |
| `developer` | `developer` | API Publisher | ACME |
| `consumer` | `consumer` | API Consumer | ACME |

### OASIS Demo Users (Ready Player One themed)
| Username | Password | Role | Tenant |
|----------|----------|------|--------|
| `parzival` | `parzival` | API Publisher | Gunters Guild |
| `art3mis` | `art3mis` | API Publisher | Gunters Guild |
| `sorrento` | `sorrento` | Tenant Admin | IOI Corp |

---

## 👀 What to Look at First

After `docker compose up -d`, here's a 2-minute tour:

### 1. Grafana Dashboards (http://localhost:3001)
- **STOA Platform Overview** — Live traffic by tenant, error rates, latency percentiles
- **API Traffic** — Requests per API, HTTP methods breakdown
- **System Health** — Service status, log streams

> Metrics start generating immediately thanks to the built-in simulator.

### 2. API Catalog (http://localhost:3000)
Login as `parzival` / `parzival` to see:
- 8 pre-loaded OASIS-themed APIs
- 3 tenants: IOI Corp, Gregarious Games, Gunters Guild

### 3. Alerting Demo
Check **Grafana → Alerting** — IOI Corp's services have intentionally high error rates to demonstrate alerting capabilities.

---

## 📖 Tutorial: Register Your First API

### Step 1: Verify the platform is running

```bash
curl -s http://localhost:8080/health | jq
# → {"status": "healthy", "version": "..."}
```

### Step 2: Get an auth token

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/v1/auth/token \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "admin"}' | jq -r '.access_token')
```

### Step 3: Register an API in the catalog

```bash
# Get the default tenant ID
TENANT_ID=$(curl -s http://localhost:8080/v1/tenants \
  -H "Authorization: Bearer $TOKEN" | jq -r '.[0].id')

# Register an API
curl -s -X POST "http://localhost:8080/v1/tenants/$TENANT_ID/apis" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "jsonplaceholder",
    "display_name": "JSONPlaceholder API",
    "version": "v1",
    "upstream_url": "https://jsonplaceholder.typicode.com",
    "base_path": "/jsonplaceholder",
    "description": "Free REST API for testing"
  }' | jq
```

### Step 4: Discover MCP capabilities

```bash
# MCP discovery (no auth required)
curl -s http://localhost:8082/mcp | jq

# MCP capabilities
curl -s http://localhost:8082/mcp/capabilities | jq
```

### Step 5: Browse in the Portal

Open http://localhost:3000 and login as `developer` / `developer` — your API appears in the catalog.

### Step 6: Run a full example

For a complete flow (tenant, API, consumers, subscriptions, API keys):

```bash
cd examples/stripe-api-proxy
./setup.sh
```

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                              STOA Platform                                       │
├──────────┬─────────────┬────────────┬──────────┬──────────┬──────────────────────┤
│  Portal  │Control Plane│MCP Gateway │ Keycloak │  Redis   │       Grafana        │
│ (React)  │  (FastAPI)  │   (Rust)   │  (OIDC)  │ (Cache)  │    (Dashboards)      │
│  :3000   │   :8080     │   :8082    │  :8081   │  :6379   │       :3001          │
└──────────┴─────────────┴────────────┴──────────┴──────────┴──────────────────────┘
                  │                                    │
       ┌──────────┴──────────┐            ┌────────────┴────────────┐
       │    PostgreSQL       │            │      Prometheus         │
       │      :5432          │            │        :9090            │
       └─────────────────────┘            └─────────────────────────┘
                                                      │
                                             ┌────────┴────────┐
                                             │      Loki       │
                                             │     :3100       │
                                             └─────────────────┘
                                             ┌─────────────────┐
                                             │    Redpanda     │
                                             │     :19092      │
                                             └─────────────────┘
```

### Services

| Service | Purpose | Port |
|---------|---------|------|
| **Portal** | React Web UI | 3000 |
| **Control Plane** | FastAPI backend | 8080 |
| **MCP Gateway** | Rust MCP gateway (edge-mcp) | 8082 |
| **Keycloak** | Identity & Access | 8081 |
| **PostgreSQL** | Primary database | 5432 |
| **Redis** | Cache & sessions | 6379 |
| **Redpanda** | Kafka-compatible event bus | 19092 |
| **Grafana** | Dashboards | 3001 |
| **Prometheus** | Metrics | 9090 |
| **Loki** | Logs | 3100 |
| **Metrics Simulator** | Demo traffic | - |

## 🛠️ Common Commands

```bash
# Start all services
docker compose up -d

# View logs
docker compose logs -f

# View specific service logs
docker compose logs -f control-plane

# Stop all services
docker compose down

# Stop and remove volumes (clean reset)
docker compose down -v

# Restart a single service
docker compose restart control-plane
```

## 🔍 Troubleshooting

### Services not starting?

```bash
# Check service status
docker compose ps

# Check for errors
docker compose logs --tail=50

# Check specific service
docker compose logs control-plane --tail=100
```

### Database connection issues?

```bash
# Verify PostgreSQL is healthy
docker compose exec postgres pg_isready -U stoa

# Check database tables
docker compose exec postgres psql -U stoa -c '\dt stoa.*'

# Check OASIS data loaded
docker compose exec postgres psql -U stoa -c "SELECT name, display_name FROM stoa.tenants;"
```

### Keycloak not ready?

Keycloak can take 30-60 seconds to start. Check:
```bash
docker compose logs keycloak | grep "started in"
```

### Grafana shows no data?

The metrics simulator needs control-plane to be healthy first:
```bash
# Check simulator logs
docker compose logs metrics-simulator

# Should see "Historical data generation complete!"
```

### Port already in use?

Default ports:
- 3000: Portal
- 3001: Grafana
- 8080: API
- 8081: Keycloak
- 8082: MCP Gateway
- 9090: Prometheus
- 19092: Redpanda Kafka API

Change conflicting ports:
```bash
# Edit docker-compose.yml "ports" section, or:
docker compose down
# Edit ports in docker-compose.yml
docker compose up -d
```

### Not enough memory?

STOA requires ~4GB RAM. Check:
```bash
docker stats --no-stream
```

If running low, you can disable observability temporarily by commenting out the prometheus, grafana, loki, promtail, and metrics-simulator services.

### Mac M1/M2/M3 (Apple Silicon)?

All images are multi-arch and should work automatically. If you see issues:
```bash
# Force rebuild
docker compose build --no-cache
docker compose up -d
```

### Clean reset

```bash
# Stop and remove everything (including data)
docker compose down -v

# Start fresh
docker compose up -d
```

## 📚 Next Steps

- **[Full Documentation](https://docs.gostoa.dev)** — Complete guides and API reference
- **[UAC Contracts](https://docs.gostoa.dev/concepts/uac)** — Learn about Universal API Contracts
- **[MCP Integration](https://docs.gostoa.dev/guides/mcp)** — Connect to Claude.ai
- **[Production Deployment](https://docs.gostoa.dev/deployment)** — Kubernetes & Helm charts

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](https://github.com/stoa-platform/stoa/blob/main/CONTRIBUTING.md).

## 📄 License

Apache 2.0 — See [LICENSE](LICENSE) for details.

---

<p align="center">
  <strong>STOA</strong> — Sovereign iPaaS — API &amp; integration platform<br>
  <a href="https://gostoa.dev">Website</a> •
  <a href="https://docs.gostoa.dev">Docs</a> •
  <a href="https://github.com/stoa-platform/stoa">GitHub</a>
</p>

## AI Usage & Commit Provenance

AI-assisted contributions are welcome when AI involvement is transparent and a
named person stays accountable for the change. A maintainer reads the final diff
before merge, except for limited changes delegated to AI agents under the
conditions of [Review Before Merge](https://github.com/stoa-platform/stoa/blob/main/CONTRIBUTING.md#review-before-merge).
Contributors remain responsible for every submitted change, including keeping
credentials and private data out of prompts.

Commits declare provenance in a single contiguous trailer block (with no blank
lines between trailers) at the end of the commit message:

- `AI-Generated-By: <tool>` — when an AI tool produced any submitted content
  (code, tests, or documentation).
- `Signed-off-by: <name> <email>` — required Developer Certificate of Origin
  (DCO) sign-off.
- `Human-Verified-By: <name>` — added only after the named human has verified
  the final change (omit it otherwise).

See the [AI and Human Verification Trailers](https://github.com/stoa-platform/stoa/blob/main/CONTRIBUTING.md#ai-and-human-verification-trailers)
section of the main STOA repository's `CONTRIBUTING.md` for the full policy and rules.
