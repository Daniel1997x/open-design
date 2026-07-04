# Color Palette — D&AD Next Awards Design System

A bold, high-contrast editorial poster system codified as **"prestige punk"**: Swiss
precision colliding with DIY chaos. Strict yellow + black on paper, ultra-condensed
display type at monumental scale, halftone/scanline texture, hand-drawn energy, and the
D&AD hexagonal logo.

- **System id:** `user:color-palette`
- **Source:** `designmd://color-palette` (poster grid + pasted DESIGN.md)
- **Category:** Brands · **Surface:** web

## Product context

This design system is the visual language of the **D&AD Next Awards** — a creative-industry
awards platform whose eight-poster campaign (DISRUPT, Starburst, LEADS TO GREATNESS, HATE,
TICK TOCK FOLLOW, NEVERMIND, Next Director Award, Music Video) pairs the prestige of an
established award with the raw energy of emerging talent. As a reusable package it **provides**
the color roles, condensed type scale, poster/badge/logo components, texture primitives, and an
applied UI kit needed to build on that identity. Its primary surfaces are print-native posters
and their web translations — landing pages, entry consoles, and launch moments — and it is
**designed** to feel both authoritative and rebellious. Use it as a brand tool for awards,
editorial posters, and statement pages aimed at a creative audience.

Primary evidence: the poster grid in `assets/61e2336d2cbb5090c10f1c09dddda320.jpg` and the
full source spec in `context/input-DESIGN.md`.

## Package contents

| Path | What it is |
| --- | --- |
| `DESIGN.md` | Canonical source of truth — color roles, type, layout, components, motion, anti-patterns, ethos. |
| `brand.json` | Structured tokens: 7 normalized color roles + extended palette, typography, voice, imagery, layout. |
| `guide.md` | One-page brand guide. |
| `colors_and_type.css` | Reusable token sheet (`:root` custom properties) + primitive component classes; light + dark. |
| `preview/` | Focused, reviewable HTML cards (see Preview Manifest). |
| `ui_kits/app/` | Applied interface kit that composes the system into a product surface. |
| `system/` | Ant-Design token engine output — `seed.json`, `tokens.*.json`, `variables.css`, `theme.json`, `kit.html`, `kit.dark.html`, `index.html`, `artifacts/*`. |
| `assets/` | Preserved brand evidence (the source poster grid). |
| `build/` | Runtime-facing copies of preserved brand assets. |
| `context/` | Source provenance — `input-DESIGN.md`, `source-context.md`. |

## Preview Manifest

Small, focused review cards under `preview/`:

- `preview/colors-primary.html` — the 7 normalized roles + extended palette swatches with hex/oklch.
- `preview/colors-pairings.html` — the four mandatory field pairings (yellow/black/paper/inverted).
- `preview/typography-specimens.html` — the Titan→Caption scale with real display, body, mono, expressive faces.
- `preview/spacing-tokens.html` — the 8px baseline spacing ramp and safe-margin rules.
- `preview/radius-tokens.html` — sharp-vs-8px radius policy across posters and UI controls.
- `preview/components-buttons.html` — buttons, badges, hex logo, and CTA states.
- `preview/brand-assets.html` — the preserved poster grid and logo mark.

## Reuse Workflow

1. **Read `DESIGN.md`** for the visual rules and the eight "Next" principles.
2. **Import `colors_and_type.css`** and build with the `--bg / --surface / --fg / --muted /
   --border / --accent / --accent-secondary` roles and the `.cp-*` primitives.
3. **Keep the palette strict:** yellow + black + paper. Gold is a secondary tint; state
   colors (success/warning/error) come from the token engine and stay rare.
4. **Honor the posture:** one field color per surface, sharp edges on posters/badges/logo,
   monumental condensed type, at least one hand-drawn element, motion gated behind
   `prefers-reduced-motion`.
5. For Ant-Design apps, load `system/theme.json` / `system/variables.css`; re-theme from
   `system/seed.json`.

See `SKILL.md` for agent-facing usage.

## Provenance

Formalized by Open Design from candidate 0f8def56-a7ba-48a4-b8ac-53a372b9ac52.
