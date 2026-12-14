# WEB VULN ASSESMENT

**Automated Web Vulnerability & Security Posture Assessment Platform**

Sentinel Web is a full-stack defensive security assessment platform designed for security engineers, DevSecOps teams, and website administrators to evaluate explicitly authorized HTTP/HTTPS web applications. It combines passive security posture analysis, safe TLS inspection, version-aware NVD CVE correlation, strictly non-intrusive Nuclei checks, transparent risk scoring, executive reporting, and a dark-mode SOC dashboard.

---

## Core Capabilities

1. **Authorized Target Management & SSRF Defense (`Module A`)**
   - Explicit domain allowlisting and mandatory ownership/authorization attestation before any target is saved or assessed.
   - Blocks `localhost`, RFC 1918 private networks, link-local addresses, CGNAT, IPv4-mapped IPv6 loopback, and cloud metadata endpoints (`169.254.169.254`, `metadata.google.internal`, `fd00:ec2::254`) by default.
   - Validates all resolved DNS records to prevent DNS rebinding and revalidates every redirect hop against both SSRF rules and the authorized domain allowlist.
   - Restricts assessments to approved HTTP/HTTPS ports (`80, 443` by default).

2. **HTTP Security Headers Analyzer (`Module B`)**
   - Evaluates `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, and `Cross-Origin-Opener-Policy`.
   - Provides detected value, expected configuration, risk classification, explanation, and actionable remediation.
   - Reports missing headers as defense-in-depth hardening/misconfiguration findings—never as confirmed exploitable vulnerabilities on their own.

3. **TLS/SSL Configuration Assessment (`Module C`)**
   - Uses safe, non-intrusive Python `ssl` + `cryptography` handshakes only.
   - Inspects certificate validity window, expiry countdown, subject/issuer, Subject Alternative Names (SANs), hostname matching, CA chain validation, negotiated TLS protocol version, cipher suite, and key strength.
   - Produces a transparent TLS grade (`A+` through `F`) with detailed deductions.

4. **Passive Technology Fingerprinting (`Module D`)**
   - Identifies web servers, CMS platforms, runtimes, JS frameworks, common libraries, and CDN/reverse proxies strictly from HTTP headers and HTML metadata.
   - Explicitly separates `CONFIRMED` declarations from `INFERRED` heuristic markers with evidence.

5. **CVE Intelligence Engine — NVD API 2.0 (`Module E`)**
   - Queries NIST NVD API 2.0 with database-backed response caching and automatic rate limiting (respects public 5 req/30s and authenticated 50 req/30s limits).
   - Evaluates CPE `versionStartIncluding`/`versionEndExcluding` bounds via `packaging.version` rather than naive product-name matching.
   - Marks uncertain or backport-ambiguous correlations as `POTENTIAL` / `PROBABLE` rather than confirmed exploitable vulnerabilities.

6. **Controlled Nuclei Integration (`Module F`)**
   - Wraps the official `nuclei` CLI via `asyncio.create_subprocess_exec` (never `shell=True`).
   - Enforces a strict allowlist of non-intrusive posture tags (`headers`, `ssl`, `tls`, `tech`, `misconfig`) and permanently excludes destructive/intrusive tags (`dos`, `fuzz`, `intrusive`, `bruteforce`, `exploit`, `rce`, `sqli`, `xss`, `lfi`, `ssrf`, `oast`, `default-login`, `takeover`).
   - Enforces `-disable-update-check`, `-no-interactsh`, rate limits, concurrency caps, hard timeouts, and JSONL parsing.

7. **Transparent Risk Scoring & Deduplication (`Module G`)**
   - Computes deterministic 0–100 finding risk scores from CVSS/severity weight, evidence quality, exposure, category weight, and confidence multiplier—storing the complete mathematical `score_breakdown` on every finding.
   - Deduplicates related issues across modules (e.g., overlapping HTTP header checks and Nuclei header templates) to prevent double-counting.

8. **SOC Dashboard & Executive Reporting (`Module H` + Reporting)**
   - React + TypeScript + Tailwind CSS + Recharts dark-mode operations console.
   - Export complete security reports in **PDF**, **JSON**, and **CSV**, clearly distinguishing verified vulnerabilities, potential vulnerabilities, configuration/hardening issues, and informational observations.

---

## Architecture Overview

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for full architectural diagrams and security design notes.

```text
WebVulnAssesment/
├── backend/
│   ├── app/
│   │   ├── api/            # FastAPI routers (auth, targets, assessments, findings, reports)
│   │   ├── core/           # Config, DB, scrypt/JWT security, SSRF guard, rate limiter, JSON logging
│   │   ├── models/         # SQLAlchemy 2.0 models (SQLite & PostgreSQL compatible)
│   │   ├── schemas/        # Pydantic v2 request/response schemas
│   │   ├── services/       # headers, tls, fingerprint, cve, nuclei, scoring, reporting, orchestrator
│   │   ├── workers/        # Bounded async background assessment runner
│   │   └── main.py
│   ├── tests/              # Pytest unit, security-control, and local-lab integration suite
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/                # React + Vite + TypeScript + Tailwind + Recharts SOC Dashboard
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
├── docs/
│   ├── ARCHITECTURE.md
│   └── PROGRESS.md
├── reports/
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## Quick Start (Local Development)

### 1. Configure Environment

```bash
cp .env.example .env
# Edit .env and set a strong SECRET_KEY and ADMIN_PASSWORD
```

### 2. Backend Setup (Python 3.12+)

```bash
python3 -m venv backend/.venv
source backend/.venv/bin/activate
pip install -r backend/requirements.txt

cd backend
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Interactive OpenAPI documentation is available at `http://localhost:8000/docs`.

### 3. Frontend Setup (Node.js 20+)

```bash
cd frontend
npm install
npm run dev
```

Open the SOC Dashboard at `http://localhost:5173`. Sign in with your configured `ADMIN_USERNAME` and `ADMIN_PASSWORD` from `.env`.

### 4. Optional: Install Nuclei CLI

If you want to run the non-intrusive Nuclei module locally, install the official ProjectDiscovery `nuclei` binary and reviewed templates, then configure `NUCLEI_BINARY_PATH` and `NUCLEI_TEMPLATES_DIR` in `.env`. If `nuclei` is not installed, Sentinel Web skips that module gracefully while completing all other engines.

---

## Docker Deployment (Production-Ready Stack)

```bash
cp .env.example .env
# Update SECRET_KEY, ADMIN_PASSWORD, and POSTGRES_PASSWORD in .env

docker compose up --build -d
```

- **Dashboard UI**: `http://localhost:3000`
- **Backend API**: `http://localhost:8000/api/health`
- **Database**: PostgreSQL 16 (`db` service)
- **Cache/Queue**: Redis 7 (`redis` service)

---

## Configuration Reference

| Variable | Default | Description |
| :--- | :--- | :--- |
| `SECRET_KEY` | Random on boot | **Required in production.** Signing key for JWT sessions (`openssl rand -hex 32`). |
| `DATABASE_URL` | `sqlite:///./sentinel_web.db` | SQLAlchemy connection string (supports PostgreSQL via `postgresql+psycopg://...`). |
| `ALLOW_PRIVATE_TARGETS` | `false` | Keep `false` in production. Only set `true` inside isolated local test labs. |
| `ALLOWED_PORTS` | `80,443` | Comma-separated allowlist of permitted web ports. |
| `NVD_API_KEY` | *(empty)* | Optional NIST NVD API 2.0 key (raises limit from 5 to 50 req / 30s). |
| `NVD_CACHE_TTL_HOURS` | `24` | Hours to cache NVD API responses in the database. |
| `NUCLEI_ENABLED` | `true` | Enable or disable the safe Nuclei subprocess wrapper. |
| `NUCLEI_TIMEOUT_SECONDS` | `90` | Hard subprocess timeout before termination. |
| `NUCLEI_RATE_LIMIT` | `10` | Max requests/second passed to Nuclei (hard-capped at 25). |
| `NUCLEI_CONCURRENCY` | `5` | Max concurrent Nuclei templates (hard-capped at 10). |

---

## REST API Summary

All endpoints except `/api/health` and `/api/auth/login` require `Authorization: Bearer <token>`.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service health check |
| `POST` | `/api/auth/login` | Authenticate and obtain JWT access token |
| `POST` | `/api/auth/logout` | Revoke current JWT session token |
| `GET` | `/api/auth/me` | Return authenticated user profile |
| `POST` | `/api/auth/users` | Create analyst/admin user (admin only) |
| `POST` | `/api/targets` | Register an authorized target (SSRF & allowlist validated) |
| `GET` | `/api/targets` | List registered targets with latest posture summary |
| `PATCH` | `/api/targets/{id}` | Update allowlist or authorization status |
| `DELETE` | `/api/targets/{id}` | Remove target and cascading assessment history |
| `POST` | `/api/assessments` | Queue an isolated background security assessment |
| `GET` | `/api/assessments` | List assessment runs |
| `GET` | `/api/assessments/{id}` | Get detailed module results and deduplicated findings |
| `GET` | `/api/dashboard/overview` | SOC KPIs, risk distribution, category breakdown, posture trend |
| `GET` | `/api/findings` | Search and filter findings across assessments |
| `GET` | `/api/findings/{id}` | Get finding details including transparent score breakdown |
| `PATCH` | `/api/findings/{id}` | Update remediation workflow status |
| `GET` | `/api/reports/{id}?format=pdf\|json\|csv` | Export executive assessment report |

---

## Example Assessment Workflow

```bash
# 1. Authenticate
TOKEN=$(curl -s -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"ChangeMeNow!2026"}' | jq -r '.access_token')

# 2. Register an explicitly authorized target
curl -s -X POST http://localhost:8000/api/targets \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Example Production Site",
    "url": "https://example.com",
    "authorization_owner": "Security Engineering (Ticket SEC-104)",
    "authorization_notes": "Authorized monthly security posture check",
    "authorization_confirmed": true,
    "allowlisted": true
  }'

# 3. Trigger an assessment
curl -s -X POST http://localhost:8000/api/assessments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"target_id": 1, "modules": ["headers", "tls", "fingerprint", "cve", "nuclei"]}'

# 4. Export PDF Report
curl -s -L "http://localhost:8000/api/reports/1?format=pdf" \
  -H "Authorization: Bearer $TOKEN" -o sentinel_report_1.pdf
```

---

## Running Tests

```bash
# Backend unit, security control, and local-lab integration tests
PYTHONPATH=backend backend/.venv/bin/pytest -v backend/tests

# Frontend TypeScript check & production bundle verification
npm --prefix frontend run build
```

---

## Known Limitations

- **Passive & Non-Intrusive Scope**: Sentinel Web intentionally does not perform authenticated business-logic testing, credentialed scanning, fuzzing, or exploit verification.
- **OS Backported Patches**: Banner-based NVD CVE correlations may appear when Linux distributions (Debian, RHEL, Ubuntu) backport fixes without changing upstream version numbers; all version-based CVE findings are therefore labeled as `POTENTIAL_VULNERABILITY` requiring operator verification.
- **TLS Cipher Enumeration**: Evaluates the server's preferred negotiated protocol and cipher via a single safe handshake rather than running exhaustive multi-handshake cipher brute-forcing.
- **In-Memory Rate Limiter / Revocation Store**: Default single-node deployments use thread-safe in-memory stores; multi-replica deployments should wire these stores to the bundled Redis service.

---

## Responsible-Use Policy

Sentinel Web is strictly intended for **defensive security posture assessment of web properties that you own or have explicit written authorization to assess**. Operators must:
1. Obtain documented permission before adding any domain to the allowlist.
2. Never disable SSRF guardrails (`ALLOW_PRIVATE_TARGETS=false`) in shared or production environments.
3. Respect rate limits, scope boundaries, and applicable laws and regulations.
# CyberS-WebVulnAssesment
