# Clay - Composable Layout Engine

A minimal CSS layout utility framework. Flexbox rows/columns, 12-column grid, responsive prefixes. Nothing else.

## Philosophy

Clay handles **layout** — the spatial relationship between elements. Not how elements look internally.

**Parent-owned spacing via `gap` only.** No margin utilities, no padding utilities. Spacing between children is controlled by the parent through `gap`. This eliminates margin collapsing, removes directional ambiguity, and means spacing decisions live in one place — the container — not scattered across children.

**Why no margin?** Margin creates invisible coupling between siblings. It collapses unpredictably, depends on context, and forces children to know about their surroundings. Gap doesn't have these problems.

**Why no padding?** Padding is internal to an element — it's styling, not layout. A card's internal padding is the card's concern, not the layout system's. Use your own CSS for padding.

If you need spacing that isn't gap, you're styling, not laying out. That's intentional — Clay stays small by drawing a clear line.

## Browser Support

Clay targets evergreen browsers only:

- Chrome / Edge ≥ 129
- Safari ≥ 18
- Firefox ≥ 125

Legacy mobile browsers (UC, Opera Mini, KaiOS) explicitly excluded. Full target list in `package.json` under `browserslist`.

Run `bun run lint` to verify CSS output against target browsers via `stylelint-no-unsupported-browser-features`.
