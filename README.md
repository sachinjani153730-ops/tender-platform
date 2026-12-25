# Tender Intelligence Platform (Product 1)

Customer-facing AI-powered Tender Intelligence, Procurement Analytics & Security Platform designed for the Indian procurement market.

> **Product boundary:** This repository contains **Product 1 only**. Automated external collection (Product 2) is strictly separated and out of scope. Product 1 supports authorised manual data entry, document uploads, and permitted imports.

## Workspace Layout

- `apps/web` — Next.js 16 + React 19 + Tailwind CSS 4 frontend
- `apps/api` — NestJS 12 + Drizzle ORM + PostgreSQL 18 backend API
- `services/ai` — Python 3.14 + FastAPI document intelligence & RAG service (Phase C)
- `packages/shared` — Shared TypeScript types, Zod schemas, and domain constants
- `docs/` — Architecture, ADRs, threat model, source registry, and live progress tracker
- `infra/scripts/` — Local maintenance and backup helper scripts

## Verified Local Prerequisites

- Windows 11 (64-bit)
- Node.js `v26.15.1` / npm `11.21.3`
- Python `3.14.10`
- PostgreSQL `18.7` (bound strictly to `localhost`, dual roles: `tender_owner` & `tender_app`)
- Git `2.55.0`

## Getting Started (Phase A)

1. Copy `.env.example` to `.env` and fill in your local passwords (`tender_app` and `tender_owner`). Never commit `.env`.
2. See `docs/progress.md` for current build status and `docs/architecture.md` for the system blueprint.