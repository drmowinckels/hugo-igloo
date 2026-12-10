# Changelog

Notable changes per release. This project follows
[semantic versioning](https://semver.org/).

## [1.0.0] — 2026-12-10

First release prepared for public use. Everything below is relative to the
theme's previous unversioned state, so sites already using it should read the
breaking changes first.

### Breaking

- **`aesthetics.highightStyle` is gone.** Syntax highlighting is Hugo's
  Chroma at build time instead of highlight.js from a CDN. Sites must set
  `[markup.highlight] noClasses = false`; without it Chroma writes inline
  styles and the theme's palette is ignored.
- **Requires Hugo extended 0.158.0 or newer**, tested in CI on that version
  and the latest.
- **The `math` front matter flag is gone.** KaTeX loads on any page whose
  source contains maths. `math: false` still opts a page out.
- **Site-level `[[params.social]]` now renders** in the footer, and
  `showRSSButton` now does something. Both were previously read by nothing.
- **`params.analytics.plausible` is implemented.** A site with
  `domain` configured starts loading Plausible, which it did not before.
- **UIkit is imported component by component.** Any UIkit class the theme
  does not itself use now has no CSS; add the `@import` to
  `assets/igloo-site.scss`.
- The per-palette demo builds under `public/themes/<name>/` are gone,
  replaced by an in-page palette switcher. Links to those URLs will 404.

### Added

- Dark mode, following `prefers-color-scheme`, with a navbar toggle that
  remembers a choice and is applied before first paint.
- A palette switcher: every preset in `data/colors.yaml` as a `[data-preset]`
  block, behind `aesthetics.presetPreview`. Replaces building the site once
  per palette.
- Colour scheme toggle, prev/next post navigation, a sticky contents rail,
  and a related-posts rail.
- Mermaid diagrams, KaTeX maths, and a `callout` shortcode.
- Multilingual strings for German, Spanish, French, Norwegian and Portuguese.
- Hugo Modules support (`go.mod`).

### Changed

- Colours are `--ig-*` custom properties derived from one configured colour.
  Fill and text pairs are computed from measured contrast, so no palette can
  produce unreadable text — asserted at build time.
- The horizontal timeline is a native scroll container rather than a
  JavaScript slider, so trackpad, touch and keyboard scrolling work.
- CSS is 273KB → 110KB raw, 18.8KB gzipped.
- Fonts are self-hosted and preloaded; images are processed to WebP with
  intrinsic dimensions.

### Fixed

- SVG page images, logos and favicons failed the entire build. Every image
  method call is now guarded.
- `single.html` left a `<div>` unclosed, and crashed on root-level pages.
- The language switcher offered a dropdown containing only the current page,
  so untranslated pages were a dead end.
- The navbar left tags unclosed for a one-item menu.
- Background images used absolute URLs, so a site served from a different
  host than it was built for showed no thumbnails.
- `skeet` failed the build whenever Bluesky was unreachable; it degrades to a
  link now.
- One unreachable remote `image:` failed the build.
- Accessibility: 100 on every example page, in both colour schemes and all
  fourteen palettes. Previously 88–98.

[1.0.0]: https://github.com/drmowinckels/hugo-igloo/releases/tag/v1.0.0
