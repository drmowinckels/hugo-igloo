# Igloo

A Hugo theme for personal sites, built around geometric image previews and a
palette that derives itself from a single colour.

![Igloo](images/screenshot.png)

**[Live demo](https://drmowinckels.io/hugo-igloo/)**

- **Accessible by default.** 100 on Lighthouse accessibility across the example
  site, in both colour schemes and all fourteen palettes. Colour pairs are
  computed from measured contrast, so no palette can produce unreadable text.
- **Dark mode** that follows the system and a toggle that remembers a choice,
  applied before first paint so the page never flashes the wrong scheme.
- **One colour in, a whole palette out.** Every colour is a `--ig-*` custom
  property derived from `aesthetics.primary`, or one of fourteen named presets.
- **Six image shapes** — square, circle, bevel, rabbet, hexagon, octagon.
- **Section types** for blogs, grids, sliders and timelines, composable on the
  home page.
- **Syntax highlighting, maths and diagrams** — Chroma at build time, KaTeX and
  Mermaid loaded only on pages that use them.
- **Multilingual**, with translations for English, Norwegian, German, Spanish,
  French and Portuguese.
- No build step for you: no npm, no bundler. Hugo extended is the only
  requirement.

## Install

Pick one. Hugo Modules is the least painful to update.

**Hugo Modules**

```bash
hugo mod init github.com/you/your-site
hugo mod get github.com/drmowinckels/hugo-igloo
```

```toml
# hugo.toml
[module]
  [[module.imports]]
    path = "github.com/drmowinckels/hugo-igloo"
```

**Git submodule**

```bash
git submodule add https://github.com/drmowinckels/hugo-igloo.git themes/hugo-igloo
```

```toml
# hugo.toml
theme = "hugo-igloo"
```

**Download** the repository into `themes/hugo-igloo/` and set `theme` the same
way.

## Quick start

The fastest route is to copy the example site and edit it:

```bash
cp -r themes/hugo-igloo/exampleSite/* .
hugo server
```

A minimum configuration of your own:

```toml
theme = "hugo-igloo"

[markup.highlight]
  noClasses = false            # required, see Syntax highlighting below

[params.aesthetics]
  primary = "#0c8bac"          # or: design = "mint"
  logo    = "logo.png"         # in assets/
  favicon = "favicon.png"      # in assets/
```

Everything else has a default. The sections below cover the rest.

## Hugo version

Requires Hugo **extended** 0.158.0 or newer. CI builds the example site on
that exact version and on the latest release on every change, and fails if
the build emits a single deprecation warning — so the floor is tested, not
asserted, and the theme will not break when Hugo removes an API it relies on.

## Required site configuration

### Syntax highlighting

Code blocks are highlighted at build time by Hugo's own Chroma, not by
highlight.js in the browser. The `aesthetics.highightStyle` parameter is gone;
configure Chroma instead:

```toml
[markup.highlight]
  style = "github"   # https://xyproto.github.io/splash/docs/
  noClasses = false  # required: the theme ships the class-based stylesheet
```

The theme's stylesheet (`assets/igloo-chroma.scss`) carries both a light and a
dark variant. To change the palette, regenerate it:

```bash
hugo gen chromastyles --style=<light-style> > light.css
hugo gen chromastyles --style=<dark-style>  > dark.css
```

and paste the rules into the corresponding blocks of `igloo-chroma.scss`.

### Maths

KaTeX loads on any page whose source contains maths. There is no front
matter flag: the detection and the renderer are driven by the same four
delimiter pairs, so a flag could only ever force in a library with nothing to
do, or exclude a page that genuinely has maths on it. An inline `$...$` span
has to contain a TeX character to count, so prose like "$5 and $10" does not
trigger it.

Goldmark's passthrough extension must be enabled so the delimiters survive to
the HTML:

```toml
[markup.goldmark.extensions.passthrough]
  enable = true
  [markup.goldmark.extensions.passthrough.delimiters]
    block  = [['\\[', '\\]'], ['$$', '$$']]
    inline = [['\\(', '\\)'], ['$', '$']]
```

### Diagrams

Fenced ```` ```mermaid ```` blocks render client side. Mermaid is only fetched
on pages that contain one.

## Comments

Set `params.giscus.repo` (plus `repo_id`, `category_id`) to enable giscus. If
you leave `params.giscus.theme` unset the theme compiles
`assets/igloo-giscus.scss` into its own stylesheet and hands giscus that URL,
so the comment box picks up your colour scheme. Set `theme` to `light`,
`dark` or a URL of your own to override it.

Disqus works through Hugo's built-in template: set
`services.disqus.shortname`.

## Analytics

Both are off unless configured, and neither loads any script when unset.

```toml
[params]
  clicky = "123456"              # Clicky site id
  [params.analytics.plausible]
    domain = "example.com"
    # src  = "https://plausible.io/js/script.js"   # self-hosted override
```

## Footer links

```toml
[params]
  showRSSButton = true           # RSS link in the footer

  [[params.social]]
    url       = "https://github.com/you"
    icon      = "github"
    icon_pack = "fab"            # omit to use a UIkit icon instead
    text      = "GitHub"         # the accessible name
```

Page-level `social_media` in front matter uses the same shape but takes
`link` instead of `url`; both spellings are accepted.

## Home page sections

A section appears on the home page when its `_index.md` sets `home: true`.
`home` is a boolean — the partial that renders it comes from the section's
`type`, which defaults to the section name, so a `blog` section is rendered
by `layouts/partials/home/blog.html`. Set `home_title: false` to suppress the
section wordmark.

## Colours and dark mode

Every colour in the theme comes from a `--ig-*` custom property defined in
`assets/igloo-site.scss`, derived from the single `aesthetics.primary` colour
(or a named `aesthetics.design` preset). Dark mode is a swap of those tokens,
so new components inherit it for free as long as they are written against the
tokens rather than against raw colours.

Dark mode follows `prefers-color-scheme` until the visitor chooses for
themselves with the toggle in the navbar, which sets `data-theme` on `<html>`
and remembers the choice in `localStorage`. Clearing that key returns the
site to following the system.

The preference is applied by a small inline script that is the first thing in
`<head>`, before the stylesheet. That placement is the point: deferring it
would paint the page in the system scheme and then flip it.

## Previewing the colour presets

`data/colors.yaml` holds fourteen palettes. Setting

```toml
[params.aesthetics]
  presetPreview = true
```

emits each one as a `:root[data-preset="<name>"]` block alongside the
configured palette, in both colour schemes. Setting `data-preset` on `<html>`
then repaints the whole page — background, banner, fills, links, the lot —
because every colour in the theme is a `--ig-*` token.

The example site uses this for its colour-scheme gallery: each slider card is
a button that sets the attribute, remembers the choice in `localStorage` and
clears it when you press the active one again. This replaces the old process
of building the whole site once per palette into `public/themes/<name>/`;
there is one build now, and the preview is a CSS class flip.

The token values a preset produces are identical to those of a site built
with `design = "<name>"`, so a preview is not an approximation.

Leave `presetPreview` off for a real site — it is about 4KB gzipped of
palettes you will not use.

## Content Security Policy

The theme uses two inline `<script>` blocks — the colour-scheme preference in
`<head>` and the palette switcher — plus an inline `onload` on the KaTeX tag.
Under a strict CSP they are blocked silently: the page paints in the system
scheme, the toggle does nothing and maths never typesets. A site serving a CSP
needs hashes or a nonce for those three, and `cdn.jsdelivr.net` in
`script-src`/`style-src` if it uses maths or diagrams.

## Adding UIkit components

`assets/igloo-site.scss` imports UIkit component by component rather than the
whole framework, and `layouts/partials/head/js.html` loads `uikit-core` with
`slider`, `filter` and `parallax` pulled in per page. If you use a UIkit
component the theme does not already use:

1. add its `@import` to section 3 of `assets/igloo-site.scss`;
2. if its JavaScript is not in `uikit-core`, set
   `{{ page.Store.Set "uikit-<name>" true }}` in your template and add the name
   to the list in `layouts/partials/footer.html`.

## Configuration reference

Every parameter the theme reads. Anything not listed here is not read.

### `[params.aesthetics]`

| Key | Default | What it does |
|---|---|---|
| `primary` | — | The one colour everything else derives from. Overrides `design`. |
| `design` | `icicle` | A named palette from `data/colors.yaml`: ash, barbie, dune, icicle, mint, moss, paper, plum, poppy, pumpkin, teal, violet, vlad, water. |
| `secondary` | derived | Used for inline code. Derived from `primary` if unset. |
| `emphasis` | derived | Fill for cards and timeline entries. Derived from `primary` if unset. |
| `logo` | — | Path in `assets/`. Used in the navbar, the home hero and as the fallback page image. |
| `favicon` | `favicon.png` | Path in `assets/`. SVG is passed through; raster is resized. |
| `thumbShape` | `square` | `square`, `circle`, `bevel`, `rabbet`, `hexagon` or `octagon`. |
| `customSass` | — | List of SCSS files in `assets/`, concatenated before the theme's own. Set UIkit variables here. |
| `presetPreview` | `false` | Emit every palette as a `[data-preset]` block so the slider swatches can repaint the page. Adds ~4KB gzipped. |

### `[params]`

| Key | Default | What it does |
|---|---|---|
| `author` / `name` | site title | Footer copyright, citation block, OG author. |
| `subtitle` | — | Home hero strapline and the fallback meta description. |
| `dateFormat` | `Jan 02, 2006` | Go time layout used everywhere a date is shown. |
| `showRSSButton` | `false` | RSS link in the footer. |
| `clicky` | — | Clicky site id. No script is emitted unless set. |
| `footerSection.content` | — | Markdown shown in the footer. |

### Analytics, comments, social

```toml
[params.analytics.plausible]
  domain = "example.com"
  # src  = "https://plausible.io/js/script.js"   # self-hosted override

[params.giscus]        # repo is the switch; see Comments above
  repo = "you/your-repo"
  repo_id = "..."
  category = "Comments"
  category_id = "..."
  # theme = "light"    # omit to use the theme's generated giscus palette

[[params.social]]      # footer icons; page front matter uses `link` not `url`
  url       = "https://github.com/you"
  icon      = "github"
  icon_pack = "fab"    # omit for a UIkit icon
  text      = "GitHub" # the accessible name
```

Icons available with `icon_pack`: `mastodon`, `github`, `linkedin`,
`stack-overflow`, `orcid`, `researchgate`, `creative-commons`,
`creative-commons-by`, `creative-commons-sa`, `copyright`, `sun`, `moon`.
Anything else warns at build time and falls back to a UIkit icon.

### Page front matter

| Key | What it does |
|---|---|
| `image` | Lead image, card thumbnail and OG image. A page resource, or a URL. |
| `image_alt` | Alt text for it. Without this the image is treated as decorative. |
| `subtitle` | Standfirst under the title. |
| `summary` | Lead paragraph. Falls back to Hugo's generated summary in listings. |
| `description` / `seo` | Meta and OG description. `seo` wins. |
| `author` | Overrides the site author for this page. |
| `doi` | Adds a DOI to the citation block. |
| `toc` | `false` to suppress the contents rail. Default on. |
| `social_media` | List of `{link, icon, icon_pack, text}` shown beside the lead image. |
| `redirect` | With `type: redirect`, forwards to this URL. |
| `color` | Slider cards only: the swatch colour. |
| `preset` | Slider cards only: which palette the swatch previews. |

Maths needs no flag — KaTeX loads on any page whose source contains it.

### Section front matter (`_index.md`)

| Key | What it does |
|---|---|
| `home` | `true` puts this section on the home page. The partial comes from the section's `type`. |
| `home_title` | `false` suppresses the section wordmark on the home page. |
| `n_posts` | How many entries the home page shows. |
| `related` | `true` adds the related-posts rail to each page in the section. |
| `citation` | `false` removes the citation block. Default on. |
| `comments` | `false` removes comments. Default on. |
| `data` | Timeline sections: a JSON file of entries, as a page resource. |
| `height.image` / `height.slider` | Slider sections: pixel heights. |

## Contributing

Bug reports and pull requests are welcome — see
[CONTRIBUTING.md](CONTRIBUTING.md) for how to run the example site and what CI
checks. [CHANGELOG.md](CHANGELOG.md) records what changed between releases.

## Credits

Fonts [Outfit](https://fonts.google.com/specimen/Outfit) and
[Newsreader](https://fonts.google.com/specimen/Newsreader), both SIL Open Font
License, vendored into the theme. Layout components from
[UIkit](https://getuikit.com/) (MIT), imported component by component.

## License

[MIT](LICENSE.md).
