# Initial Security Threat Model & Risk Register Gap Note

> **IMPORTANT GAP:** The owner's original approved **50-risk register** referenced in Master Prompt Section 14 has **not yet been supplied**. No risk IDs or contents have been invented here. Once supplied, save it under `docs/security/` and map every implemented control directly to its original ID.

## Baseline Controls Already Verified (Phase A)
- PostgreSQL 18 bound strictly to loopback (`127.0.0.1` and `::1`).
- Least-privilege separation: `tender_app` cannot execute DDL (`ERROR: permission denied for schema public`) and carries `NOBYPASSRLS`.
- `.gitignore` excludes `.env`, secrets, keys, DB dumps, uploads, and build artifacts.
- AGPL dependency (`pymupdf 2.3`) rejected prior to installation.

## Priority Threat Classes (Addressed Incrementally from Phase B)
1. **Tenant isolation failure / IDOR** -> RLS (`NOBYPASSRLS`) + server-side tenant & RBAC guards + automated cross-tenant tests.
2. **Account takeover / credential stuffing** -> Argon2id password hashing, MFA, rate limits, secure cookie sessions.
3. **File upload / malware / path traversal** -> Size limits, magic-byte validation, UUID storage outside web root, attachment download headers, scanning pipeline in Phase C.
4. **Prompt injection / cross-tenant RAG poisoning** -> Strict system/data separation, tenant-filtered vector queries, mandatory source citations, human approval on bid decisions.
5. **Scraping / bulk export abuse** -> Rate limits, pagination caps, export quotas, audit logging.
6. **Financial tampering / calculation errors** -> Preserve raw vs. normalized BOQ values, deterministic Decimal math, formula/input/source explainability.