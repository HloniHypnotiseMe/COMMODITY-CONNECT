# START HERE — Commodity Connect

> Mandatory entry point for every human developer, AI coding agent, reviewer and release operator working in this repository.

## Non-negotiable product boundary

Commodity Connect is an independent commodity-trade deal-room product. It must retain its own repository, product requirements, trade-domain rules, frontend, backend/API ownership, tests, product configuration, migrations/schema ownership and release lifecycle.

**Diesel Connect is a separate product and repository. Do not merge the products.**

C6 SaaS Core is a shared platform, not the owner of Commodity Connect's trade business logic. Commodity Connect must own its deal lifecycle, counterparty/mandate workflows, deal-room permissions, commission-chain rules, product-specific payment orchestration and product-specific schema/migrations. Shared C6 services may provide generic identity/session primitives, tenant controls, audit/evidence infrastructure and common platform contracts. RemotePay owns provider integration, payment ledger and authoritative payment reconciliation.

The current architecture and extraction boundary must be verified against the code and deployment evidence before implementation. Do not assume a service is live because a client, route, container image or deployment manifest exists.

## Build gate: read these six documents first

The six documents below are the required source of truth. A document is **not complete** merely because a similarly named concept appears in the README or scattered wave documents.

| Required document | Canonical location | Current status |
|---|---|---|
| Product Requirements Document (PRD) | [docs/PRD.md](docs/PRD.md) | Not yet established as the approved canonical PRD |
| Technical Requirements Document (TRD) | [docs/TRD.md](docs/TRD.md) | Existing architecture notes need consolidation and approval |
| App Flow | [docs/APP-FLOW.md](docs/APP-FLOW.md) | Not yet established as the approved canonical app flow |
| UI Design Brief / Guide | [docs/UI-DESIGN-GUIDE.md](docs/UI-DESIGN-GUIDE.md) | Not yet established as the approved canonical UI guide |
| Backend Schema | [docs/BACKEND-SCHEMA.md](docs/BACKEND-SCHEMA.md) | Existing migrations and persistence contracts need a documented schema map |
| Implementation Plan | [docs/IMPLEMENTATION-PLAN.md](docs/IMPLEMENTATION-PLAN.md) | Existing wave documents need consolidation into a dependency-ordered, acceptance-gated plan |

**Build rule:** do not start a new feature, redesign, schema change or integration based on assumptions while its relevant requirements are missing or unresolved. First document the proposal, identify dependencies and risks, and obtain product-owner approval. Existing code is evidence to audit, not automatic proof that the intended product specification is correct.

## Existing reference material

Read these as supporting evidence, not substitutes for the six canonical documents:

- [Repository README](../README.md) — product boundary and current integration claims.
- [Architecture](ARCHITECTURE.md)
- [Production gates](PRODUCTION-GATES.md)
- [Testing Department](TESTING-DEPARTMENT.md)
- [Wave 1 — V1/V2 reconciliation](WAVE-1-V1-V2-RECONCILIATION.md)
- [Wave 2 — FIRE core](WAVE-2-FIRE-CORE.md)
- [Wave 3 — Agent Company](WAVE-3-AGENT-COMPANY.md)
- [Wave 4 — Trade Evidence](WAVE-4-TRADE-EVIDENCE.md)
- [Wave 5 — Revenue](WAVE-5-REVENUE.md)
- [Wave 6 — C6 Platform](WAVE-6-C6-PLATFORM.md)
- `src/` — current product UI, domain rules and platform clients.
- `tests/` — current automated product and integration contracts.

## Required document contents

1. **PRD:** product vision, target trade participants, problems, use cases, scope/non-scope, commodity/corridor priorities, deal lifecycle, commission rules and measurable success metrics.
2. **TRD:** approved stack, independent backend/API deployment architecture, shared C6 service contracts, RemotePay boundary, security, observability, environments and operational constraints.
3. **App Flow:** roles, routes/screens, deal-room journeys, counterparty/mandate onboarding, evidence/document actions, commission-chain steps, payment states and error/permission paths.
4. **UI Design Guide:** brand direction, design tokens, colours, typography, spacing, responsive rules, reusable components, accessibility and screen-level guidance.
5. **Backend Schema:** product-owned entities/tables, columns/types, keys, relationships, indexes, permissions, tenant boundaries, deal states, commission-chain records, evidence references and migration ownership.
6. **Implementation Plan:** sequenced phases, dependencies, extraction tasks, test strategy, acceptance criteria, rollback/recovery considerations and release gates.

## Mandatory build sequence

1. Confirm product purpose, target professional users, initial trade focus, scope and measurable outcomes in the PRD.
2. Approve the independent product architecture, shared-service contracts, RemotePay boundary and security decisions in the TRD.
3. Map roles, screens and end-to-end deal-room journeys in the App Flow.
4. Define the UI system and screen behaviour in the UI Design Guide.
5. Approve product-owned schema, data permissions and migration strategy in the Backend Schema.
6. Build a dependency-ordered implementation plan, including safe separation from C6 SaaS Core.
7. Reconcile all six documents with the existing repository and C6 integration contracts before coding.
8. Implement in small, reviewable changes; test each layer and preserve existing work.
9. Verify identity, mandate, evidence, deal lifecycle and payment integrations with real contract evidence.
10. Release only through an approved deployment process and evidence-based smoke tests.

## Safety and engineering rules

- Keep Commodity Connect and Diesel Connect separate in source, business logic, data ownership and release lifecycle.
- Do not move or delete existing C6 Core modules blindly. Classify product logic versus generic platform mechanisms and preserve history/evidence.
- Preserve unrelated modified/untracked files and backups. Never use destructive cleanup or broad staging.
- Keep RemotePay/provider secrets server-side. The browser must never call RemotePay directly.
- A product capability token is not a substitute for authenticated user identity and authorization.
- A selected role, uploaded document or UI badge is not proof of a verified counterparty, mandate, KYC result or legal enforceability.
- Do not claim escrow custody, payout execution, payment success or completed trade without authoritative evidence.
- Keep demo, test, sandbox and production states explicitly distinct.
- Do not deploy, restart production services, apply production migrations or change DNS without explicit authorization.
- Update the relevant documents when an approved requirement or architecture decision changes.

## Definition of ready

A feature is ready to enter implementation only when its product behaviour, technical boundary, user flow, UI expectations, data/permission impact, dependencies and acceptance tests are documented or explicitly marked not applicable with a reason.

A product is not **VERIFIED** or **LIVE** merely because it builds. Require passing tests, configured dependencies, authenticated end-to-end verification and production smoke-test evidence.
