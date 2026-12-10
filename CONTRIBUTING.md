# Contributing

Thanks for looking. Bug reports are as useful as pull requests.

## Running the theme

The theme has no build step — no npm, no bundler. You need
[Hugo extended](https://gohugo.io/installation/) 0.158.0 or newer, and
nothing else.

```bash
git clone https://github.com/drmowinckels/hugo-igloo.git
cd hugo-igloo/exampleSite
hugo server --themesDir ../..
```

The example site is not a demo bolted on afterwards — it is the test suite.
Every template, shortcode, render hook and parameter the theme supports is
exercised by something in `exampleSite/content/`. If you add a feature and
nothing in there reaches it, it is untested.

Two pages are there specifically for that:

- `blog/kitchen-sink/` — every markdown construct, shortcode and render hook
- `styleguide/` — every component side by side, for checking contrast and
  dark mode in one screenshot

## What CI checks

A green build is not the bar. `.github/workflows/build_all.yaml` also runs:

- the example site on the oldest supported Hugo **and** the latest, failing
  if either emits a deprecation warning
- all fourteen palettes in `data/colors.yaml`, because the `[data-preset]`
  blocks do not exercise the colour derivations that `design` does
- `presetPreview` off, the giscus branch, and an SVG logo — configurations
  the default build never reaches
- greps over the built HTML for the markup that has no other check

There is also a build-time assertion in `assets/igloo-site.scss`: if any
palette produces a fill whose text contrast drops below 4.5:1, the build
fails with the measured ratio. A new palette has to be readable to merge.

## Before you open a pull request

- Run `hugo server --themesDir ../..` from `exampleSite/` and look at the
  page you changed, in **both** colour schemes and at a phone width.
- If you added a template, shortcode or parameter, add something to
  `exampleSite/content/` that renders it.
- If you added a UIkit component, add its `@import` to section 3 of
  `assets/igloo-site.scss`. The framework is imported component by component,
  so anything not listed there has no CSS.
- Write colours as `--ig-*` tokens, never as raw SCSS colours. That is what
  makes dark mode and the palette presets work without per-component
  overrides.

## Things worth knowing

- **One `return` per partial.** Hugo rejects a second one, including in an
  `else` branch, with a confusing arity error.
- **SVGs are `ResourceType: image` but support none of Hugo's image
  methods.** `.Width`, `.Height`, `.Resize`, `.Fill` and `.Process` all fail
  the entire build on one. Guard with `ne .MediaType.SubType "svg"`, and note
  that Go's `and` evaluates every argument, so the guard has to come first or
  be its own condition.
- **Hugo's `default` evaluates both arguments.** `.Params.x | default
.File.Y` still dereferences `.File`, which is nil for generated pages.
