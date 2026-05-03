# Clay - Composable Layout Engine

A minimal CSS layout utility framework. Flexbox rows/columns, 12-column grid, responsive prefixes. Nothing else.

## Philosophy

Clay handles **layout** — the spatial relationship between elements. Not how elements look internally.

**Parent-owned spacing via `gap` only.** No margin utilities, no padding utilities. Spacing between children is controlled by the parent through `gap`. This eliminates margin collapsing, removes directional ambiguity, and means spacing decisions live in one place — the container — not scattered across children.

**Why no margin?** Margin creates invisible coupling between siblings. It collapses unpredictably, depends on context, and forces children to know about their surroundings. Gap doesn't have these problems.

**Why no padding?** Padding is internal to an element — it's styling, not layout. A card's internal padding is the card's concern, not the layout system's. Use your own CSS for padding.

If you need spacing that isn't gap, you're styling, not laying out. That's intentional — Clay stays small by drawing a clear line.

## Smart Defaults

Clay handles common flex/grid quirks for you, so you don't need to know about them:

**Auto min-size on flex/grid children.** Default `min-width: auto` causes overflow when content exceeds allocated space (long text breaks `text-overflow: ellipsis` inside flex containers). Clay auto-applies `min-width: 0` and `min-height: 0` to all direct children of `.row`, `.col`, and `.grid`. Just works.

**Context-aware classes.** Some utilities adapt to the layout primitive they sit on:

- `.full` — fills the main axis. On `.row` → `width: 100%`. On `.col` → `height: 100%`. On `.grid` → `width: 100%`. Must be combined with a layout primitive class; standalone `.full` has no effect.
- `.center-x` / `.center-y` — center along an axis regardless of whether the parent is row, column, or grid. Clay picks the right CSS property (`justify-content`, `align-items`, or `justify-items`) based on the parent.

The rule: you say what you want, Clay picks the right CSS.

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

External resets pair into the reset layer:

```css
@import url("wedge.css") layer(reset);
```

## Browser Support

Clay targets evergreen browsers only:

- Chrome / Edge ≥ 129
- Safari ≥ 18
- Firefox ≥ 125

Legacy mobile browsers (UC, Opera Mini, KaiOS) explicitly excluded. Full target list in `package.json` under `browserslist`.

Run `bun run lint` to verify CSS output against target browsers via `stylelint-no-unsupported-browser-features`.
