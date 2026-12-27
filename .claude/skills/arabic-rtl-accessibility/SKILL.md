---
name: arabic-rtl-accessibility
description: Use when checking Arabic copy, RTL behavior, typography, forms, tables, navigation, maps, keyboard access, responsive behavior, or accessibility in the product UI.
---

# Arabic RTL and Accessibility Audit

1. Verify that all end-user copy is Arabic and does not contain accidental mixed-direction punctuation or broken numerals.
2. Verify `dir="rtl"` and semantic direction at app/layout/component level. Check flex/grid ordering, icons, arrows, breadcrumbs, menus, drawers, and alignment.
3. Check Cairo font loading, weights, fallback chain, line-height, wrapping, Arabic numerals policy, and text clipping.
4. Verify form labels, validation messages, required indicators, focus order, keyboard navigation, dialogs, tooltips, and screen-reader labels.
5. Check color contrast and visible focus states. Status must not be conveyed by color alone.
6. Test mobile and desktop widths; tables/maps must remain usable without horizontal overflow that hides critical actions.
7. Respect `prefers-reduced-motion`; do not make motion necessary to understand a state change.
8. Report findings with severity, affected component, reproduction steps, and a suggested fix. Do not claim full WCAG compliance without a real audit.
