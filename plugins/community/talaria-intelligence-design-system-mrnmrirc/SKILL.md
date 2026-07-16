# Talaria Intelligence — Design System

> *Most models tell you a trial will fail. Ours tells you what to change.*

A versioned bundle of tokens, real fonts, components, a UI kit, provenance and
exact source assets — enough to drive a new polished HTML deliverable without
re-asking anyone a question.

- **Design-system id:** `user:product`
- **Brand extraction id:** `product-cd57f9`
- **Source:** `designmd://product` (pasted DESIGN.md) + three captured product pages

## Product Overview

**Product context.** Talaria Intelligence is a clinical-trial outcome
intelligence platform designed for drug developers, trial designers and the
teams who decide which programs to fund. It provides a probability of success
for a given trial and, crucially, the ranked levers that change it. Named for *talaria* — Hermes' winged sandals, the
shape carried in the logo mark. The wedge is stated on the overview page: most
models tell you a trial will fail; Talaria tells you **what to change**. It sells
the lever, not the verdict.

**Core capabilities**

The platform offers five core capabilities:

- **Failure prediction** — a probability of success per trial, locked at Day 0.
- **Counterfactual panels** — the ranked levers that move that probability, and by how much.
- **Failure-mode taxonomy** — attribution across five modes (efficacy, safety, enrollment, regulatory, competitive).
- **Day-0 locks** — 24 predictions committed before readout and checkable against the public record; "auditable by construction".
- **Portfolio scoring** — one prediction scaled to fifty-seven trials, with seven independent learners ("seven different bets").

**Primary surfaces.** The captured evidence includes three product surfaces:

| Surface | Page | Job |
| --- | --- | --- |
| **System overview** | `talaria-overview.html` | Explains the engine — six layers, the translation gap, why trials fail |
| **Product & portfolio** | `talaria-showcase.html` | Four product surfaces, counterfactual panel, proof-of-pattern, public record |
| **Founding access** | `talaria-waitlist.html` | Cohort ladder, decaying discount, signup — the conversion surface |

Design-wise these are data-dense, editorial-clinical pages: a warm paper canvas,
serif display over a sans body, mono numerals everywhere, and a five-hue
semantic band doing the heavy explanatory lifting.

The design system is unusual and worth reading before you use it:

- **Warm paper, cool ink.** The canvas is Near-White `#FFFDFA`; the ink is
  Blue-Black `#151922`. Nothing here is pure white or pure black.
- **There is no neutral grey.** Secondary text is Deep Teal `#629089`.
- **Color is semantic before decorative.** Five hues *are* the failure taxonomy.
- **Mono is the most-used face**, not an accent. Every numeral is JetBrains Mono.
- **Shadows are warm-tinted.** The source states it outright: *never `rgba(0,0,0,x)`*.

## Source Context

| File | What it is |
| --- | --- |
| `assets/talaria-overview.html` | System Overview — "One engine, four products" |
| `assets/talaria-showcase.html` | Product & portfolio — four product surfaces |
| `assets/talaria-waitlist.html` | Founding-cohort access page |
| `context/input-DESIGN.md` | The original pasted DESIGN.md (superseded — see below) |
| `context/source-context.md` | Setup-time evidence notes and review contract |

### Provenance and the corrected extraction

The first programmatic pass produced an **Ant Design boilerplate**, not Talaria:
`#1677ff`, `#52c41a`, `#faad14`, `#ff4d4f`, Inter, 8px radius — and a description
that just repeated the three source filenames. None of those six colors appear
anywhere in the source evidence.

Everything in `brand.json`, `DESIGN.md` and `colors_and_type.css` has been
re-measured from the source pages' `:root` block, `@font-face` rules and
component CSS. Values are measured unless explicitly labelled inferred.

## Package Contents

| Path | What it is |
| --- | --- |
| `DESIGN.md` | **Canonical source of truth** — palette, type, layout, motion, anti-patterns |
| `colors_and_type.css` | Reusable tokens; binds the real fonts via `@font-face` |
| `brand.json` | Structured brand record incl. `provenance`, `signature`, `colorGroups` |
| `SKILL.md` | Agent-facing usage instructions |
| `fonts/` | **Real preserved variable woff2 files** extracted from source |
| `logos/talaria-mark.svg` | **Real logo mark**, lifted from source — not redrawn (only an `xmlns` added so it is valid standalone) |
| `preview/` | Eight focused review cards (see manifest) |
| `ui_kits/app/` | Applied React interface kit modelling source-backed modules |
| `assets/` | The three original captured source pages |
| `system/` | Generated Ant-derived theme bundle (see caveat) |
| `brand.html` | Host-rendered kit page (regenerate with `od brand preview`) |

## Preview Manifest

| Card | Shows |
| --- | --- |
| `preview/colors-primary.html` | The 7 normalized roles + 4 supporting roles, with hex and usage |
| `preview/colors-failure-taxonomy.html` | The signature `--band` and its five semantic modes |
| `preview/typography-specimens.html` | Newsreader / Outfit / JetBrains Mono, live from preserved files |
| `preview/spacing-tokens.html` | The 8px baseline grid, `--sp-1` … `--sp-8` |
| `preview/radius-elevation.html` | Six measured radii + the two warm-tinted shadows |
| `preview/components-buttons.html` | Buttons, pills, badges, fields — with real focus behavior |
| `preview/components-data.html` | KPI cards, data bars, insight callout |
| `preview/brand-assets.html` | The real logo mark and the three preserved font files |

## Reuse Workflow

1. Read `DESIGN.md` — especially **Anti-patterns**. This system fails in specific ways.
2. Link `colors_and_type.css` and build on its custom properties. Do not hardcode hex.
3. Use `var(--f-mono)` for every number.
4. Pull component shapes from `ui_kits/app/components/*.jsx`.
5. Reference `logos/talaria-mark.svg` by path. Never redraw it.
6. Check your work against `preview/` cards.

```html
<link rel="stylesheet" href="colors_and_type.css">
<div class="card" style="background:var(--surface);border:var(--bw) solid var(--border);
     border-radius:var(--r-card);box-shadow:var(--sh-1)">
  <div class="super-label">Predicted Success</div>
  <div class="mono" style="font-size:1.75rem;color:var(--tb)">0.87</div>
</div>
```

## Caveats

- **Re-running `od brand finalize` will flatten `DESIGN.md` and `brand.json`.**
  The finalizer regenerates both from a fixed canonical template: `DESIGN.md`
  loses its Source Context / Components / Motion / Anti-patterns sections (the
  generated form then *fails the package audit's own* `thin_design_rules`
  check), its frontmatter is re-keyed off color names instead of roles, and
  `brand.json` loses `provenance`, `supportingColors`, `colorGroups` and
  `signature`. The durable rules are mirrored into `brand.json` →
  `layout.postureRules`, which the template does emit. **If you re-finalize,
  re-apply `DESIGN.md` and the extra `brand.json` keys, then re-run the audit.**
- **`system/` is stale relative to this package.** That bundle (`seed.json`,
  `tokens.*.json`, `variables.css`, `kit*.html`, `artifacts/*.html`) was
  generated by the branding-agent engine from the Ant boilerplate seed, and its
  218-tokens-per-theme output is *derived* — `system/BRAND-SYSTEM.md` states no
  token there was hand-authored. `seed.json` and `theme.json` have been corrected
  to the measured Talaria values so a future engine run derives correctly, but
  **no engine command is exposed to re-run the derivation**, so the derived
  `variables.css`, `tokens.*.json`, `kit.html`, `kit.dark.html` and
  `artifacts/*.html` still carry Ant-derived values. Treat `colors_and_type.css`
  as authoritative and `system/` as legacy until the engine is re-run.
- **`kit.dark.html` models a dark theme that does not exist.** In the source, the
  dark colors are *ink, not a theme* — there is no dark mode in the evidence.
- **No wordmark image exists.** The wordmark is live text; only the 40×40 mark is a vector asset.
- **Some warm pairings are low-contrast.** Apricot and Dusty Peach are data fills, not text colors.

## Provenance

Formalized by Open Design from candidate 678004e8-30b1-4df0-afbc-0c96c10cfe1e.
