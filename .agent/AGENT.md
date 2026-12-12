# mzivojin-dev/theboss-photos

Project guidance for the Hub's coding agent. It is appended to the agent's system prompt
verbatim; keep it short and factual. Agent runs can't change anything under `.agent/`.

## Overview

A self-hosted viewer for a Google Photos library exported with Google Takeout, running on GCP.
Ingestion copies Takeout Archives from Google Drive into GCS (Previews and Originals) and a
Firestore Photo Index; later jobs build Trip Compilations, Similar Groups and Embeddings for
Semantic Search. A Cleanup page tells the user which days are safe to delete from Google Photos.

- `app/`: Next.js web app (timeline, search, cleanup). Logic in `src/lib`, tests in `src/__tests__`.
- `jobs/ingest/`: Python Cloud Run Job that ingests Takeout Archives.
- `jobs/compile/`: Python Compilation, Grouping and Embedding Jobs, plus the embed-text service.
- `infra/`: Terraform for GCP (Cloud Run, Firestore, GCS, IAP, IAM).
- `compose.yaml`: local Docker setup. `CONTEXT.md` is the domain glossary; `docs/` holds PRDs,
  ADRs (`docs/adr/`) and agent docs (`docs/agents/`).

## Stack

- TypeScript, Next.js 15, React 19, Node 22; Jest with ts-jest.
- Python 3.12; pytest 8. `jobs/compile` uses OpenCV, CPU-only torch and open_clip (SigLIP2).
- GCP: Cloud Run, Firestore, GCS, IAP; Terraform; Docker compose.

## Build and test

- Install: `npm ci --prefix app`, `python3 -m pip install -r jobs/ingest/requirements-dev.txt`,
  `python3 -m pip install -r jobs/compile/requirements-dev.txt` (about 1 GB of CPU torch).
- Test: `npm test --prefix app`, `(cd jobs/ingest && python3 -m pytest)`,
  `(cd jobs/compile && python3 -m pytest)`.
- Lint: `npm run typecheck --prefix app` (`tsc --noEmit`). There is no ESLint or Python linter yet.

The commands the runner uses live in `.agent/policy.yaml`.

## Conventions

- Use the domain terms in `CONTEXT.md` (Takeout Archive, Preview, Original, Photo Index, Trip,
  Compilation, Similar Group, Safe Day, ...) in code, tests and docs. Read the ADRs touching the
  area you change; record new decisions as a numbered ADR in `docs/adr/`.
- Tests never call real GCP or Google APIs: use the fakes (`jobs/ingest/tests/in_memory_adapters.py`,
  `jobs/compile/tests/builders.py`, `app/src/lib/fake-cleanup-store.ts`) and Jest mocks.
  Jest tests import their globals from `@jest/globals`.
- Add or update tests alongside every behaviour change, in the package that owns it.
- Never delete or overwrite user media or Originals. Deleting from Google Photos is manual (ADR 0002).
- Don't change `infra/*.tf` unless the task asks for it, and never commit Terraform state,
  `.tfvars`, `.env` files or credentials.
