# Hugo Igloo

![Igloo logo](static/images/theme.png)

This is a template for creating a website theme for the [Hugo](https://gohugo.io/) static site generator.

![Alt text](images/landing.png)
![Alt text](images/blog.png)

## Getting Started

To get started, clone this repository and modify the files in the `layouts` and `static` directories to create your own custom theme.

### Your own favicon

Having an icon sumbolising your webpage is an important factor for modern websites.
To add yout own, use the [realfavicongenerator](https://realfavicongenerator.net/)
to generate icons. Download your icon bundle,
and place replace `static/favicon/` with the extracted folder.

## Hugo version

Requires Hugo **extended** 0.154.5 or newer. CI builds the example site on
that version and on current Hugo on every change, so the floor is tested
rather than asserted. Building on 0.154.5 means the theme uses a few APIs
that current Hugo marks deprecated (`site.Data`, `site.Languages`,
`.Language.LanguageName`); they still work, and the warnings are the price of
not stranding sites on older Hugo.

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

## Usage

To use your custom theme with Hugo, copy the theme directory to the `themes` directory of your Hugo site. Then, set the `theme` parameter in your site's configuration file to the name of your custom theme.

## Contributing

If you find a bug or have a feature request, please open an issue on the [GitHub repository](https://github.com/drmowinckels/hugo-igloo). Pull requests are also welcome!

## License

This project is licensed under the [MIT License](LICENSE).
