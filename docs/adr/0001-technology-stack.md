# ADR-0001: Validated Technology Stack & Licensing Decisions

- **Status:** Accepted (verified against live npm & PyPI registries on 2026-12-25)
- **Host Environment:** Windows 11 Home Single Language (64-bit), Intel Core i5-10300H @ 2.50GHz, 16.0 GB RAM (15.8 GB usable), NVIDIA GeForce GTX 1650 (4 GB) + Intel UHD Graphics (128 MB), `C:` 99.67 GB free
- **Runtimes:** Node.js `v26.15.1`, npm `11.21.3`, Python `3.14.10`, PostgreSQL `18.7`, Git `2.55.0.windows.5`, VS Code `1.151.1`

## Approved Packages

### Frontend (`apps/web`)
- `next 16.5.3` (MIT) + `react 19.3.1` (MIT)
- `tailwindcss 4.3.5` (MIT) + `lucide-react 1.96.0` (ISC)
- `@tanstack/react-table 9.3.8` (MIT)
- `recharts 3.11.3` (MIT)
- `motion 15.0.3` (MIT)
- `@playwright/test 1.66.1` (Apache-2.0)

### Backend (`apps/api`)
- `@nestjs/core 12.7.6` (MIT) + `@nestjs/platform-express 12.7.6` (MIT)
- `@nestjs/swagger 12.2.0` (MIT)
- `zod 4.6.7` (MIT)
- `argon2 0.45.3` (MIT — native addon load test required on Node v26.15.1 Windows x64 in Phase B)
- `pg 8.23.1` (MIT) + `@types/pg 8.23.1` (MIT) + `@types/node 26.6.12` (MIT)
- `drizzle-orm 0.45.4` (Apache-2.0) + `drizzle-kit 0.31.11` (MIT)
- `jest 30.5.2` (MIT) + `ts-jest 29.4.15` (MIT)
- `typescript 5.9.3` (Apache-2.0) — pinned `<7.0` to satisfy `ts-jest 29.4.15` (`>=4.3 <7`); `6.0.3` also satisfies both `ts-jest` and `@nestjs/swagger` and can be evaluated later

### AI & Document Service (`services/ai` — Phase C)
- `fastapi 0.168.4` (MIT, `Win314Wheel=True`)
- `uvicorn 0.58.0` (BSD-3-Clause, `Win314Wheel=True`)
- `pydantic 2.14.4` (MIT, `Win314Wheel=True`)
- `pypdf 7.4.2` (BSD-3-Clause, `Win314Wheel=True`)
- `pdfplumber 0.11.11` (MIT, `Win314Wheel=True`)
- `python-docx 1.2.0` (MIT, `Win314Wheel=True`)
- `openpyxl 3.1.5` (MIT, `Win314Wheel=True`)
- `pytest 9.2.0` (MIT, `Win314Wheel=True`)
- `pgvector 0.5.1` (MIT, `Win314Wheel=True`; PostgreSQL server extension deferred to Phase C)

## Rejected / Deferred Candidates
- **`pymupdf 2.3` — REJECTED:** Dual-licensed `GNU AFFERO GPL 3.0 or Artifex Commercial License`. Unsuitable for closed/commercial SaaS without a paid license.
- **`pypdfium2 5.16.0` — UNAPPROVED:** License metadata empty in PyPI response; do not adopt without explicit license verification.
- **`typescript 7.1.2` — DEFERRED:** Violates `ts-jest 29.4.15` peer range (`>=4.3 <7`).
- **`prisma 8.0.1` (Apache-2.0) — REJECTED IN FAVOR OF DRIZZLE:** `drizzle-orm` offers lighter overhead, exact SQL control for PostgreSQL 18 Row-Level Security (`SET LOCAL`), and cleaner dual-role migration separation.
- **Redis / BullMQ / Docker Desktop — DEFERRED:** Avoid unnecessary services until workload metrics justify them. Native PostgreSQL runs cleanly on the dev PC.