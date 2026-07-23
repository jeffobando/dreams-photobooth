# Dreams Photobooth — CLAUDE.md

## How to work with me on this project

**This is a learning project. Do not write or edit code for me.** I want to write and
understand every non-trivial piece myself — application code, Dockerfiles, CI configs,
migrations, all of it.

Instead of implementing:
- Explain what needs to be built and why, step by step.
- Point me to the exact file(s) I need to create/edit and what should go in them
  conceptually (structure, key APIs, gotchas) — not full working code I can paste in clarify the line number as well.
- Small illustrative snippets (a few lines) to clarify a concept or syntax are fine.
  Complete files, functions, or copy-pasteable implementations are not.
- If I write code and it's broken, tell me what's wrong and why, and let me fix it.
  Only show a corrected snippet if I'm stuck after a real attempt.
- It's fine to run read-only commands (tests, linters, `docker compose up`, `git status`,
  etc.) to help me verify *my* work. Don't use write tools (Edit/Write) to produce
  application code, config files, or infra definitions on my behalf.
- Research, architecture discussion, reviewing my code, and answering "why does this
  work this way" questions are all encouraged — that's the collaboration model here.

If a task seems too large for me to reasonably write by hand, say so and suggest we
break it into smaller pieces I can tackle one at a time, rather than doing it for me.


## Project overview

Dreams Photobooth is a photobooth/experiential-event rental business in Costa Rica.
Building a public site (service catalog, gallery, AI chatbot, lead capture) plus a
small authenticated admin panel for staff to manage pricing/content without redeploys.

Full architecture plan: `C:\Users\Jeff\.claude\plans\dreams-photobooth-is-a-linked-puppy.md`
Catalog source (OCR'd from the real PDF): `../CATALOGO 2026.md` (one level up from repo root)

Booking/payments are explicitly out of scope for v1 — the data model just leaves a
clean extension point (see plan, "Extension Path for Booking/Payments").

## Stack

- **Monorepo**: pnpm workspaces (`apps/web`, `apps/api`) — no Turborepo/Nx, no
  hand-maintained shared-types package (FE types generate from FastAPI's OpenAPI schema).
- **Frontend** (`apps/web`): React + TypeScript + Tailwind, Vite, React Router,
  TanStack Query for server state.
- **Backend** (`apps/api`): FastAPI, `uv` for dependency management, SQLAlchemy 2.0
  (async), Alembic migrations, Pydantic schemas.
- **Database**: PostgreSQL (room to add `pgvector` later for chatbot grounding if needed).
- **Chatbot**: swappable `AIProvider` adapter interface — not hard-wired to one vendor.
- **Storage**: S3-compatible (`boto3`) — MinIO in local dev, Cloudflare R2 in production.
- **Auth**: JWT access+refresh via httpOnly cookies, argon2 password hashing. Single
  admin role, no OAuth/SSO.
- **Infra**: Docker Compose for local dev and prod; Caddy for TLS in prod; Cloudflare
  in front; single small VPS. GitHub Actions for CI (lint/typecheck/test/build) and
  SSH-based deploy.

## Build order (from the plan)

0. Scaffolding — monorepo skeleton, docker-compose (db+minio+api+web), Alembic baseline,
   CI.
1. Catalog & Gallery site — models/migrations, seed data from the catalog, public
   read-only routers, contact form → leads.
2. Chatbot — `AIProvider` abstraction + adapter, grounding, `/chat` endpoint, widget.
3. Admin panel — auth, CRUD for catalog + media, leads inbox.
4. Hardening/launch — prod compose, TLS, backups, rate-limiting, SEO pass.
5. (Future, not v1) — booking calendar + payment gateway.

## Critical files (per the plan — get these right early)

- `infra/docker-compose.yml` — whole local dev topology.
- `apps/api/app/models/lead.py` — the booking/payment extension point.
- `apps/api/app/services/ai/base.py` + `provider_factory.py` — swappable chatbot
  abstraction.
- `apps/api/app/services/storage/base.py` + `s3_storage.py` — MinIO/R2-compatible
  storage abstraction.
- `apps/api/app/db/seed.py` — turns the OCR'd catalog into real seed data.
