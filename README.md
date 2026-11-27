# K-HS // Human System — Technical Architecture & Security Showcase

[![Live Ecosystem](https://img.shields.io/badge/Live%20Portal-khuman.app-0ea5e9)](https://khuman.app)
[![Kairos](https://img.shields.io/badge/Platform%201-Kairos%20Financial%20HS-10b981)](https://github.com/gerardofcesta/Kairos-HS)
[![Klastos](https://img.shields.io/badge/Platform%202-Klastos%20Temporal%20HS-8b5cf6)](https://github.com/gerardofcesta/Klastos-HS)
[![Security Posture](https://img.shields.io/badge/Security-OWASP%20ASVS%20L2%20%7C%20Red--Team%20Verified-16a34a)](docs/SECURITY_AND_ZERO_KNOWLEDGE_OPS.md)

**K-HS (`K // Human System`)** is an integrated dual-platform software ecosystem engineered to augment human decision-making across the two scarcest personal resources: **capital (`Kairos Financial HS`)** and **cognitive time (`Klastos Study & Temporal HS`)**.

> **Scope of this Repository:** **K-HS** is an active commercial-track platform currently open in **public beta** at [**`https://khuman.app`**](https://khuman.app). Application source code is proprietary and maintained in private repositories; this public showcase documents the **system architecture, container/edge hardening, cryptographic audit mechanisms, and red-team security engineering** behind the live stack.

---

## Ecosystem Matrix

| System Component | Domain & Core Engineering Scope | Live Endpoint | Technical Deep-Dive |
| :--- | :--- | :--- | :--- |
| **K-HS Unified Portal** | Prerendered multi-route scrollytelling SPA, JSON-LD structured metadata, live CORS health probes, zero-sourcemap edge bundle | [`khuman.app`](https://khuman.app) | [Infrastructure & Edge](docs/INFRASTRUCTURE_AND_EDGE.md) |
| **Kairos Financial HS** | Quantitative personal ERP: SML/APT lab, Auto TCO 2.0, TAN/TAEG feasibility, F24/INPS net spendable liquidity, SHA-256 bank importer, Dual-Slot `AES-256-GCM` vault | [`kairos.khuman.app`](https://kairos.khuman.app) | [`Kairos-HS` Repo](https://github.com/gerardofcesta/Kairos-HS) |
| **Klastos Temporal HS** | Deterministic 30-day liquid scheduler (`PERIO`), Active Recall SRS loop, hierarchical 3-level Skill Trees, biomechanical Gym progression & sandboxed PDF studio | [`klastos.khuman.app`](https://klastos.khuman.app) | [`Klastos-HS` Repo](https://github.com/gerardofcesta/Klastos-HS) |
| **K // Ops Control Plane** | Least-privilege real-time observability (`3s` delta CPU/RAM/WAL, zero financial/ledger payload visibility), `HMAC-SHA256` hash-chained tamper-evident audit ledger, ACID hot SQLite backup staging & TOTP 2FA | *Internal Restricted Plane* | [Privacy-by-Design Ops & Security](docs/SECURITY_AND_ZERO_KNOWLEDGE_OPS.md) |

---

## Production Deployment & Trust-Boundary Topology

```mermaid
flowchart TB
    USER["Browser / Mobile PWA Client (Desktop >=1024px | Laptop 1280x720 | Mobile 375px)"]

    subgraph EDGE["Edge Reverse Proxy (Caddy 2 — TLS 1.3 / HSTS / Route Isolation)"]
        CADDY["Caddy Ingress — HSTS · Blocks /api/ops/* & /releases/* (404)"]
    end

    subgraph RUNTIME["Unprivileged Docker Network (cap_drop: ALL, non-root UID, 0 .map sourcemaps)"]
        PORTAL["khs_portal — Prerendered React 18 SPA"]
        KAIROS["kairos_app — FastAPI + SQLite WAL Quantitative Wealth Engine"]
        KLASTOS["klastos_app — FastAPI + SQLite WAL PERIO Scheduler & SRS"]
        KOPS["kops_admin — Least-Privilege Control Plane + HMAC Audit + TOTP 2FA"]
    end

    subgraph STORAGE["Isolated Volumes & Cryptographic Backups"]
        VKAIROS[("kairos_data (WAL)")]
        VKLASTOS[("klastos_data (WAL)")]
        VBAK[("Encrypted Hot Backups (Stage Copy -> WAL Truncate -> Integrity Check)")]
    end

    USER -->|"HTTPS TLS 1.3"| CADDY
    CADDY -->|"khuman.app"| PORTAL
    CADDY -->|"kairos.khuman.app"| KAIROS
    CADDY -->|"klastos.khuman.app"| KLASTOS
    KAIROS --> VKAIROS
    KLASTOS --> VKLASTOS
    VKAIROS -. "Mounted :ro (Read-Only)" .-> KOPS
    VKLASTOS -. "Mounted :ro (Read-Only)" .-> KOPS
    KOPS -->|"Atomic Staged Snapshot"| VBAK
```

---

## Key Engineering Highlights Across the Stack

### 1. Defense-in-Depth WebApp Hardening (Phase V9 Audit)
* **Zero Source-Code Leakage in Production Bundles:** All four Vite TypeScript frontends build with `sourcemap: false` (verified `0` `.map` artifacts across container images) and multi-stage Dockerfiles that copy exclusively compiled static assets and runtime Python packages into Stage 3.
* **Linux Capability Dropping (`cap_drop: [ALL]`):** Application containers run as non-root users with **all** Linux kernel capabilities dropped (`NET_BIND_SERVICE` is granted solely to the edge proxy, with file capabilities stripped from internal static servers).
* **API Enumeration & Cache Prevention:** OpenAPI/Swagger endpoints (`/docs`, `/redoc`, `/openapi.json`) are disabled by default (`404`) in production; every authenticated JSON response enforces `Cache-Control: no-store, private` and `Pragma: no-cache` to prevent proxy or shared-browser caching of financial or personal planning data.
* **Strict Anti-CSRF & Proxy-Aware Session Security:** Mutating endpoints enforce triple verification—same-host `Origin` validation (explicitly rejecting `Origin: null` and cross-site `Referer`), custom request headers (`X-Kairos-Request: 1`, `X-KOps-Request: 1`), and `Secure` + `HttpOnly` session cookies bound to `X-Forwarded-Proto: https` exclusively from trusted private Docker CIDR ranges.

### 2. Least-Privilege Observability & Tamper-Evident Audit Chain (`K // Ops`)
* **Privacy-by-Design Multi-Tenant Governance:** The administrative plane monitors service latency, SQLite `+ WAL` growth, onboarding completion funnels, and invite-code quotas under strict least-privilege isolation—**never querying or exposing user financial ledgers, net worth, private notes, or study syllabi** (while runtime domain engines process user analytics in-memory and encrypt vault secrets at rest).
* **Serialized `HMAC-SHA256` Audit Chain:** Every administrative or authentication event is appended inside an explicit `BEGIN IMMEDIATE` SQLite transaction guarded by an in-process mutex using a dedicated `0600` 256-bit key (`kops_audit.key`). Each row signs `HMAC(key, prev_hmac || canonical_event_payload)`, preventing concurrent race-condition chain forks and making retroactive log tampering mathematically detectable.
* **Verified Hot SQLite Backups:** Production data volumes (`kairos_data`, `klastos_data`) are snapshotted via retry-guarded staging with SQLite Online Backup API (`.backup()`), `PRAGMA integrity_check`, `AES-256-GCM` authenticated encryption, and immediate post-write restore verification before retention promotion.

### 3. Adaptive Multi-Device Ergonomics (`Desktop Workstation` vs. `Mobile Companion`)
* **Desktop & `1280x720` Laptop Precision:** High-density analytical workstations (multi-column financial tables, interactive Plotly/SVG charts, collapsible sidebars, and day-first side-panel planners) verified against automated layout-overflow guards (`27/27` zero-overflow checks) and `100%` strict `IT/EN` i18n parity (`1,200+` verified translation keys).
* **Focused `< 768px` Smartphone Companion:** Instead of cramming desktop complexity onto small viewports, mobile viewports render purpose-built 4-tab companion interfaces—quick net-worth/patrimony cards on **Kairos**, and `Agenda` + offline WebAudio `Focus` + `Gym` rest-timer execution on **Klastos**.

---

## Architectural Documentation

* [`docs/INFRASTRUCTURE_AND_EDGE.md`](docs/INFRASTRUCTURE_AND_EDGE.md) — Multi-stage Docker topology, Caddy TLS edge rules, SEO prerendering, and zero-downtime health watchdogs
* [`docs/SECURITY_AND_ZERO_KNOWLEDGE_OPS.md`](docs/SECURITY_AND_ZERO_KNOWLEDGE_OPS.md) — Red-team threat matrix, least-privilege observability boundaries, `HMAC-SHA256` audit chain design, CSRF/SSRF mitigations, and verified WAL backup pipeline
* **Platform Technical Repositories:**
  * [**`Kairos-HS`**](https://github.com/gerardofcesta/Kairos-HS) *(Quantitative Finance & Personal ERP)*
  * [**`Klastos-HS`**](https://github.com/gerardofcesta/Klastos-HS) *(Algorithmic Scheduling, SRS & Biomechanics)*
  * [**`Kairos-Financial-OS` (v1 Alpha Archive)**](https://github.com/gerardofcesta/Kairos-Financial-OS) *(Historical R&D Origin)*
