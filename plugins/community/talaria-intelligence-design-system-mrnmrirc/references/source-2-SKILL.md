---
name: talaria-intelligence-design-system
description: Design system for Talaria Intelligence — clinical-trial outcome intelligence. Warm-paper/cool-ink foundation, a semantic five-mode failure taxonomy, Newsreader/Outfit/JetBrains Mono, and mono-first numerals. Use when building any Talaria surface, or when a brief calls for clinical, evidence-led, data-dense design.
user-invocable: true
---

# Talaria Intelligence — Design System

## What is inside

- `DESIGN.md` — canonical source of truth: palette, typography, layout, motion, anti-patterns, accessibility.
- `colors_and_type.css` — reusable tokens; binds three **real** preserved woff2 fonts.
- `brand.json` — structured record: `colors`, `colorGroups`, `signature`, `typography`, `voice`, `layout`, `provenance`.
- `fonts/` — real variable woff2 files (Newsreader, Outfit, JetBrains Mono).
- `logos/talaria-mark.svg` — the real mark, lifted from source (geometry unmodified; `xmlns` added for standalone validity).
- `preview/` — eight focused review cards.
- `ui_kits/app/` — runnable React kit modelling source-backed modules.
- `assets/` — the three original captured source pages.

## Source context

Measured from `assets/talaria-overview.html`, `talaria-showcase.html` and
`talaria-waitlist.html` — their `:root` block, `@font-face` rules and component
CSS. The earlier programmatic pass emitted Ant Design defaults (`#1677ff`,
Inter, 8px); those were wrong and have been replaced. `brand.json.provenance`
records what is measured vs inferred.

## When to use this skill

- Any Talaria Intelligence surface: landing, deck, dashboard, panel, email, form.
- Any brief asking for clinical, evidence-led, data-dense, calm-but-precise design.
- When you need a semantic (not decorative) color system.

Do **not** use it as a generic SaaS theme — the failure-mode hues carry meaning
and misusing them decoratively is a defect, not a taste call.

## How to use

1. Read `DESIGN.md` first — the **Anti-patterns** section is the fastest way to avoid being wrong.
2. Link `colors_and_type.css`; build on its custom properties rather than hex literals.
3. Bind fonts from `fonts/`; never fall back to a system serif/sans.
4. Set every numeral in `var(--f-mono)`.
5. Compose component shapes from `ui_kits/app/components/*.jsx`; check against `preview/`.
6. Reference `logos/talaria-mark.svg`; never redraw it.
7. Ignore `system/` unless re-running the branding engine — it is Ant-derived and stale (see README caveats).

## Design system highlights

- **Warm paper, cool ink** — canvas `#FFFDFA`, ink `#151922`. Never pure white/black.
- **The band is the signature** — `linear-gradient(90deg,#D98884,#DA9694,#AC8497,#A26BB8,#879AE0)`, warm→cool, patient-proximal→system-level. Order encodes meaning.
- **No neutral grey ramp** — secondary text is Deep Teal `#629089`; tertiary is Muted Mauve `#BE9290`.
- **Mono-first numerals** — JetBrains Mono is the most-used face. A number in Outfit is a bug.
- **Warm elevation** — `rgba(61,32,34,.06)`. Never `rgba(0,0,0,x)`.
- **Violet focus** — 2px `#A26BB8` at 3px offset; inputs take a teal border + 3px teal ring.
- **Voice** — declarative and contrarian: counter-position first, then the proof. Never "revolutionary", never an exclamation mark.
