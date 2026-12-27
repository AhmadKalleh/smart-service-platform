---
name: frontend-visual-qa
description: Use after implementing or modifying a frontend screen, particularly dashboards, maps, passenger/driver flows, Arabic forms, animation, or 3D scenes.
---

# Frontend Visual QA

1. Start the frontend and required API/mock services using the documented local workflow.
2. Use Playwright when available to inspect the actual rendered page; do not infer visual quality from source code alone.
3. Capture at least one desktop and one mobile viewport. Include realistic Arabic sample data and important states.
4. Inspect typography (Cairo), RTL direction, alignment, spacing, contrast, content hierarchy, responsive behavior, empty/loading/error/success states, and interactive controls.
5. For maps, verify control placement and map readability in RTL. For 3D, verify loading, fallback, reduced motion, and no blocking interaction.
6. Check console errors, failed network requests, layout overflow, and major performance regressions.
7. Fix visual defects and recapture screenshots. Summarize what was tested and what remains unverified.
8. Never claim screenshots, browser execution, or visual verification if the browser tool was not actually run.
