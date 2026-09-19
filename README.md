# Clay - Composable Layout Engine

A minimal CSS layout utility framework. Flexbox rows/columns, 12-column grid, responsive prefixes. Nothing else.

## Install

```bash
pnpm add @pottery/clay
```

Use the compiled stylesheet:

```css
@import "@pottery/clay";      /* clay.css */
@import "@pottery/clay/min";  /* clay.min.css */
```

Or compile from source to configure it — see [Configuration](#configuration):

```scss
@use "pkg:@pottery/clay/scss";
```

The `pkg:` scheme is Dart Sass's [package importer](https://sass-lang.com/documentation/at-rules/use/#pkg). Enable it with `sass --pkg-importer=node`, or `new NodePackageImporter()` via the JS API. Bundlers that resolve bare Sass specifiers themselves can use `@use "@pottery/clay/scss"` directly.

## Philosophy

Clay handles **layout** — the spatial relationship between elements. Not how elements look internally.

**Parent-owned spacing via `gap` only.** No margin utilities, no padding utilities. Spacing between children is controlled by the parent through `gap`. This eliminates margin collapsing, removes directional ambiguity, and means spacing decisions live in one place — the container — not scattered across children.

**Why no margin?** Margin creates invisible coupling between siblings. It collapses unpredictably, depends on context, and forces children to know about their surroundings. Gap doesn't have these problems.

The one exception is `.self-*-x` / `.self-*-y` on a container's main axis, where CSS offers no `*-self` property and auto margins are the only per-child control. That's placement, not spacing — no margin utility takes a scale value.

**Why no padding?** Padding is internal to an element — it's styling, not layout. A card's internal padding is the card's concern, not the layout system's. Use your own CSS for padding.

If you need spacing that isn't gap, you're styling, not laying out. That's intentional — Clay stays small by drawing a clear line.

**Names favor intent over CSS property.** Where CSS naming is already clear and intent-free (`gap`, `cols`, `aspect`, `inset`, `w-full`), Clay uses it directly. Where CSS forces awkward verbosity or imperative thinking (`overflow-hidden`, `flex-grow`, `display-none`), Clay prefers concise intent-revealing names borrowed from [elm-ui](https://github.com/mdgriffith/elm-ui) — `.clip` instead of `.overflow-hidden`, `.grow` instead of `.flex-grow`, `.hide` instead of `.display-none`, `.row` / `.col` instead of `.flex-row` / `.flex-col`. The goal is classes that read as layout intent, not CSS property dumps.

## Smart Defaults

Clay handles common flex/grid quirks for you, so you don't need to know about them:

**Auto min-size on flex/grid children.** Default `min-width: auto` causes overflow when content exceeds allocated space (long text breaks `text-overflow: ellipsis` inside flex containers). Clay auto-applies `min-width: 0` and `min-height: 0` to all direct children of `.row`, `.col`, `.grid`, `.stack`, `.shell`, and `.masonry`. Just works.

**Context-aware classes.** Some utilities adapt to the layout primitive they sit on:

- `.full` — fills the main axis. On `.row` → `width: 100%`. On `.col` → `height: 100%`. On `.grid` → `width: 100%`. Must be combined with a layout primitive class; standalone `.full` has no effect.
- `.center-x` / `.center-y` — center along an axis regardless of whether the parent is row, column, or grid. Clay picks the right CSS property (`justify-content`, `align-items`, or `justify-items`) based on the parent.

The rule: you say what you want, Clay picks the right CSS.

## Configuration

Two tiers, depending on whether you can rebuild Sass.

**Runtime — CSS variables.** Override these in your own CSS to retheme without rebuilding:

```css
:root {
  --clay-gap-xs: 0.25rem;
  --clay-gap-sm: 0.5rem;
  --clay-gap-md: 1rem;
  --clay-gap-lg: 2rem;
  --clay-gap-xl: 4rem;

  --clay-page-xs: 640px;
  --clay-page-sm: 768px;
  --clay-page-md: 1024px;
  --clay-page-lg: 1280px;
  --clay-page-xl: 1536px;

  --clay-min-col-size: 16rem;
}
```

Local overrides work too — set `--clay-gap-md` on a wrapper to retune `gap-md` for that subtree, or `--clay-max` / `--clay-gutter` on a `.page` instance for an ad-hoc width or gutter.

**Compile-time — Sass `!default`.** Override breakpoints, the gap scale, grid column and row counts, etc. when consuming Clay's Sass directly. Required for breakpoints since browsers don't accept CSS variables in `@media` / `@container` queries.

```scss
@use "pkg:@pottery/clay/scss/variables" with (
  $breakpoints: ("sm": 600px, "md": 900px, "lg": 1200px),
  $cq-breakpoints: ("sm": 360px, "md": 560px),
  $gap-scale: ("sm": 0.5rem, "md": 1rem, "lg": 2rem),
  $pages: ("sm": 720px, "md": 960px, "lg": 1200px),
  $grid-columns: 16,
  $grid-rows: 8,
  $min-col-size: 20rem,
);
@use "pkg:@pottery/clay/scss";
```

The `variables` load must come first — `with()` only applies on a module's first load, and `scss/clay` pulls in `variables` itself.

## Cascade Layers

Clay emits all CSS into three [cascade layers](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer): `reset` → `base` → `utilities` (lowest to highest priority). This makes override behavior predictable and lets future utilities use `revert-layer` to fall back cleanly through the chain.

**Important precedence rule:** unlayered author CSS beats ALL layered CSS, regardless of specificity. Your app's regular (unlayered) styles override Clay by default — usually what you want.

To make Clay win over your app CSS, declare a lower-priority layer for your app and put app styles inside it:

```css
@layer app, reset, base, utilities;

@layer app {
  /* your styles — Clay utilities now override these */
}
```

Clay ships no reset of its own — it's layout only. The `reset` layer exists so an external reset lands at the right place in the cascade. Pair it with [wedge](https://github.com/web-pottery/wedge):

```css
@import url("wedge.css") layer(reset);
@import url("clay.css");
```

## Cheat Sheet

All utilities support responsive prefixes: `sm:` (640px), `md:` (768px), `lg:` (1024px), `xl:` (1280px). Mobile-first min-width.

Container query prefixes also available: `cq-xs:` (320px), `cq-sm:` (480px), `cq-md:` (640px), `cq-lg:` (800px). These resolve against the nearest ancestor query container (any element with `container-type` set) instead of the viewport — useful for component-level responsive layouts where viewport breakpoints don't fit. Mark a wrapper with `.cq` to establish a query container.

### Layout primitives

| Class | Effect |
|---|---|
| `.row` | flex row, vertically centered children |
| `.col` | flex column |
| `.stack` | z-axis layout — children overlap in same cell, sized to largest |
| `.grid` | CSS grid |
| `.grid.auto-fit` | intrinsic responsive grid (`auto-fit`, `--clay-min-col-size` default 16rem) — leftover tracks collapse, items stretch |
| `.grid.auto-fill` | same, but empty tracks are kept — items stay at column width |
| `.masonry` | multicol masonry — intrinsic column count, children never split. Column-major order |
| `.shell` | full-viewport app frame (usually on `<body>`) — 1 child fills, 2 = header/main, 3 = header/main/footer |
| `.page` | centered content pane with gutters. Set `--clay-max` or use `.page-{xs,sm,md,lg,xl}`, gutter via `.gutter-{0,xs,sm,md,lg,xl}`. Direct children get `.bleed` / `.bleed-left` / `.bleed-right` to break edge-to-edge |

### Gap (parent-owned spacing)

`.gap-0` · `.gap-xs` (0.25rem) · `.gap-sm` (0.5rem) · `.gap-md` (1rem) · `.gap-lg` (2rem) · `.gap-xl` (4rem)

Per-axis: `.gap-x-*` sets column gap, `.gap-y-*` sets row gap — same scale plus `.gap-x-0` / `.gap-y-0`. Axis classes are emitted after the shorthand, so `.gap-md.gap-y-0` reads as written (1rem between columns, none between rows).

`.gap-0` exists so gap can be cancelled at a breakpoint: `.gap-md.md:gap-0`.

### Alignment (axis-based, context-aware)

| Class | row | col | grid / stack |
|---|---|---|---|
| `.center-x` | justify center | align center | justify-items center |
| `.center-y` | align center | justify center | align-items center |
| `.start-x` / `.start-y` | start | start | start |
| `.end-x` / `.end-y` | end | end | end |

Context-independent: `.between` (`justify-content: space-between`) · `.stretch` (`align-items: stretch`) · `.self-start` / `.self-center` / `.self-end` (per-child cross-axis override)

Per-child, explicit axis (class goes on the **child**, resolves against the parent):

| Class | row | col | grid / stack |
|---|---|---|---|
| `.self-start-x` / `.self-center-x` / `.self-end-x` | auto margin (inline) | align-self | justify-self |
| `.self-start-y` / `.self-center-y` / `.self-end-y` | align-self | auto margin (block) | align-self |

On a container's main axis there is no `*-self` property, so these fall back to auto margins — they absorb the free space, which also shifts siblings. On the cross axis and in grid/stack they place only that child.

### Sizing

| Class | Effect |
|---|---|
| `.grow` / `.grow-2` / `.grow-3` | `flex-grow: 1/2/3` (= elm-ui `fill`/`fillPortion`) |
| `.grow-0` | `flex-grow: 0` |
| `.shrink` / `.shrink-0` | shrink toggle |
| `.full` | fills main axis. row→width, col→height, grid→width (compound only) |
| `.w-full` / `.w-auto` | flat width |
| `.h-full` / `.h-auto` / `.h-screen` | flat height (`100svh`) |
| `.w-fit` / `.w-max` / `.w-min` | intrinsic width (hug content) |
| `.h-fit` / `.h-max` / `.h-min` | intrinsic height (hug content) |

### Grid tracks and placement

Axis-symmetric, `-x` = columns (inline), `-y` = rows (block) — the same mapping the `-x` / `-y` alignment utilities use inside a grid.

| | x (columns) | y (rows) |
|---|---|---|
| Parent tracks | `.cols-1` … `.cols-12` | `.rows-1` … `.rows-6` |
| Child span | `.span-x-1` … `.span-x-12` | `.span-y-1` … `.span-y-6` |
| Child start line | `.from-x-1` … `.from-x-13` | `.from-y-1` … `.from-y-7` |

```html
<div class="grid cols-12 gap-md">
  <div class="span-x-8">span 8</div>
  <div class="col gap-sm span-x-4">a flex column spanning 4</div>
  <div class="from-x-9 span-x-4">columns 9–12</div>
</div>
```

Row scales stop at 6 — deep explicit row grids are rare, and `.rows-*` tracks are `1fr`, so they only divide evenly when the grid has a definite height (`h-full`, `h-screen`, or a spanning parent). Without one, every row takes the height of the tallest content. Row-spanning children don't need `.rows-*` at all: implicit auto rows are what the subgrid pattern below wants.

Child utilities deliberately avoid a `col-` prefix — `.col` is the flex column primitive, so `.col.col-span-4` would read as one system when it's two. `.from-x-*` rather than `.start-*` keeps clear of the `.start-x` / `.start-y` alignment pair.

### Subgrid

`.subgrid-x` / `.subgrid-y` — the child adopts the parent grid's tracks on that axis instead of defining its own, so content inside sibling children lines up.

```html
<div class="grid auto-fit gap-md">
  <article class="grid span-y-3 subgrid-y gap-sm">
    <h3>Title</h3>
    <p>Body of any length</p>
    <footer>Footer</footer>
  </article>
  <!-- more cards — every title, body and footer aligns across the row -->
</div>
```

Two rules to keep in mind:

- Only the tracks the element **spans** are inherited, so `.subgrid-y` needs a `.span-y-*` (and `.subgrid-x` a `.span-x-*` wider than one column) to do anything.
- Gaps come from the parent. A `gap-*` on the child overrides the gutters for its own subgridded axis — so apply it **uniformly across siblings**. Give one card a different gap than its neighbours and its content is inset differently inside the shared tracks, which undoes the alignment you added subgrid for.

### Masonry

`.masonry` — variable-height items packed into columns, built on CSS multicol (`column-width` + `break-inside: avoid`). Column count is intrinsic by default, using the same `--clay-min-col-size` threshold as `.grid.auto-fit`, so `.masonry` alone is responsive. Pin a count with `.cols-1` … `.cols-12` (responsive prefixes work: `.cols-1 md:cols-3`).

```html
<div class="masonry gap-md cols-1 md:cols-3">
  <img src="a.jpg"><img src="b.jpg"><img src="c.jpg">
</div>
```

Media needs `img { max-width: 100% }` from your own CSS — Clay ships no reset, and an image at natural width overflows its column instead of shrinking to it.

**Order is column-major.** Items fill column 1 top-to-bottom, then column 2 — not left-to-right across a row. Use it for galleries and card walls, not for content where sequence matters.

Spacing: `gap-*`, `gap-x-*` and `gap-y-*` all work as usual. Multicol only honours `column-gap` and has no row spacing at all, so on `.masonry` the whole family is remapped onto `--clay-masonry-gap-x` / `--clay-masonry-gap-y`, which drive the column gap and a `margin-block-end` on each child. Both default to `--clay-gap-md`. Consequence of the child margin: each column carries a trailing gap at its foot, so the container is one gap taller than its content. Compensating with a negative margin would corrupt the parent's own gap, so Clay leaves it.

The tokens inherit rather than being declared on `.masonry`, so a nested masonry picks up the outer gap unless it sets its own `gap-*`.

Two things that don't carry over from `.grid`: `--clay-min-col-size` must be a length here (`column-width` rejects percentages — a `%` value collapses the masonry to one column), and the alignment utilities (`.center-x`, `.start-y`, …) are no-ops, since multicol has nothing to align.

**Vertical gap needs a layered reset.** Child margin is the only vertical spacing mechanism multicol offers, so an *unlayered* `* { margin: 0 }` — the usual reset one-liner — outranks Clay's layered rule and flattens the rows (columns still space, since that's `column-gap`). Put your reset in the `reset` layer, which is what Clay's cascade contract expects anyway:

```css
@import url("your-reset.css") layer(reset);
/* or, for inline rules */
@layer reset {
  * { margin: 0; padding: 0; box-sizing: border-box; }
}
```

Alternatively set the child margin yourself in unlayered CSS: `.masonry > * { margin-block-end: var(--clay-masonry-gap-y, 1rem); }`. This constraint disappears on the native path below, which uses real `gap`.

**Native masonry upgrade.** Multicol is the floor, not the ceiling. A `@supports (grid-template-rows: masonry)` block swaps `.masonry` to real grid masonry in engines that have it — row-major order, actual `row-gap`, no trailing column margin. Same classes either way, nothing to opt into.

The query deliberately tests only the WebKit `grid-template-rows: masonry` value, which is masonry-specific. `item-flow: row collapse` — the CSSWG unification of that and Chrome's `display: masonry` — is declared inside the block but not queried: it's a general item-wrapping shorthand, so an engine that ships it for flex before implementing grid masonry would pass a parse test and render a rigid row grid. Such engines stay on the multicol floor, which is the safe outcome.

Today the fast path is flag-gated or unshipped in most of Clay's targets — write for the multicol behaviour and treat the grid path as a bonus.

### Row

`.wrap` — `flex-wrap: wrap`

### Overflow

`.clip` / `.clip-x` / `.clip-y` (= hidden) · `.scroll` / `.scroll-x` / `.scroll-y` (= auto)

### Positioning

`.abs` · `.rel` · `.center` (standalone grid centering) · `.abs.center` (centered in positioned ancestor)

Insets (pair with `.abs`): `.inset-top` · `.inset-right` · `.inset-bottom` · `.inset-left` · `.inset` (all four)

### Visibility

`.hide` (`display: none`) · `.show` (`display: revert-layer` — restores primitive display)

Pattern: `<div class="row hide md:show">` → hidden mobile, row layout md+.

### Aspect ratio

`.aspect-square` (1/1) · `.aspect-video` (16/9) · `.aspect-photo` (4/3)

### Shell (full-viewport frame)

`.shell` — `min-block-size: 100svh` plus a row template picked by child count, so the content track fills the viewport and header/footer hug their content:

| Children | Template |
|---|---|
| 1 | `1fr` — the only child fills |
| 2 | `auto 1fr` — header, main |
| 3 | `auto 1fr auto` — header, main, footer |
| 4+ | `auto 1fr auto`, extras fall through to `grid-auto-rows: auto` |

```html
<body class="shell">
  <header>…</header>
  <main class="page page-md">…</main>
  <footer>…</footer>
</body>
```

**On `<body>`, `.shell` assumes `margin: 0`.** Clay ships no reset, and the UA's default 8px body margin added to `100svh` produces a permanent vertical scrollbar. Pair it with [wedge](https://github.com/web-pottery/wedge) in the `reset` layer (see [Cascade Layers](#cascade-layers)) or zero the margin yourself.

### Page (centered pane + bleed)

`.page` — centered content pane with responsive gutters. Implemented as a 3-track grid (`gutter | content | gutter`); children flow in the center column by default.

Max-width: set `--clay-max` (default `100%`) or apply a preset — `.page-xs` (640px) · `.page-sm` (768px) · `.page-md` (1024px) · `.page-lg` (1280px) · `.page-xl` (1536px).

Gutters scale with viewport (1rem default → 2rem at sm → 4rem at lg) using the `$gap-scale` steps. Override per-page with `--clay-gutter`, or pin one with a utility — `.gutter-0` · `.gutter-xs` · `.gutter-sm` · `.gutter-md` · `.gutter-lg` · `.gutter-xl`. Utilities take responsive prefixes, so `.gutter-0 md:gutter-md` opts out of gutters on small screens without hand-written media queries.

Bleed (direct `.page` children only):

- `.bleed` — full-bleed, edge-to-edge
- `.bleed-left` — extends left through gutter
- `.bleed-right` — extends right through gutter

```html
<main class="page page-md">
  <p>Constrained content.</p>
  <img class="bleed" src="hero.jpg">
  <p>Back to constrained.</p>
</main>
```

### Container queries

`.cq` — establishes a query container (`container-type: inline-size`). Descendants then use `cq-xs:` / `cq-sm:` / `cq-md:` / `cq-lg:` prefixes to respond to the container's width. Anonymous container — queries resolve against the nearest ancestor query container (any element with `container-type` set).

`.cq-2d` — queries both width and height (`container-type: size`). Requires an explicit height on the element, otherwise height-based queries silently fail. Default to `.cq` unless height queries are actually needed.

## Build

```bash
pnpm run build        # clay.css (expanded) + clay.min.css (compressed)
pnpm run build:dev    # clay.css with embedded source map
pnpm run dev          # watch mode with embedded source map
pnpm run lint         # stylelint against browserslist targets
```

`clay.css` and `clay.min.css` are committed build output — SCSS is the source of truth. CI rebuilds and fails on any diff, so always run `pnpm run build` before committing.

## Browser Support

Clay targets evergreen browsers only:

- Chrome / Edge ≥ 129
- Safari ≥ 18
- Firefox ≥ 125

Legacy mobile browsers (UC, Opera Mini, KaiOS) explicitly excluded. Chrome 109 — the frozen Windows 7/8.1 build that the `>0.5%` usage query would otherwise pull in — is excluded too; it predates subgrid. Full target list in `package.json` under `browserslist`.

Run `pnpm run lint` to verify CSS output against target browsers via `stylelint-no-unsupported-browser-features`.
