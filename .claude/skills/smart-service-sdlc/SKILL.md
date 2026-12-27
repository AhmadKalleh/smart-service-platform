---
name: smart-service-sdlc
description: Use when turning a عاليمين (Smart Service Taxi) requirement or GitHub issue into an implementation plan, defining acceptance criteria, choosing the next SDLC step, or reviewing whether a phase is ready to exit.
---

# Smart Service SDLC Planning

1. Read the root `CLAUDE.md`, the relevant product-stage material, the issue, and related ADRs before proposing work.
2. Identify the user/problem, current product stage (0–5), affected actors, scope, out-of-scope items, dependencies, and hardware/API coordination needs.
3. Convert the request into small verifiable acceptance criteria. Separate must-have from later-stage enhancements.
4. Propose a vertical slice that can be built, tested, and demonstrated end-to-end. Avoid speculative infrastructure and empty abstractions.
5. List expected files/modules, data/API changes, security/privacy risks, migration impact, tests, and Definition of Done.
6. State unknowns explicitly. Do not invent business rules, fare values, regulatory approval, or device behavior.
7. Do not edit files until the user approves the plan when the work changes architecture, money, security, data model, or a wide UI surface.
8. Preserve the staged roadmap; do not pull hosting/deployment into earlier phases.
