---
name: pilotgo-practical-design-system
description: Use this skill to generate PilotGo-branded Open Design artifacts, product UI, previews, decks, marketing pages, onboarding flows, and workshop-assistant interfaces grounded in the captured PilotGo source package.
user-invocable: true
---

# PilotGo Practical Design System

This reusable Claude Design skill package includes the required sections: What's inside, Source context, When to use, How to use, and Design System Highlights grounded in source evidence.

## What's inside

This workspace is a reusable Claude Design-style Open Design design-system package for PilotGo, grounded in the captured brand strategy and local `pilotgo-www` source snapshots.

Read these files before generating:

- `README.md` for package contents, source references, preview manifest, and reuse workflow.
- `DESIGN.md` for canonical product context, visual rules, color, type, spacing, layout, components, motion, voice, and anti-patterns.
- `colors_and_type.css` for reusable tokens, IBM Plex font loading, semantic colors, spacing, radius, shadows, and utility classes.
- `preview/` for focused review cards that show the tokens and component rules in context.
- `assets/` for preserved PilotGo logo/favicon files.
- `build/` when future intake captures runtime build icons or installer assets; this package has no root `build/` because no `context/.../files/build/...` evidence was present.
- `fonts/` when future intake captures local font binaries; this package imports IBM Plex from Google Fonts because no font files were captured.
- `source_examples/` for high-signal original source-backed components copied from the local PilotGo website snapshots.
- `ui_kits/app/` for a runnable applied interface kit with modular React/Babel components.
- `provenance.md` for intake and preserved-asset notes.

## Source context

The source evidence comes from these concrete files and should be cited over memory or invention:

- `context/source-context.md`
- `assets_brand-strategy.md`
- `assets_SKILL.md`
- `context/figma/brand-strategy-1.md`
- `context/local-code/pilotgo-www.md`
- `context/local-code/pilotgo-www/files/`

The linked local source folder was `/Users/aml/PilotGo/pilotgo-www`. No GitHub repositories were linked.

## When to use

Use it for:

- PilotGo public website sections, landing pages, and conversion flows.
- Workshop-assistant product UI, dashboards, call queues, appointment surfaces, notes/transcript screens, and estimate/customer-context panels.
- PilotGo slide decks, sales collateral, social previews, product mockups, and internal review artifacts.
- Any future Open Design artifact that needs to match PilotGo colors, typography, voice, and component behavior.

Do not use it to create generic SaaS visuals or unrelated automotive brands.

## How to use

1. Read `README.md` and `DESIGN.md`.
2. Load `colors_and_type.css` into the generated HTML or prototype.
3. Use the black/white/signal-yellow system, IBM Plex Sans, IBM Plex Mono labels, sharp modular blocks, and dense operational UI.
4. Use real assets from `assets/` when showing logos or icons.
5. Inspect `preview/brand-assets.html`, `preview/colors-primary.html`, `preview/typography-specimens.html`, and the relevant component preview before composing a new surface.
6. Check `assets/` for real logos and favicon files; check `build/` and `fonts/` too in future package revisions when those folders exist.
7. For app-like work, start from `ui_kits/app/index.html` and its files under `ui_kits/app/components/`.
8. Pull implementation ideas from `source_examples/` when matching source-backed patterns such as CTA buttons, comparison tables, feature cards, app shell, and sidebar behavior.
9. Before finishing public-facing work, remove "AI", "sztuczna inteligencja", "agent AI", and equivalent wording unless the user explicitly requested a technical/internal version.

## Design System Highlights

- Product stance from `assets_brand-strategy.md`: practical workshop assistant, not another CRM.
- Brand idea from `assets_brand-strategy.md`: `Rozumie telefony. Zna warsztat.`
- Palette from brand strategy and source code: white, black, signal yellow `#FACC15`; violet `#7A5AF8` only as a small digital accent.
- Typography from `tailwind.config.ts`: IBM Plex Sans for display/body, IBM Plex Mono for labels, counters, and technical metadata.
- Layout from source components: modular grid, sharp rectangular fields, high contrast, visible alignment, and a source-backed `1440px` public container.
- Components from source examples: yellow CTAs with arrow affordance, black comparison surfaces, yellow active outlines, practical forms, dense sidebars, operational cards.
- Motion from source Tailwind config: restrained 150-200ms state transitions; use repeated CTA pulse only for one deliberate conversion moment.
- Voice from brand strategy: direct, Polish/workshop-native when appropriate, focused on calls, bookings, notes, transcripts, estimates, parts, and saved admin time.
