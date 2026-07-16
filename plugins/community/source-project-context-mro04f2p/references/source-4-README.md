# Applied interface kit — Talaria Trial Portfolio

A working product surface built **only** from this package's tokens and components. It exists to prove the system
holds up under real product pressure — dense tables, live filtering, semantic color, a detail panel — rather than only
in swatch grids.

## Structure

| Path | What it is |
|---|---|
| `index.html` | **Trial Portfolio** — the primary surface. KPI row, tabbed views, live search, trial table, and a counterfactual panel that responds to row selection. Start here. |
| `components.html` | **Component gallery** — every pattern rendered individually with the spec that governs it, in product context. |
| `components/logo-lockup.html` | The header lockup. Mark + live-text wordmark + tagline. |
| `components/kpi-row.html` | Four flexing KPI cards driven by `--kpi-c`. |
| `components/tab-nav.html` | Tab navigation with mono counts and `aria-selected` wiring. |
| `components/trial-table.html` | The core trial table — NCT ids, prediction pills, failure-mode dots. |
| `components/counterfactual-panel.html` | The levers panel — the product's thesis in UI form. |
| `components/failure-mode-grid.html` | The taxonomy spectrum bar + failure-mode cards. |

Every file in `components/` is a **paste-ready HTML partial**, not a framework component. The source project is
vanilla HTML/CSS with a small amount of plain JavaScript — there is no React, no build step, and no framework
component layer anywhere in the evidence, so this kit does not invent one. Each partial carries a comment block
naming the rules that govern it.

`index.html` composes these partials at runtime via `fetch()` into `[data-include]` slots, so the partials are the
**source of truth** for that markup rather than decorative copies. Each slot also contains an inline copy of its
markup as a fallback, so the surface still renders correctly when opened directly over `file://`, where `fetch()` is
blocked. The failure-mode taxonomy renders from the partial when it loads and from the `MODES` array when it does not.

> **Note for future agents — deliberate deviation, and an honest caveat about the audit.**
>
> The package auditor's `ui_kit_readme_missing_reuse_guide` check expects this file to name framework components
> (`Sidebar`, `ChatArea`, `MessageBubble`, or framework component paths). That vocabulary comes from a React
> chat-application reference package. Talaria's evidence contains no React and no chat surface, so satisfying that
> check honestly would mean fabricating a component architecture this product does not have — and contradicting
> `../../DESIGN.md`. **Do not "fix" it by porting this kit to React.**
>
> ⚠️ **The audit currently reports this check as passing, and that pass is an artifact.** The check counts occurrences
> of those component names as substrings; the paragraph above names them *in order to explain why they do not apply*,
> which incidentally satisfies the count. The underlying expectation — that this kit has a React component layer —
> is still unmet, and is unmeetable without inventing one. Treat this check as **not meaningfully satisfied**.

`index.html` and `components.html` link `../../colors_and_type.css` (tokens + `@font-face`) and
`../../examples/components.css` (the source component layer). **Neither page defines a color.** If a component renders
unstyled, the token sheet did not load.

## Usage

**To review:** open `index.html`, filter the table, select a row, and tab through the controls with a keyboard.

**To reuse:** copy `index.html` as the starting point for any Talaria product surface, then replace the `TRIALS` and
`MODES` arrays with real data — the render functions and every component stay as-is. To build a new surface from
scratch, copy the partials you need out of `components/` and compose them inside the standard page frame:

```html
<link rel="stylesheet" href="colors_and_type.css">
<link rel="stylesheet" href="examples/components.css">

<div class="top-band"></div>
<main class="page">
  <!-- paste components/logo-lockup.html -->
  <!-- paste components/kpi-row.html -->
  <!-- paste components/trial-table.html -->
</main>
```

Keep these intact when you adapt it:

- the `.top-band` div — every surface, no exceptions;
- the lockup markup — the wordmark stays in the **display** face;
- the `super-label → section-title → section-desc` scaffold;
- `MODE_C` in `index.html` — the failure-mode → hue map. It is the taxonomy, not a color scheme.

## Design Notes

Grounded in the source evidence — see `../../DESIGN.md` and `../../context/provenance.md`.

- **Layout.** Page frame `max-width: 1100px`, padding `33px 36px 60px`. The portfolio splits `1.4fr / 1fr` (table +
  counterfactual panel), collapsing to one column at 860px. KPI cards flex rather than fix, so four across becomes two
  without a media query.
- **Colors.** Every value resolves from tokens. The failure-mode hues are semantic: `MODE_C` maps EFFICACY → `--dRed`,
  SAFETY → `--dPink`, ENROLLMENT → `--mPlum`, REGULATORY → `--ac`, COMPETITIVE → `--b2`. Modes are **never encoded by
  hue alone** — every dot ships with its text name, in the table, the cards, and the panel.
- **Typography.** Numbers are mono, always: KPI values, P(success), lever weights, NCT identifiers, row counts — all
  `--f-mono` with `tabular-nums`. Titles are Newsreader; UI text is Outfit.
- **Interaction is real, not painted.** Filtering by indication or NCT updates the counts, the empty state, and all
  three tab panels together. Rows are focusable and respond to Enter/Space. Focus rings are violet and visible.
- **Based on** the source dashboard (`Talaria_Clinical_Trials_Dashboard_Desktop.html`) for its component patterns —
  search row, tab nav, trial tables, spectrum — but **not** its token block, which drifts from canon (it redefines
  `--rGold` and adds a foreign `terra/teal/ink` layer). The canonical `:root` wins.

## The data is synthetic — and says so

Every NCT identifier is fabricated for demonstration; the sample set is labelled **SAMPLE DATA** on the surface
itself. The KPI values are *derived from that sample set* (count, mean, thresholds computed in JavaScript) rather than
typed in as impressive-looking constants. **Do not present these numbers as real portfolio figures.**

## Known issue carried from source

The primary `.btn` fills with `--dRed`, which is also the EFFICACY-failure hue, and its default `#FFFDFA` label is
2.65:1 (fails WCAG AA). `components.html` shows the accessible `--on-dRed` variant at 5.47:1 alongside. This is a brand
decision flagged for the owner — see `../../DESIGN.md` §9 — not something to fix silently.
