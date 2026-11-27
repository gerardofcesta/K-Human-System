# Adversarial Security & Least-Privilege Operations (`Privacy-by-Design`) — K-HS

> **Terminology & Compliance Precision:** Within **K-HS**, runtime domain services (`kairos_app`, `klastos_app`) process financial cashflows, bank imports, and schedules in-memory per authenticated tenant while encrypting vault secrets at rest (`AES-256-GCM`). The administrative plane (`K // Ops`) enforces **Least-Privilege / Zero-Payload Observability**—it monitors infrastructure telemetry, WAL sizes, and authentication security events without querying or exposing user financial ledgers, net worth, or personal schedules.

## 1. Red-Team Verification Matrix

Before public beta deployment, the entire 4-service stack underwent automated adversarial red-team probing across authentication, authorization, injection, and transport boundaries:

| Threat Category | Attack Vector Tested | Architectural Mitigation | Verified Outcome |
| :--- | :--- | :--- | :---: |
| **Internal API Exposure** | Direct external calls to `/api/ops/*` on public subdomains | Edge matcher `@ops_blocked` returns `404` before reaching app containers | **Blocked (`404`)** |
| **Secret Misconfiguration** | Missing `KOPS_SERVICE_KEY` in cloud/webapp mode falling back to dev defaults | Strict fail-closed startup check refusing default keys outside loopback dev | **Fail-Closed** |
| **API Surface Reconnaissance** | Automated scraping of `/docs`, `/redoc`, `/openapi.json` | Disabled by default across all FastAPI apps (`docs_url=None`, `openapi_url=None`) | **Blocked (`404`)** |
| **Downstream Path Injection** | Encoded slashes (`%2f`, `%5c`, `..`) in admin user/invite parameters | Regex allowlist + `urllib.parse.quote(..., safe="")` + ASGI path guard | **Blocked (`400/422`)** |
| **Cross-Site Request Forgery** | Cross-origin POSTs, `Origin: null` sandboxed iframes, cross-site `Referer` | Same-host `Origin` check + `Origin: null` rejection + custom `X-*-Request: 1` header | **Blocked (`403`)** |
| **Invite Quota Exhaustion** | Failing password validation after invite code increment | Two-phase check (`consume=False` pre-validation; atomic consumption inside user-create transaction) | **Mitigated** |
| **Path Traversal on Exports/Backups** | `../` or symlink escapes on backup filenames and document jobs | Strict filename regex + `Path.resolve().is_relative_to(allowed_root)` | **Blocked** |
| **Sensitive Response Caching** | Shared browser or intermediary caching of `/api/*` payloads | Mandatory `Cache-Control: no-store, private` + `Pragma: no-cache` middleware | **Enforced** |

---

## 2. Cryptographic Tamper-Evident Audit Chain

Administrative actions (user suspension, session revocation, invite lifecycle, backup creation, 2FA changes, and failed login attempts) are recorded in an append-only SQLite table protected by a sequential `HMAC-SHA256` chain:

$$\mathrm{HMAC}_i = \mathrm{HMAC\text{-}SHA256}\left(K_{\mathrm{audit}},\; \mathrm{HMAC}_{i-1} \,\|\, \mathrm{CanonicalJSON}(e_i)\right)$$

### Concurrency & Key-Rotation Invariants
1. **Decoupled Audit Key (`kops_audit.key`):** Stored with `0600` owner-only permissions independently of inter-service transport keys (`KOPS_SERVICE_KEY`), with authenticated re-anchoring (`AUDIT_CHAIN_REANCHORED`) when keys are rotated.
2. **Zero Forking Under Concurrency:** Appending an event acquires both a process-level `threading.Lock()` and an explicit SQLite `BEGIN IMMEDIATE` write transaction prior to reading `HMAC_{i-1}`, making chain bifurcation under simultaneous requests impossible.

---

## 3. Verified SQLite WAL Hot Backups (Online Backup API + `:ro` Retry Guard)

To guarantee both **non-intrusive isolation** (backup workers cannot corrupt live volumes mounted `:ro`) and **consistency during concurrent FastAPI WAL checkpoints**, `_hot_copy_sqlite` combines bounded retry-backoff staging (`50ms -> 150ms -> 350ms`), SQLite's Online `.backup()` API, `PRAGMA integrity_check`, `AES-256-GCM` authenticated encryption, and an immediate post-write decrypt-and-verify gate:

```mermaid
sequenceDiagram
    autonumber
    participant KOPS as K // Ops Backup Engine
    participant RO as Read-Only Docker Mount (:ro)
    participant STAGE as Ephemeral Writable Staging Dir
    participant ENC as Verified Encrypted Backup Archive

    KOPS->>RO: Stream-copy app.db + app.db-wal + app.db-shm
    RO-->>STAGE: Isolated local copy (zero locks on live DB)
    KOPS->>STAGE: Open staged DB -> PRAGMA wal_checkpoint(TRUNCATE)
    KOPS->>STAGE: SQLite online .backup() + PRAGMA integrity_check
    STAGE-->>ENC: Seal & store verified snapshot + dry-run verify support
```
