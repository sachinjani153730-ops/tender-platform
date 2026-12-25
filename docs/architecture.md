# Architecture Baseline — Tender Intelligence Platform (Product 1)

## Core Principles
1. **Simple modular monolith first:** `apps/web` (Next.js), `apps/api` (NestJS), and later `services/ai` (FastAPI internal-only service). No unnecessary microservices.
2. **Product 1 boundary:** Zero automated external scraping in this repo. Authorised manual entry, document uploads, and permitted imports only.
3. **Database-enforced tenant isolation:** PostgreSQL 18 with two distinct roles:
   - `tender_owner`: DDL/migrations only (never used by the running web API).
   - `tender_app`: Runtime DML only (`NOSUPERUSER`, `NOBYPASSRLS`, no `CREATE` on `public`). All tenant-scoped tables use Row-Level Security (RLS) keyed by transaction-local `SET LOCAL app.current_tenant_id`.
4. **Deterministic financial math:** BOQ totals, L1/L2/L3 rankings, margins, markups, and break-even prices run inside pure, unit-tested TypeScript functions using exact decimal arithmetic (`NUMERIC(18,4)` in DB). AI explains and extracts; AI never invents financial inputs.
5. **Untrusted input everywhere:** Uploaded PDFs/DOCX/XLSX and extracted text are untrusted (prompt-injection and malware risk). Validate MIME/magic bytes, enforce size limits, store outside web root under UUID filenames, and never expose secrets or cross-tenant records to AI prompts.
6. **Zero fabricated data:** Every dashboard KPI, chart, tender, bidder rank, and citation comes from verified database records or shows `Insufficient Data` / empty states.

## Local Ports (Development)
- `http://localhost:3000` — `apps/web` (Next.js)
- `http://127.0.0.1:4000` — `apps/api` (NestJS REST `/api/v1`)
- `127.0.0.1:5432` — PostgreSQL 18 (`tender_dev`)
- `http://127.0.0.1:8001` — `services/ai` (FastAPI, Phase C, localhost-only)

## Open Approval Gates (Do Not Decide Silently)
- External AI provider vs. local AI processing (data privacy & cost)
- Subscription/payment model vs. manual admin provisioning
- Monthly hosting budget & production cloud provider
- Commercial reference-book / document licensing
- External security testing budget