# Changelog

All notable changes to Clay are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-06

The first published version. Everything below is the work leading up to it; since nothing had shipped to a registry before, the breaking renames are listed under Changed rather than warranting a major bump.

### Added

- Layout primitives: `.row`, `.col`, `.grid`, `.stack` (z-axis, children share one grid cell), `.shell` (full-viewport frame, row template picked by child count), `.page` (centered pane with gutters plus `.bleed` / `.bleed-left` / `.bleed-right`)
- Intrinsic grids: `.grid.auto-fit` / `.grid.auto-fill`, tuned by `--clay-min-col-size`
- Grid placement: `.cols-1`…`.cols-12`, `.span-1`…`.span-12`, `.from-1`…`.from-13`
- Gap: `.gap-0` and `.gap-xs`…`.gap-xl`, plus per-axis `.gap-x-*` / `.gap-y-*`
- Alignment: axis-based `.center-x` / `.center-y` / `.start-x` / `.start-y` / `.end-x` / `.end-y`, resolved against the parent primitive; `.between`, `.stretch`
- Per-child placement: cross-axis `.self-start` / `.self-center` / `.self-end`, and explicit-axis `.self-*-x` / `.self-*-y` which fall back to auto margins on a container's main axis
- Sizing: `.grow` / `.grow-0` / `.grow-2` / `.grow-3`, `.shrink` / `.shrink-0`, context-aware `.full`, flat `.w-full` / `.w-auto` / `.h-full` / `.h-auto` / `.h-screen`, intrinsic `.w-fit` / `.w-max` / `.w-min` and `.h-` equivalents
- Overflow: `.clip` / `.clip-x` / `.clip-y`, `.scroll` / `.scroll-x` / `.scroll-y`
- Positioning: `.abs`, `.rel`, `.center`, `.abs.center`, and `.inset-top` / `.inset-right` / `.inset-bottom` / `.inset-left` / `.inset`
- Visibility: `.hide` and `.show`, the latter using `revert-layer` so it restores a primitive's own display rather than hardcoding `block`
- Aspect ratio: `.aspect-square`, `.aspect-video`, `.aspect-photo`
- Container queries: `.cq` / `.cq-2d` containers and the `cq-xs:` / `cq-sm:` / `cq-md:` / `cq-lg:` prefix set, covering the same utilities as the viewport prefixes
- Page gutter utilities `.gutter-0` / `.gutter-xs`…`.gutter-xl`, so gutters can change at a breakpoint without a hand-written media query
- Cascade layers `reset` → `base` → `utilities`
- Compile-time configuration via `!default` Sass variables, and runtime retheming via `--clay-*` custom properties
- Smart default: `min-width: 0` / `min-height: 0` on direct children of every flex/grid primitive, applied through `:where()` so it costs no specificity
- Minified output `clay.min.css`
- Browser-support linting through `stylelint-no-unsupported-browser-features` against the `browserslist` targets
- Automated releases — publishing a GitHub Release triggers `npm publish` through npm trusted publishing (OIDC), with the tag checked against `package.json` first

### Changed

- **Breaking:** grid child utilities renamed `.col-span-N` → `.span-N` and `.col-start-N` → `.from-N`. `.col.col-span-4` read as one system when it is two, and `start-*` collided with the `.start-x` / `.start-y` alignment pair.
- **Breaking:** intrinsic grid modes renamed `.fit` → `.auto-fit` and `.fill` → `.auto-fill`. Three classes one letter apart (`fit`, `fill`, `full`) carried three unrelated meanings; the new names match the CSS keywords they emit.
- **Breaking:** `.container` replaced by `.page`, a 3-track grid that provides full-bleed children for free.
- `--clay-min-col-size` is now emitted as a real token in `:root` instead of living only as an inline `var()` fallback.
- Toolchain moved from Bun to pnpm, with Node and pnpm versions pinned in `mise.toml`.

### Removed

- **Breaking:** the bundled reset. Clay is layout only; it still declares the `reset` cascade layer to reserve the slot for an external reset such as [wedge](https://github.com/web-pottery/wedge). The opinionated `body` rule the reset carried is now the opt-in `.shell` primitive.
