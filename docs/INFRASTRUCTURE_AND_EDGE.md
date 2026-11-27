# Infrastructure, Container Hardening & Edge Routing — K-HS

## 1. Edge Reverse Proxy & Route Confinement

All external HTTP/3 and TLS 1.3 traffic terminates at a single hardened **Caddy 2** ingress layer before reaching internal Docker bridge networks:

1. **Subdomain & Origin Segregation:**
   - `khuman.app` -> Prerendered static portal (`khs_portal`), serving 8 localized SEO routes (`IT`/`EN`), `JSON-LD` schema graphs, and live CORS `/health` status indicators.
   - `kairos.khuman.app` -> `kairos_app` FastAPI + SPA container.
   - `klastos.khuman.app` -> `klastos_app` FastAPI + SPA container.
2. **Edge-Enforced Internal Route Blocking:**
   - Internal administrative synchronization hooks (`/api/ops/*`, except read-only global maintenance banners `GET /api/ops/banner`) are unconditionally blocked at the edge (`HTTP 404`), making them reachable solely over the internal Docker service mesh.
   - Legacy desktop artifact paths (`/releases/*`) return `HTTP 404` at the edge under the 100% WebApp/PWA distribution model.
3. **Trusted Forwarded Headers:**
   - Application servers restrict `--forwarded-allow-ips` to private container subnets so external clients cannot spoof `X-Forwarded-For` or `X-Forwarded-Proto`.

---

## 2. Multi-Stage Container Engineering

Every service in the **K-HS** stack follows a strict 3-stage build pipeline:

| Build Stage | Responsibility | Discarded Before Production Image |
| :--- | :--- | :--- |
| **Stage 1 — Frontend Builder (`node:20-alpine`)** | TypeScript strict typecheck (`tsc`) + Vite bundle (`sourcemap: false`) | `node_modules/`, raw `.ts`/`.tsx` sources, frontend build toolchain |
| **Stage 2 — Python Wheel / Venv Builder (`python:3.12-slim`)** | Compiles pinned Python wheels and validates dependency hashes | Compilers (`gcc`), pip caches, test runners (`pytest`, `ruff`, `bandit`) |
| **Stage 3 — Minimal Runtime** | Copies only runtime Python packages + compiled `dist/` assets; runs as unprivileged `uid != 0` with `cap_drop: [ALL]` | `.git/`, `tests/`, markdown design specs, `.env` templates |

---

## 3. Real-Time Telemetry Sampling

Rather than spawning heavy external monitoring stacks (Prometheus/Grafana/Java agents) that compete for RAM on lean cloud nodes, `K // Ops` implements a lightweight asynchronous Python telemetry sampler:

- Computes instantaneous host CPU utilization (`0.0–100.0%`) via `/proc/stat` kernel jiffies delta on Linux (with Win32 `GetSystemTimes` parity for local staging).
- Measures true SQLite storage footprint by summing main `.db` + active `.db-wal` write-ahead log segments.
- Polls downstream service health concurrently via a shared `httpx.AsyncClient` (`asyncio.gather`), maintaining a 30-sample circular ring buffer in RAM to render live `3s` SVG sparklines in the operator console.
