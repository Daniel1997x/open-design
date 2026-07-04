---
name: color-palette
description: Apply the D&AD Next Awards "prestige punk" design system — strict yellow/black/paper palette, ultra-condensed monumental display type, halftone texture, hand-drawn energy, and the D&AD hex logo. Use when building bold, high-contrast editorial posters, awards campaigns, launch moments, or statement landing pages that must feel both prestigious and rebellious.
user-invocable: true
---

# Color Palette — D&AD Next Awards

## What's inside

A complete, reusable brand package: `DESIGN.md` (rules), `brand.json` (structured tokens),
`colors_and_type.css` (custom properties + `.cp-*` primitives), `preview/*` (review cards),
`ui_kits/app/` (applied interface), the `system/` Ant-Design token engine, and preserved
brand evidence in `assets/` and `build/`.

## Source context

Extracted from the D&AD Next Awards eight-poster campaign (`designmd://color-palette`).
Every color literal and type rule is measured from `context/input-DESIGN.md` and the poster
grid `assets/61e2336d2cbb5090c10f1c09dddda320.jpg`. The system is "prestige punk" — Swiss
International Style discipline colliding with punk-zine DIY chaos.

## When to use this skill

- Awards, creative-industry campaigns, and calls for entries.
- Editorial or protest-style posters where **type is the image**.
- High-contrast launch moments and statement landing pages for a creative audience.
- Any brief that needs to read as *both* authoritative and rebellious.

Do **not** use it for calm, minimal, corporate, or pastel work — the system is deliberately loud.

## How to use

1. Read `DESIGN.md` — color pairings, Titan→Caption type scale, component specs, motion, anti-patterns.
2. Import `colors_and_type.css`; compose with the 7 role tokens and `.cp-headline`, `.cp-badge`,
   `.cp-btn`, `.cp-hex`, `.cp-halftone`, `.cp-scanlines` primitives.
3. Reference `brand.json` for machine-readable tokens (roles, oklch, typography, voice, imagery).
4. Browse `preview/*.html` for color, type, spacing, radius, component, and asset specimens.
5. Study `ui_kits/app/index.html` for an applied product surface, and `system/artifacts/*` for
   full landing/deck/poster/email examples.
6. For Ant-Design apps, apply `system/theme.json` (or `system/variables.css`); re-theme via `system/seed.json`.

## Design system highlights

- **Palette:** Paper White `#f5f5f0`, Surface `#ebebe6`, DAD Black `#000000`, Newsprint Grey
  `#e8e6e1`, Border `#d3d3ce`, DAD Yellow `#ffd700`, DAD Gold `#e5b800`. Yellow is high-signal —
  headlines and highlights only, never body text.
- **Type:** Helvetica Neue Condensed Black (display, web-sub Bebas Neue) + Helvetica Neue (body)
  + Space Mono (data) + Permanent Marker (expressive). Extreme 20:1 scale contrast.
- **Posture:** one field color per surface, sharp edges, edge bleed, hard offset shadows, and at
  least one hand-drawn element per composition.
- **CTA:** "Are You Next?" — the campaign's unifying question.
