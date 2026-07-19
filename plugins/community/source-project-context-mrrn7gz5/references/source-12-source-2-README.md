# Talaria Intelligence — Therapeutic Warmth v1.0

A reusable Open Design design system for **Talaria Intelligence**, derived from the source project *Web Prototype
Copy* by measuring its shipped surfaces — not by restyling them.

> **Most models tell you a trial will fail. Ours tells you what to change.**

---

## Product Overview

**Talaria Intelligence is a clinical-trial outcome prediction platform.** Its engine predicts whether a Phase II asset
will survive Phase III — before the trial runs — and returns the specific design levers that move that outcome. The
product's whole claim is *correctability*: a probability you cannot act on is a number; a probability with a lever is a
decision. The platform provides one engine addressed from four surfaces (prospective, forensic, real-time,
interactive), and its roster is designed to grow from one prediction head to fifty-seven across the R&D lifecycle.

**Primary surfaces**, all preserved in this workspace as source evidence:

- **System overview** (`talaria-overview.html`) — the argument and the failure-mode taxonomy.
- **Product & portfolio showcase** (`talaria-showcase.html`) — "One engine. Four ways to ask it a question."
- **Founding access** (`talaria-waitlist.html`) — the only surface with a real form and a primary CTA.
- **Clinical trials dashboard** (`Talaria_Clinical_Trials_Dashboard_Desktop.html`) — the data-dense product UI:
  search, tabs, heatmap cells, sortable trial tables, charts.

**Core capabilities the design supports:** scanning hundreds of trials at design time, reading a calibrated failure
probability per trial, and opening a counterfactual panel that names the levers — each with its own causal interval.
The interface is dense on purpose (13px body, 10px labels): the reader needs rows, not air.

The system names itself in its own source CSS — **Therapeutic Warmth v1.0**, effective March 24 2026:
42 color tokens · 3 typefaces · 12 component patterns · 5 failure modes.

## Source Context

Derived from the Open Design project **Web Prototype Copy** (`3013cf0a-66db-451d-b0e7-e307c3130be6`), whose linked
local folder is `~/Developer/talaria-v1`. All evidence is the eight preserved HTML source artifacts at the project
root; the copy manifest is in `context/source-context.md` and the full measurement log in `context/provenance.md`.

| Tier | Files | Standing |
|---|---|---|
| **Canonical** | `talaria-overview.html`, `talaria-showcase.html`, `talaria-waitlist.html` | Token source of record — `:root` identical byte-for-byte across all three. |
| **Palette origin** | `style3_therapeutic_warmth.html` | Declares all 42 tokens + the failure-mode array. |
| **Product UI (drifts)** | `Talaria_Clinical_Trials_Dashboard_Desktop.html` | Patterns authoritative; tokens are not. |
| **NOT this system** | `Expansion_Blueprint_PaletteB/C.html`, `Revive_Analysis_PaletteB.html` | Alternate palette explorations. |

✅ **The specimen was located and this package is reconciled against it.** It lives in the linked repo at
`~/Developer/talaria-v1/design-system/source-evidence/Talaria_Design_System_Specimen.html` and is now the top evidence
tier — above the three canonical surfaces. It corrected two invented numbers, added a missing component, and confirmed
the CTA conflict is a real violation. Full log: `context/provenance.md` §7–§9.

> **The repo is the canonical home.** This Open Design project is a **consumer** of
> `~/Developer/talaria-v1/design-system/`, not the place the brand lives — that directory is volatile and regenerates
> `DESIGN.md` over hand edits. Make durable changes in the repo.

## The one-paragraph version

Warm paper (`#FFFDFA`), cool ink (`#151922`). Newsreader for display, Outfit for UI, JetBrains Mono for **every**
numeral. There is no grey ramp — secondary text is Deep Teal. There is no dark mode — the dark values are ink. Every
shadow tints warm from `#3D2022`; a pure-black shadow is a bug. Five muted hues form a failure-mode taxonomy, ordered
warm→cool / patient-proximal→system-level, compressed into a 5px gradient band fixed at the top of every surface.
Those five hues are **semantic before decorative** — using one as decoration is a bug, not a style choice.

## Package Contents

```
talaria-design-system.html   ← THE LIVING SHOWCASE. Start here. Includes the CTA decision panel.
DESIGN.md                    ← the rules. Authoritative. Read first.
colors_and_type.css          ← the token core. Paste or link into every artifact.
README.md                    ← you are here
SKILL.md                     ← agent-facing build instructions

assets/                      ← real brand assets, preserved from source evidence
  talaria-logo.svg             the 40×40 mark (verbatim from talaria-overview.html)
  talaria-lockup.svg           mark + wordmark, portable
  favicon.svg                  32×32 tile
  failure-band.svg             the signature gradient band

fonts/                       ← the three real variable woff2 faces, preserved from source
  Newsreader-Variable.woff2    display
  Outfit-Variable.woff2        body / UI
  JetBrainsMono-Variable.woff2 numerals

preview/                     ← eight focused review cards (see Preview Cards below)
examples/                    ← preserved source evidence
  README.md                    index of source files + what each establishes
  components.css               the source component layer, extracted verbatim

ui_kits/app/                 ← the system applied to a real product surface
  index.html                   Trial Portfolio — KPIs, tabs, live search, counterfactual panel
  components.html              component gallery in product context
  components/                  reusable component partials
  README.md                    how to reuse the kit

context/
  source-context.md            the copy manifest
  provenance.md                the measurement log — how every value was obtained

*.html (root)                ← PRESERVED SOURCE ARTIFACTS. Evidence, not output.
```

**Preserved artifacts note:** `assets/` holds the real brand mark, lockup, favicon and band extracted from source
rather than redrawn; `fonts/` holds the three real woff2 font files the source embeds base64. There is no `build/`
directory — this system ships **no runtime icons or app binaries**; its only runtime assets are the four SVGs and the
three fonts. Component code is preserved source-backed in `examples/components.css`.

## Preview Cards

Open `preview/index.html` for the manifest, or go straight to a card:

| Card | What it shows |
|---|---|
| **`talaria-design-system.html`** | **The living showcase** — system meta, CTA decision panel, taxonomy, color, role tokens, type, all 12 components, anti-patterns, implementation notes. |
| **`preview/colors-failure-taxonomy.html`** | **Start here.** The five semantic hues and the signature band — the load-bearing idea. |
| **`preview/colors-primary.html`** | **Then here.** Foundation, ink, teals, accent — every swatch with its measured contrast ratio. |
| `preview/typography-specimens.html` | Newsreader / Outfit / JetBrains Mono live specimens, bound from `fonts/`. |
| `preview/spacing-tokens.html` | The 4px rhythm, page frame, 74ch measure, card grid. |
| `preview/radius-shadows.html` | The radius set and warm elevation — with a side-by-side showing why black is banned. |
| `preview/components-buttons.html` | Buttons, pills, badges, tabs, fields, KPI cards — real hover and focus states. |
| `preview/brand-assets.html` | The mark, lockup, favicon and band loaded as real files, plus misuse. |
| `preview/applied-ui.html` | The five preserved source surfaces, embedded live in iframes. |

## How to use

**To review the system:** open `preview/index.html`, then inspect the cards in the order above — the taxonomy card
first, because every color rule follows from it. `preview/applied-ui.html` loads the original source surfaces so you
can compare the extracted system against the evidence it came from.

**To build with it:**

```html
<link rel="stylesheet" href="colors_and_type.css">    <!-- tokens + @font-face -->
<link rel="stylesheet" href="examples/components.css"> <!-- optional: source components -->
```

Or paste `colors_and_type.css` into the first `<style>` of a standalone artifact. Adjust the `@font-face` `src` paths
to your directory depth — they resolve relative to the CSS file and point at `fonts/`.

1. Read `DESIGN.md` — §2 (taxonomy) and §9 (anti-patterns) especially.
2. Copy component patterns from `examples/components.css`; do not rewrite them.
3. Use the real mark from `assets/talaria-logo.svg`; never redraw it.
4. Start from `ui_kits/app/index.html` for any product surface — replace its data arrays and keep the components.
5. Bind tokens, never raw hex:

```html
<div class="top-band"></div>   <!-- always. every surface. -->
<p class="super-label">The Difference</p>
<h2 class="section-title">What a prediction looks like</h2>
```

## Non-negotiables

- **Never `#ffffff`, never pure-black text, never `rgba(0,0,0,x)` shadows.**
- **Numbers are mono, always**, with `tabular-nums`.
- **Never encode a failure mode by hue alone** — always pair the dot with its text name.
- **Never invent a dark mode.** `color-scheme: light` is deliberate.
- **Bind the real fonts.** No CDN, no system fallback.

Full list — including the voice rules and the alternate-palette trap — in `DESIGN.md` §9.

## Two things to know before shipping

1. **The primary button needs your decision.** `.btn` fills with `--dRed`, which is also the EFFICACY-failure hue —
   prohibited by the specimen's own anti-pattern #7 — and its `#FFFDFA` label is 2.65:1 (fails AA). The specimen
   documents **no button at all**, so changing it breaks no documented contract. All five candidates are live in
   `talaria-design-system.html#decision`. Two pass AA (B, D); one of those is also outside the taxonomy (D).
   **The system still ships A** until you say otherwise.
2. **The token count is genuinely inconsistent in the source:** 42 claimed / 36 declared / 28 documented. All three are
   real and count different things. Carried and tiered, not silently resolved — `context/provenance.md` §8.
