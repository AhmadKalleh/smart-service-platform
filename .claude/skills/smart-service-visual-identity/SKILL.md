---
name: smart-service-visual-identity
description: Mandatory for creating or significantly changing any عاليمين (Smart Service Taxi) page, component, navigation, chart, map shell, marketing/competition showcase, or design system token.
---

# Premium Smart Mobility Visual Identity

1. Begin with a short design brief: user, task, content hierarchy, primary action, data states, responsive constraints, and accessibility requirements.
2. All user-facing text must be Arabic. Use true RTL layout, not only a top-level `direction: rtl` patch.
3. Use Cairo as the product font. Self-host/bundle local WOFF2 assets; do not make runtime rendering depend on external Google Fonts.
4. Use the approved palette: yellow `#FFC917`, charcoal `#25272B`, grey `#E4E5E6`, white `#FFFFFF`, coral `#D46B56` for critical states only. Text on yellow is charcoal; never use yellow for text or thin icons on white or grey.
5. Design for a distinctive Premium Smart Mobility product. Do not use generic admin templates, repetitive KPI-card grids, arbitrary gradients, or decoration without meaning.
6. Establish visual hierarchy, Arabic typography, spacing, icon consistency, custom route/vehicle/card graphics, empty/loading/error/success states, and mobile layouts.
7. Use Three.js/React Three Fiber selectively for a meaningful 3D showcase; use Motion for React for purposeful transitions; use MapLibre for real geospatial interaction. Do not add heavy 3D to every operational page.
8. Lazy-load heavy scenes and assets, support reduced motion, and provide simplified fallbacks for low-end devices/no WebGL.
9. Ensure controls, forms, tables, dialogs, maps, and icons work correctly in RTL and keyboard navigation.
10. After implementation, run the page and perform visual QA at desktop and mobile sizes before declaring it complete.
