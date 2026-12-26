# Changelog

Versions are in `pyproject.toml`. A tag is the bare version (`0.2.0`, no `v`) on the commit that carries it, and a vendored copy records it in its `VERSION.md`.

## Unreleased

- `scripts/vendor-all.sh` no longer lists tiervec: that repository is now `streaming-vector-bench` and has no documentation site. Scripts only: no vendored file changed.

## 0.3.2 (2026-12-18)

Minor audit findings (humemai/design-system#49).

- `js/hint.js`: the pointer can now move from the button onto the bubble, so a "Learn more" link in it can be reached with a mouse (WCAG 1.4.13, hoverable). The bubble closes 150 ms after the pointer leaves both the button and the bubble, unless it was clicked. Vendored copies need `scripts/vendor-all.sh`.
- `scripts/check_css.py`: an error inside a declaration value (`url(foo"bar")`, an unclosed string) is now reported, and a rule inside an `@container` query that names another container (`@container outer (...) { .inner { ... } }`) no longer fails `container-self` for a nested container.
- `scripts/check_layout.py`: an unclosed `@container` block raises an error instead of looping forever.
- `css/mkdocs.css`: the palette example in the header comment is now a valid YAML mapping (humemai/humemai-docs#40). Comment only; the rules are unchanged.
- `pyproject.toml` and `uv.lock` are at 0.3.2, so the entry and the version match.

## 0.3.1 (2026-12-17)

- `js/hint.js`: a hint bubble that fits neither below nor above its button is now clamped inside the viewport, so it no longer runs off the bottom of the screen (humemai/design-system#49). Vendored copies need `scripts/vendor-all.sh`.

- Formatting and linting (Biome 2.6.11, pre-commit, `lint` workflow): `css/components.css`, `css/mkdocs.css` and `js/hint.js` are reformatted (spaces, line width 120) and `js/hint.js` uses `?.` and `Object.hasOwn`. The rendered fixture page is pixel-identical and the stylesheets parse to the same rules, but the bytes of vendored files changed, so a vendored copy's hash differs and `scripts/vendor-all.sh --check` will list every consumer as behind.

- README: "Buttons and links" (humemai/design-system#31): a link or a button by behaviour, when a link takes the button look, primary, secondary, and plain links, their order, labels, not disabling, equal choices, and how humem.ai applies it to project pages. Sources and reasons in `docs/decisions.md`. Docs only: nothing under `css/`, `js/`, `logo/`, `assets/` or `export/` changed, so a vendored copy's hash and `VERSION.md` stay as they are and no consumer needs `scripts/vendor-all.sh` for it.

- `scripts/vendor-all.sh` lists tiervec's documentation site (`docs/brand`) as a consumer (humemai/design-system#35), so `--check` sees a copy that is behind. Scripts only: no vendored file changed.

## 0.3.0 (2026-11-27)

Tabs, label and value rows, and the static card, promoted from the Humem Tower (humemai/design-system#16, #17).

- Added `.hm-tabs` and `.hm-tabs__count` (`css/components.css`): a named `nav` of links, the open one marked with `aria-current="page"`.
- Added `.hm-kv`: a definition list as label and value rows, the label column `min(8.5rem, 40%)`.
- Added `.hm-card--static`: a card that is not a link, with no hover lift and rows sized to their content.
- Added checks: `tabs`, `key-values` and `static-card` in `scripts/check_layout.py`, each with a bad variant.
- README: "Tabs" and "Label and value rows". Reasons in `docs/decisions.md`.
- No token and no existing rule changed.

A copy is behind by its hash: every consumer needs `scripts/vendor-all.sh`.

## 0.2.1 (2026-11-17)

The scroll cue on the table scroller (humem-ops#348, U1). This release also carries the two docs-only entries below it, which had no version of their own.

- Changed `.hm-table-scroll` (`css/components.css`): while more of the table is to the right, the scroller shows a shadow on its right edge. Pure CSS: the `background` shorthand becomes `background-color` plus two background layers (a surface-coloured cover with `background-attachment: local`, and the shadow with `scroll`), no markup, class or token is new. The shadow is `--hm-text` at 22%, so it reads in light and dark. A page that sets the `background` shorthand on the scroller removes it. A header cell has its own fill and covers the shadow, so it shows beside the body rows.
- Added a check: `scroll-cue` in `scripts/check_layout.py` reads one pixel of a screenshot at the right edge of the scroller, at 320, 360 and 2560px, in light and dark: a shadow at scrollLeft 0 when the table scrolls, none at the far end and none when nothing scrolls. Its bad variant removes the background image.
- README: a "Scroll cue" bullet under Tables. Reason and rejected options in `docs/decisions.md`.
- README: "Grouping" (humemai/design-system#26): a hairline separates groups, not rows; a figure that explains a row lives in that row's value column; less space inside a thing than between things. One bullet under Tables (the answering columns first) and two additions to Data display (rule 4: a non-breaking space between number and unit; rule 6: where an identifier may break and how a long title is cut). Docs only: nothing under `css/`, `js/` or `scripts/`.
- README: "Data display" (humemai/design-system#20): how numbers, units, durations, dates, identifiers and empty values are shown, and the slashed zero of DM Mono. Docs only: nothing under `css/`, `js/`, `logo/`, `assets/` or `export/` changed, so a vendored copy's hash and `VERSION.md` stay as they are and no consumer needs `scripts/vendor-all.sh` for it. Released in 0.2.1.

A copy is behind by its hash: every consumer needs `scripts/vendor-all.sh`.

## 0.2.0 (2026-11-12)

Layout across screen sizes (humemai/design-system#18).

- Added `css/layout.css`: `.hm-container` and `.hm-container--wide` (the page frame), `.hm-measure`, `.hm-cols` (an intrinsic column grid), `.hm-split` (a label and its content, side by side from 1000px), and `.hm-fit` with `.hm-fit__pair` (a container query, one column by default).
- Added tokens: `--hm-page-max`, `--hm-page-max-wide`, `--hm-page-gutter`, `--hm-col-min`, `--hm-split-label-max`, `--hm-split-body-max`.
- Changed the two `px` media queries (`tokens.css`, `components.css`) to rem range queries, `(width >= 62.5rem)` and `(width < 62.5rem)`: the same at the default font size.
- Changed `.hm-card-grid` to `minmax(min(100%, var(--hm-col-min)), 1fr)`: it no longer overflows a 320px window at a 200% root font size. Equal-height rows and the card markup are unchanged.
- Added checks: eight static layout rules in `scripts/check_css.py` and a headless Chrome smoke in `scripts/check_layout.py`, each with a fixture it fails on, both in CI.
- `VERSION.md` of a vendored copy now carries `Version:`.
- README: "Layout across screen sizes", and 2560x1440 and the zoom checks in "Checking pages". Decision and open item (`--hm-text-display`) in `docs/decisions.md`.

A copy is behind by its hash: every consumer needs `scripts/vendor-all.sh`.

## 0.1.0 (2026-11-11)

The state at commit 19edee0, before the layout work: the tokens, `css/base.css`, the card grid, the "?" hint, the table and the badge, `css/mkdocs.css`, the logo and export assets, the checks, and the vendoring scripts. Tagged afterwards.
