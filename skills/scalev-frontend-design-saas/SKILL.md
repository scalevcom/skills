---
name: scalev-frontend-design-saas
description: Design SaaS dashboards, settings, billing, and account flows. Use for navigation, data tables, filters, forms, command palettes, and responsive product interfaces.
---

# SaaS interface design

Start with the task people repeat. Keep navigation stable, align related fields, and make rows easy to scan. Use a neutral palette and reserve the brand accent for interactive elements, selection, and focus. Follow existing components where they already solve the task.

## Starting values

```
Brand Accent:    #5E6AD2 (indigo) - replace with product brand
Neutrals:        #FFFFFF → #F8FAFC → #F1F5F9 → #E2E8F0 → #94A3B8 → #475569 → #0F172A
Text:            #0F172A (primary) / #475569 (muted) / #94A3B8 (subtle)
Border:          #E2E8F0 (default) / #CBD5E1 (strong)
Font Sans:       "Inter", "Geist", system-ui
Font Mono:       "JetBrains Mono", "Geist Mono", ui-monospace
Base Spacing:    4px (scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64)
Border Radius:   Buttons/inputs = 6-8px, Cards = 8-12px, Modals = 12-16px
Shadow:          Tight, low-spread, single-direction
Density:         Compact-to-comfortable; row heights 36-44px, button heights 32-36px
```

## Guides

Use the existing brand and project conventions first. Load only the guides needed for the current task.

- [Brand, color, typography, spacing, corners, and elevation](references/foundation.md)
- [Motion, layout, dark mode, accessibility, and decoration](references/interaction.md)
- [Component choices, file layout, and CSS custom properties](references/tokens.md)
- [Visual analysis of existing designs](references/analysis.md)
- [Navigation, data tables, filters, overlays, onboarding, and billing](references/modules.md)
- [Component code examples](references/components.md)
- [Pre-release design review](references/review.md)

## Attribution

[NOTICE.md](references/NOTICE.md) · [UPSTREAM-LICENSE.txt](references/UPSTREAM-LICENSE.txt)
