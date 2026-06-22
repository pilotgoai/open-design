# PilotGo is a practical Design System

PilotGo is a reusable Open Design design-system package for a practical workshop assistant serving independent car repair shops in Poland.

Use this package when generating PilotGo product UI, marketing pages, decks, preview cards, onboarding screens, registration flows, or operational dashboards. Start with `DESIGN.md`, then load `colors_and_type.css`, inspect the focused `preview/` cards, and use `ui_kits/app/` when you need an applied product surface.

## Product Overview

PilotGo helps workshops keep phone calls, bookings, notes, customer agreements, estimates, vehicle context, parts details, and daily admin work under control. The source strategy positions it as an assistant for real workshop life rather than another CRM or abstract management system.

The primary surfaces evidenced by the source files are:

- Public website and conversion pages with hero, CTA, feature, comparison, FAQ, testimonial, footer, and registration modules.
- Registration/contact flows with phone validation, modal/page display modes, loading state, and toast feedback.
- Product-like application shell patterns with a sidebar, centered form/workspace window, and shadcn UI primitives.
- Operational workshop concepts: call queue, appointment calendar, notes/transcripts, estimates, customer/vehicle context, and after-hours handling.

Core capabilities to reflect in generated work:

- Capturing phone conversations and turning them into useful notes.
- Recognizing booking, change, cancellation, price, direction, and missing-information flows.
- Keeping customer and vehicle context visible.
- Syncing appointment work with calendar habits.
- Making agreements and estimates easier to recover later.

Public-facing copy should avoid saying "AI" unless the user explicitly asks for an internal or technical version. Describe the concrete workshop value instead.

## Source References

- Setup and intake contract: `context/source-context.md`
- Brand strategy source: `assets_brand-strategy.md`
- Skill source: `assets_SKILL.md`
- Figma parse summary: `context/figma/brand-strategy-1.md`
- Local source folder evidence: `context/local-code/pilotgo-www.md`
- Captured local source snapshots: `context/local-code/pilotgo-www/files/`
- Preserved source examples: `source_examples/`
- Preserved logo/favicon assets: `assets/`
- Provenance notes: `provenance.md`

No GitHub repositories were linked. The linked local source folder was `/Users/aml/PilotGo/pilotgo-www`.

## Package Contents

- `DESIGN.md` - canonical rules for context, color, type, spacing, layout, components, motion, voice, and anti-patterns.
- `colors_and_type.css` - reusable CSS tokens, IBM Plex font import, component utility classes, semantic colors, spacing, radius, and shadows.
- `README.md` - this package guide.
- `SKILL.md` - agent-usable skill entry for future PilotGo design work.
- `provenance.md` - evidence intake and preserved-asset notes.
- `assets/` - copied PilotGo favicon and logo assets from the local source snapshots.
- `preview/` - focused review cards for brand assets, color, typography, spacing, and components.
- `source_examples/` - copied high-signal source components from the captured PilotGo website codebase.
- `ui_kits/app/` - runnable React/Babel interface kit that composes modular workshop-assistant UI components.

## Preserved Assets, Fonts, And Build Artifacts

- `assets/favicon.png`
- `assets/logo-pilotgo.png`
- `assets/logo-pilotgo.webp`
- `assets/logo-pilotgo-2.webp`

The local intake did not capture any `context/.../files/build/...` runtime asset path, so no root `build/` directory was created. If future intake captures installer icons, tray icons, app icons, or build/resource wordmarks, preserve representative files under root `build/` with their original filenames and path intent.

No local font binaries were captured. `colors_and_type.css` imports IBM Plex Sans and IBM Plex Mono from Google Fonts because the captured Tailwind config specifies those families but does not provide local font files.

## Preview Manifest

- `preview/brand-assets.html` - inspect preserved real assets from `assets/`, including favicon and PilotGo logo variants; demonstrates source-backed brand files and black/yellow asset framing.
- `preview/colors-primary.html` - inspect the core white/black/yellow/violet palette, neutral ramp, and OKLCH-backed semantic token roles from `DESIGN.md` and `colors_and_type.css`.
- `preview/colors-theme-light.html` - inspect the light application theme with call queue, booking, and estimate modules; demonstrates white work surfaces, yellow active state, neutral borders, and dense operational UI.
- `preview/colors-theme-dark.html` - inspect the dark workshop command theme; demonstrates black panels, yellow action/selection, muted gray metadata, and small violet digital accent use.
- `preview/typography-specimens.html` - inspect IBM Plex Sans and IBM Plex Mono hierarchy; demonstrates display, heading, body, labels, numerics, and workshop-specific copy.
- `preview/spacing-tokens.html` - inspect the spacing scale and modular grid behavior used for public sections and dense app shells.
- `preview/spacing-radius.html` - inspect radius rules for brand blocks, app cards, forms, badges, and windows; demonstrates the square-first PilotGo shape language.
- `preview/spacing-shadows.html` - inspect shadow depth and border usage for app windows, cards, and active panels.
- `preview/components-buttons.html` - inspect source-backed CTA, dark CTA, secondary, icon, and loading button states based on `CTAButton.tsx`, `CTAButtonBlack.tsx`, and shadcn button patterns.
- `preview/components-inputs.html` - inspect phone input, validation, segmented status tabs, field rows, and form actions based on `ContactForm.tsx`, `MultiStepForm.tsx`, and shadcn form primitives.

Keep this manifest synchronized whenever preview files are added, renamed, or removed.

## Review Workflow

1. Open each file listed in `## Preview Manifest`.
2. Confirm `preview/brand-assets.html` visibly loads real preserved files from `assets/`.
3. Confirm colors, type, spacing, radius, shadows, buttons, and inputs match `DESIGN.md`.
4. Open `ui_kits/app/index.html` and verify the modular components compose into a product-like PilotGo surface.
5. Inspect `source_examples/` when a generated surface needs closer parity with original source components.

## Reuse Workflow

1. Read `DESIGN.md` for the canonical brand and product rules.
2. Load `colors_and_type.css` into the first stylesheet of the generated artifact.
3. Inspect `preview/` for the relevant surface: color, type, spacing, assets, buttons, inputs, or product UI.
4. Use real assets from `assets/` rather than redrawing the PilotGo mark.
5. Inspect `source_examples/` when you need original implementation patterns from the PilotGo site.
6. For product-like UI, start from `ui_kits/app/` and adapt the modular components.
7. Run a final copy pass that removes public-facing "AI" language and grounds copy in calls, bookings, notes, transcripts, estimates, parts, and workshop time.

## Implementation Notes

The captured source stack is Vite, React 18, TypeScript, shadcn UI, Radix UI, Tailwind CSS, lucide-react, Framer Motion, React Hook Form, Zod, TanStack Query, and Recharts. The design system does not require those libraries for static previews, but generated product work should preserve their interaction expectations: accessible focus rings, explicit loading states, dialog/accordion state motion, keyboard-friendly controls, and responsive layouts.

## Provenance

Formalized by Open Design from candidate 358cc3f8-df55-4d75-9c92-2a0aaa7f6cd7.
