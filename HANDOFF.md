# P03 · Aegis / Meridian: Handoff

> Factory: F1 · Status: In development (priority 3, maintenance only) · Last updated: 2026-11-26 by Claude

## Summary
Agentic payments and simulated banking platform: deterministic double-entry ledger, payment saga, MCP tool gateway
with autonomy levels A0–A3, human approval inbox, and agent squads (KYC, payment repair, financial-crime
investigation, reconciliation, disputes, ops copilot). Model layer: Google Gemini via the Google GenAI SDK.

## Current status
Phase 0 (foundations) and Phase 1 (walking skeleton) are recorded as done in `handsoff.md`. Backend is
Python/FastAPI managed with `uv`; portals are Next.js (`apps/customer-portal`, `apps/ops-console`); infra in
`infra/` (Docker, Helm, Terraform); evals in `evals/`. Tests were NOT re-run in the 2026-11-26 session.

## Where things are
- Agent rules + architecture guide: `AGENTS.md` (= `CLAUDE.md` = `GEMINI.md`).
- Detailed progress log and decisions 1–10: `handsoff.md`; ADRs: `docs/adr/README.md`.
- How to run everything: `docs/running-the-platform.md`; demo: `demo/walkthrough.md`.
- Proposal: `Aegis Agentic Financial Crime Investigation Platform (Project Proposal).md`.
- Registry stub: `za136/factory-hq` → `docs/projects/P03-aegis-meridian.md`.

## How to run
```bash
uv sync
uv run python -m data.generator.cli --profile dev --output data/corpora/synthetic_dev.json
uv run uvicorn apps.api_gateway.main:app --host 0.0.0.0 --port 8000 --reload
```
Docker services and portals: `docs/running-the-platform.md`.

## How to test
`uv run pytest -v` (unit + integration) and `uv run aegis-eval --gate` (eval release gate).

## Decisions
- Decisions 1–10 (uv, modular monolith, Redpanda, synthetic data, Gemini, ledger design, auth, hybrid MCP gateway,
  Next.js monorepo): see `handsoff.md` and `docs/adr/README.md`.
- 2026-11-26 · Owner decision (delegated) · priority lowered to 3; maintenance only.
- 2026-11-26 · Claude · `AGENTS.md`/`CLAUDE.md` added as copies of the agent guide; Windows `Zone.Identifier`
  files removed; this `HANDOFF.md` added in the standard format.

## Open questions and blockers
- None blocking. The eval gate result has not been recorded since Phase 1.
- `apps/api-gateway/main.py` and `apps/api_gateway/main.py` are identical copies (109 lines each) that are kept in
  sync by hand. Only `apps.api_gateway` is importable (`uvicorn apps.api_gateway.main:app`); check
  `infra/docker/Dockerfile.api-gateway` and remove the hyphen copy in one change.

## Next actions
1. Run `uv run pytest -v` and `uv run aegis-eval --gate`; record the result in the session log.
2. Remove the duplicate `apps/api-gateway/` once the Dockerfile uses `apps.api_gateway`.
3. Reuse Mahn-Agent's validator-feedback and approval patterns where they overlap.

## Session log
- 2026-11-01 → 2026-11-07 · Gemini (Antigravity) · Phase 0 + Phase 1, see `handsoff.md`.
- 2026-11-26 · Claude · agent files unified, junk files removed, standard handoff added · no tests run.
