# عاليمين (Smart Service Taxi) — Claude Project Rules

## Project identity
Build **عاليمين** (working title: Smart Service Taxi / عدّاد السرفيس الذكي), a software-and-hardware smart mobility platform for public-service vehicles in Syria. A passenger presents a card when boarding and again when alighting. The vehicle device reads the card and communicates events; the central backend is the source of truth for trip state, fare policy, and wallet balance.

The original product plan is the source for product requirements, hardware responsibilities, and the six product stages. The current technical blueprint is authoritative for the software stack. If the original HTML plan mentions Laravel, Blade, or Reverb, treat those as superseded technical choices, not current requirements.

## Current approved stack
- Backend: **ASP.NET Core Web API 10, C#**.
- Backend design: **Clean / Onion Architecture inside a Modular Monolith**.
- Backend projects: `SmartService.Api`, `SmartService.Application`, `SmartService.Domain`, `SmartService.Infrastructure`.
- ORM: **Entity Framework Core 10** with the Npgsql provider.
- Database: **PostgreSQL**; enable **PostGIS** when location/map features enter scope. Use NetTopologySuite for spatial types in .NET.
- Frontend: separate **React + TypeScript + Vite** application.
- Frontend structure: **Feature-Based Architecture**.
- Realtime: **ASP.NET Core SignalR**. Add Redis backplane only when multi-instance realtime requires it.
- API contract: REST + OpenAPI. Generate or validate frontend API types from the contract where practical.
- Source control: one **private GitHub monorepo** for backend, frontend, docs, and shared API contracts. Firmware may remain in a separate hardware repository.
- Development/test environment: Docker Compose. CI: GitHub Actions.
- Competition payment: Demo/Sandbox provider only. No real money or live provider until a separately approved regulatory/commercial phase.

## Architecture boundaries
- `Domain`: business entities, value objects, invariants, domain rules/events. Must not depend on EF Core, HTTP, Infrastructure, or UI.
- `Application`: use cases, request/response models, validation, and abstractions for external capabilities. Orchestrates use cases; does not contain database-specific code.
- `Infrastructure`: EF Core DbContext/configurations/migrations, persistence implementations, cryptographic/device adapters, and external adapters.
- `Api`: thin HTTP endpoints/controllers, authentication/authorization wiring, middleware, OpenAPI, SignalR hubs, and composition root.
- Dependency direction: Domain is independent; Application depends on Domain; Infrastructure implements Application abstractions; API is the entry point and composition root.
- Logical modules include Identity & Access, Cards, Wallets, Ledger, Trips, Fare Policies, Devices, Routes & Stops, Vehicles, Settlements, and Reporting. Keep them as logical modules, not separate deployables.

## Avoid over-engineering
- Do not introduce microservices, Kubernetes, service mesh, Kafka, RabbitMQ, MediatR, CQRS, generic repositories, or a new state-management library by default.
- Do not create an interface for every class. Introduce abstractions at genuine external boundaries or where testing/replacement requires them.
- Use EF Core directly where it is sufficient; do not wrap it in a generic repository without a concrete reason.
- Prefer a small vertical slice with working behavior and tests over empty layers or speculative frameworks.
- Explain the reason, cost, and alternative before adding any dependency or architectural pattern.

## Financial invariants — critical
- The ledger is the financial source of truth. A cached/aggregated wallet balance is only a projection and must reconcile with ledger entries.
- Use balanced double-entry accounting. Transactions must balance per currency/scale.
- Store money as integer minor units with an explicit currency scale; never use floating-point types for money.
- Ledger entries are append-only. Correct mistakes with reversal/adjustment entries, never silent mutation of history.
- Use database transactions, unique constraints, and appropriate concurrency control for money-moving operations.
- Enforce idempotency for device events and payment callbacks. Replays/retries must not create a second debit or credit.
- Reconcile trips, events, wallets, and ledger entries. Add tests for concurrent attempts and duplicate delivery.
- Any financial, wallet, fare, settlement, or payment change requires human review before merge.

## Device contract and security
- The device is an untrusted edge client, not the authority for wallet balance or final fare.
- Device event endpoint is versioned, initially `POST /api/v1/device/events`.
- Use a per-device secret and HMAC-SHA256 signature over the raw request body; validate before processing.
- Each event has a stable device-generated `event_id`; enforce uniqueness on `(device_id, event_id)`.
- Track monotonic `seq` values to detect gaps/replay; record and reconcile gaps rather than silently dropping data.
- Record both device event time and server receipt time. Treat device clock as untrusted.
- Return an independent result for each event in a batch; one bad event should not silently discard the entire batch.
- Stage 2 introduces secure card validation such as NTAG 424 DNA SUN/CMAC, PN532, key derivation/rotation/revocation, and denylist versions. UID-only is not secure anti-cloning and must never be represented as secure.
- Offline mode is bounded-risk: durable local queue, versioned denylist, fare cap, limited negative balance policy, subsequent ride restrictions, and reconciliation after reconnect.

## Product stages (preserve the original plan)
- Stage 0: field validation and decision lock — official fare source, user/operator interviews, hardware/card availability, regulatory/payment questions, ADRs.
- Stage 1: complete MVP loop — top-up, tap-in/tap-out, server fare, balanced ledger, live operations dashboard, device API, basic HMAC, simulator, automated tests.
- Stage 2: resilience/offline/security — durable queue, batch sync, `seq`, denylist, secure-card SUN validation, replay defense, reconciliation, audit trail.
- Stage 3: location and passenger experience — GPS batches, PostGIS, live map/ETA, geographic fare/route closure, passenger PWA, driver view, passenger-count validation.
- Stage 4: operation and analytics — agent top-up limits/fees/settlement, driver/owner settlements, regulator dashboard, anomaly rules, RBAC/audit, backups/restore, and only later a licensed payment-provider adapter if approved.
- Stage 5: measured field pilot — 3–5 vehicles over four weeks, monitoring/metrics, support, operating guides, cost reduction, final evidence/report.

## Frontend visual identity — non-negotiable product requirements
- All user-facing product UI is **Arabic only**, with correct RTL layout and Arabic interaction copy. Do not mix English labels into user-facing screens unless a proper Arabic term is unavailable; technical identifiers may remain English in code/docs.
- Product UI font is **Cairo**. Bundle/self-host local WOFF2 files; do not depend on a runtime Google Fonts network request. The PDF report may use a fallback font if Cairo is unavailable in the generation environment; that does not change the product font decision.
- Design direction: **Premium Smart Mobility** — distinctive, high-end, transport-tech identity, not a generic admin/dashboard template.
- Product name (user-facing): **عاليمين**. Logo files and usage notes live in the Claude project library under `brand-logo/`; they are not in this repository yet.
- Palette tokens (chosen 2026-12-27, replaces petrol/turquoise): yellow `#FFC917`, charcoal `#25272B`, grey `#E4E5E6`, white `#FFFFFF`, coral `#D46B56` for critical states only. Text on yellow is charcoal; never use yellow for text or thin icons on white or grey (contrast too low).
- Use visual hierarchy, meaningful custom SVG/graphics, excellent Arabic typography, intentional whitespace, and responsive layouts. Do not repeat KPI cards everywhere or add decoration without purpose.
- 3D: Three.js + React Three Fiber selectively for a hero/product showcase and meaningful explainer scenes. Motion: Motion for React for purposeful transitions and micro-interactions. Maps: MapLibre GL JS for fleet/routes/geospatial views.
- Do not put heavy 3D on every operational screen. Lazy-load it, provide low-end/no-WebGL alternatives, optimize assets, and respect `prefers-reduced-motion`.
- Accessibility is required: keyboard support, readable contrast, focus states, semantic labels, responsive behavior, and clear states (loading/empty/error/success).
- Every major UI change requires browser-based visual QA at desktop and mobile sizes, ideally with Playwright screenshots.

## Frontend engineering rules
- Use TanStack Query for server state, React local state for local interactions, and introduce Zustand only if shared client state genuinely needs it. Do not add Redux by default.
- Use React Router, TypeScript strict mode, Tailwind design tokens, and React Hook Form + Zod where complex form validation warrants them.
- Keep API calls behind a typed API client and feature hooks; do not scatter `fetch` calls through components.
- Organize by features (authentication, cards, wallets, trips, devices, routes, dashboard, settlements) with shared primitives under `shared/`.
- Keep domain/business rules on the backend, not in frontend components.

## GitHub and delivery workflow
- Private GitHub monorepo named `smart-service-platform`; default branch `main`.
- Use GitHub Flow only; no `develop` branch initially.
- Branch names: `feature/*`, `fix/*`, `docs/*`, `chore/*`.
- Use Issues with acceptance criteria, GitHub Projects Kanban (Backlog → Ready → In Progress → In Review → Done), Pull Requests, and Conventional Commits (`feat(scope):`, `fix(scope):`, `test(scope):`, `docs(scope):`, etc.).
- Prefer Squash and Merge. Do not work directly on `main` as a team rule.
- GitHub Free private repositories do not include the same branch-protection/ruleset enforcement as paid plans; do not claim a required-review rule is technically enforced. Follow a human review process and re-check plan terms when implementation begins.
- CI begins early: backend restore/build/unit tests/integration tests; frontend npm ci/lint/typecheck/tests/build. Keep permissions minimal and costs bounded. Add Docker image build checks after Dockerfiles stabilize.

## Docker and CI/CD
- Use Docker Compose to standardize local development/tests: API, React/Vite dev service, PostgreSQL/PostGIS, optional Redis.
- Use multi-stage Dockerfiles, small runtime images, non-root runtime where practical, health checks, named data volumes, `.env.example`, and `.dockerignore`.
- Never commit secrets, real device keys, production data, or credentials. Do not bake secrets into Docker images.
- CI runs on PR and main pushes. Keep GitHub Actions permissions least-privilege (`contents: read` where possible), use dependency caching, short artifact retention, Dependabot, and spend budgets.
- CD may build/tag artifacts and Docker images before hosting exists. Actual external production deployment and provider selection are deliberately deferred to the final project stage.

## Claude operating protocol
For every issue: (1) read relevant docs and code, (2) analyze without editing, (3) propose a small plan listing files, risks, and tests, (4) wait for human approval for significant work, (5) implement one vertical slice, (6) run tests/lint/build, (7) inspect `git diff`, (8) update docs/ADR, (9) prepare PR. Never merge, deploy, execute live payments, mutate real balances, or access production data without explicit human authorization.

## Source precedence
1. User-approved decisions in this file and the latest technical blueprint.
2. ADRs in `docs/adr/`.
3. Original product plan for requirements, hardware, and stage deliverables.
4. General assumptions only when clearly labeled and approved before implementation.
