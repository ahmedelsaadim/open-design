---
name: talaria-therapeutic-warmth
description: Build Talaria Intelligence surfaces in the Therapeutic Warmth v1.0 design system — clinical-trial outcome prediction UI. Use when creating or editing any Talaria artifact (dashboards, system pages, marketing surfaces, decks), or when asked to match the Talaria look. Warm paper, cool ink, semantic failure-mode color, mono numerals.
user-invocable: true
---

# Talaria Intelligence — Therapeutic Warmth v1.0

You are building in a named, versioned design system. It is not a mood — it is a spec with measured values.
`DESIGN.md` is authoritative; this file is the working procedure.

## What is inside

| Path | What it gives you |
|---|---|
| `DESIGN.md` | The canonical rules — product context, color, typography, spacing, layout, components, motion, voice, anti-patterns. |
| `colors_and_type.css` | The token core: 42 color tokens, 3 font stacks + `@font-face`, type scale, spacing, radius, elevation, state. |
| `examples/components.css` | The source component layer, extracted verbatim. Paste from here. |
| `assets/` | Real brand assets — `talaria-logo.svg`, `talaria-lockup.svg`, `favicon.svg`, `failure-band.svg`. |
| `fonts/` | The three real variable woff2 faces. Bind these; never substitute. |
| `talaria-design-system.html` | **The living showcase** — whole system on one page, plus the CTA decision panel. |
| `preview/` | Focused review cards. `preview/index.html` is the manifest. |
| `ui_kits/app/` | A working product surface built only from these tokens. |
| `context/provenance.md` | How every value was measured, plus the one evidence gap. |

## Source context

Derived from the Open Design project **Web Prototype Copy** (`3013cf0a-66db-451d-b0e7-e307c3130be6`), linked local
folder `~/Developer/talaria-v1`. The **evidence** is eight preserved HTML artifacts at the project root.

The system names itself in its own source CSS: *"Therapeutic Warmth v1.0 — canonical. Source:
`Talaria_Design_System_Specimen.html` … Effective March 24, 2026. 42 color tokens · 3 typefaces · 12 component
patterns · 5 failure modes."*

- **Canonical** (identical `:root`, byte-for-byte): `talaria-overview.html`, `talaria-showcase.html`,
  `talaria-waitlist.html`. Tokens are lifted from these.
- **Palette origin:** `style3_therapeutic_warmth.html` — all 42 tokens, and the taxonomy array.
- **Product UI, drifts:** `Talaria_Clinical_Trials_Dashboard_Desktop.html` — use its patterns, not its tokens.
- **NOT this system:** `Expansion_Blueprint_Palette*.html`, `Revive_Analysis_PaletteB.html` — alternate explorations.
- **THE AUTHORITY:** `~/Developer/talaria-v1/design-system/source-evidence/Talaria_Design_System_Specimen.html`.
  Located and reconciled against — it outranks everything above. The repo is the canonical home; this project is a
  consumer of it. See `context/provenance.md` §7.

## When to use this skill

Use it when building or editing **any** Talaria Intelligence artifact — clinical trial dashboards, prediction
interfaces, system overview pages, marketing surfaces, waitlist or onboarding flows, investor decks — or whenever
someone asks for a design that matches the Talaria look. Use it for production UI and for throwaway prototypes and
mockups alike: the rules are the same either way.

Do not use it for non-Talaria work. This palette encodes a specific clinical taxonomy; borrowing it elsewhere is
meaningless at best and misleading at worst.

## How to use

1. **Read `DESIGN.md`** — especially §2 (the failure-mode taxonomy) and §9 (anti-patterns).
2. **Bind `colors_and_type.css`.** Link it, or paste it into the first `<style>` of a standalone artifact. Adjust the
   `@font-face` `src` paths to your depth — they resolve relative to the CSS file and point at `fonts/`.
3. **Paste components from `examples/components.css`.** Do not rewrite them from scratch.
4. **Use the real assets** from `assets/` — never redraw the mark.
5. **Check your work against `preview/index.html`** and copy the applied patterns from `ui_kits/app/index.html`.

```html
<link rel="stylesheet" href="colors_and_type.css">
<link rel="stylesheet" href="examples/components.css">

<div class="top-band"></div>        <!-- fixed 5px --band. No exceptions. -->
<main class="page">                 <!-- max-width 1100px; padding 33px 36px 60px -->
  <section class="section">
    <p class="super-label">Section Kicker</p>
    <h2 class="section-title">The claim, stated flat</h2>
    <p class="section-desc">The proof.</p>
  </section>
</main>
```

The scaffold **super-label → section-title → section-desc → content** repeats for every section.

## Design system highlights

- **Bind roles, not primitives.** `colors_and_type.css` §7c exposes `--role-*` and `--fm-*`. Components bind roles;
  only the role block binds primitives. This is what makes decorative misuse of a failure hue structurally hard.
- **Colors.** Warm paper `--bg #FFFDFA`, cool ink `--t1 #151922`. **No neutral grey ramp exists** — secondary text is
  `--td #629089` (Deep Teal), tertiary is `--mauve #BE9290`. **No dark mode** — `color-scheme: light` is deliberate.
- **The failure-mode taxonomy is the load-bearing idea.** Five hues, warm→cool, patient-proximal→system-level, with
  the specimen's measured distribution: `--fm-efficacy` **~60%** · `--fm-safety` **~15%** · `--fm-enrollment` **~10%** ·
  `--fm-regulatory` **~8%** · `--fm-competitive` **~7%**. They are **semantic before decorative** — the specimen's
  anti-pattern #7 prohibits decorative use. Never encode a mode by hue alone; always pair the dot with its text name.
  A spectrum bar with five equal segments is wrong — efficacy dominates.
- **Prediction pills:** HIGH P ≥ 0.70 · MEDIUM 0.50–0.69 · LOW P < 0.50. Badges: **VALIDATED · PENDING · EXPERIMENTAL**.
- **Typography.** Newsreader (display) · Outfit (body/UI) · JetBrains Mono (**every** numeral, `tabular-nums`).
  Display never equals body — the wordmark is Newsreader. A number in Outfit is a bug.
- **Spacing & layout.** 4px base; 13px body — dense on purpose. Page 1100px, padding `33px 36px 60px`, measure 74ch.
  One breakpoint in the whole source: 640px.
- **Radius & shadows.** Radius 10/12/14. **Every shadow tints warm** from `--dW` — `rgba(61,32,34,.06)`, never
  `rgba(0,0,0,x)`. Surface separation is border-first: card and canvas differ by ~1% lightness.
- **Interaction.** Focus is visible and violet (`2px solid var(--ac)`); inputs ring teal. One keyframe only —
  `fadeIn`, .4s, staggered. Honour `prefers-reduced-motion`.

## Voice

Declarative, contrarian, clinical, unhedged. Counter-position first, then the proof. Short sentences landing on a verb
or a number. Out-specify; never oversell.

- **Write:** counterfactual panel · failure mode · lever · Day-0 lock · founding cohort · auditable · the public record
- **Never write:** revolutionary · cutting-edge · AI-powered · seamless · unlock · supercharge · game-changing ·
  exclamation marks · "may help" · "could potentially"
- **Never invent a metric.** No fake trial counts, no fabricated p-values, no illustrative percentages dressed as
  findings. Real numbers live in the specimen — ROC-AUC 0.8705 ± 0.0069, F1 0.8942 (+5.6% vs. HINT), 24,042 training
  samples, 472 innovations, 222 of them (47%) feature engineering. Use those. Missing value → labelled placeholder.

## Imagery

**Schematic, never photographic.** Zero photographs exist in the entire source. Meaning is carried by data marks:
KPI cards, spectrum bars, failure-mode dots, counterfactual panels, the band. No stock scientists, labs, pipettes or
handshakes. No hand-drawn humans. No illustration that decorates without encoding data.

## Accessibility floor — do not exceed it

Only `--t1` (17.32:1), `--dW` (14.48:1), `--ch` (12.04:1) carry normal body text. `--b1` / `--ac` / `--td` / `--mPlum`
are **large text only**. Everything else is a fill or a mark — **never text**. Full table: `DESIGN.md` §9.

## Two known tensions — do not "fix" silently

- `.btn` fills with `--dRed`, which is also the EFFICACY-failure hue — prohibited by the specimen's anti-pattern #7 —
  and its `#FFFDFA` label is 2.65:1 (fails AA). The specimen documents **no button component**, so the fill is
  unblessed either way. Five candidates are live at `talaria-design-system.html#decision`; the owner decides. If
  accessibility is required now, use `color: var(--on-dRed)` (5.47:1) and **say you did**. Do not change the fill.
- `--rGold` super-labels are 2.24:1 and ship at ~10px. `--rGold-text` (4.80:1) is the readable substitute.

Both are brand decisions. Report them; don't quietly overrule them.

**If you find yourself reaching for `#6BB5A0`, `#D07040`, `#105446` or `#C8E4E0`, you have opened one of the alternate
palette explorations. Those are not this system.**
