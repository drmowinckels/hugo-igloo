---
title: Kitchen sink
date: 2024-03-14
doi: 10.5281/zenodo.0000000
author: "Hugo Igloo"
subtitle: Every markdown feature the theme renders, on one page
image_alt: A penguin in a striped scarf, the Igloo theme mascot
seo: A single post exercising every render hook, shortcode and markdown construct the Igloo theme supports.
toc: true
tags:
    - igloo
    - hugo
categories:
    - blog
social_media:
    - icon: "github"
      link: https://github.com/drmowinckels/hugo-igloo
      text: GitHub repository for the Igloo theme
---

This post exists so that every render hook, shortcode and markdown construct the
theme supports is visible in one place. If something here looks wrong, the theme
is wrong.

## Headings

The heading below each start a level deeper, so heading order can be checked.

### Third level

#### Fourth level

##### Fifth level

###### Sixth level

## Text and inline marks

Body copy with **bold**, *italic*, ***bold italic***, ~~strikethrough~~,
`inline code`, a [link to an internal page](/about/) and a
[link to an external site](https://gohugo.io). Links inside a paragraph must be
distinguishable without relying on colour alone.

A very long unbroken URL, to check wrapping:
<https://example.com/a/very/long/path/that/keeps/going/and/going/and/should/not/overflow/its/container/at/any/viewport/width>

Footnotes work too.[^1]

[^1]: And this is the footnote body, rendered at the bottom of the page.

## Lists

Unordered, with nesting:

- Arctic char
- Capelin
    - Polar cod
    - Greenland halibut
        - Lumpsucker
- Snow crab

Ordered:

1. Pack the sled
2. Check the ice
3. Set off

Definition-style, via a description list:

Igloo
: A shelter built from blocks of snow.

Firn
: Granular snow, part-way to glacier ice.

## Quotes

> A blockquote, used for pull quotes and citations.
>
> — Someone, somewhere

## Code

Inline `hugo server --disableFastRender`, and fenced blocks with syntax
highlighting:

```r
summarise_ice <- function(data, by = "month") {
  data |>
    dplyr::group_by(.data[[by]]) |>
    dplyr::summarise(extent = mean(extent, na.rm = TRUE))
}
```

```go
{{ range .Site.RegularPages }}
  <a href="{{ .RelPermalink }}">{{ .Title }}</a>
{{ end }}
```

```bash
hugo --gc --minify --baseURL "https://example.com/"
```

A block with no language, and a long line that must scroll inside its own box
rather than widening the page:

```
this_is_a_very_long_line_with_no_spaces_at_all_so_it_cannot_wrap_and_must_therefore_scroll_horizontally_inside_the_code_block
```

## Tables

The table render hook makes these responsive.

| Design   | Primary   | Mood           |
|----------|-----------|----------------|
| icicle   | `#0c8bac` | Cold and clear |
| mint     | `#3eb489` | Fresh          |
| barbie   | `#e0218a` | Loud           |
| dune     | `#c19a6b` | Warm           |

With alignment, and enough columns to force the responsive behaviour:

| Left | Centre | Right | Notes                                  |
|:-----|:------:|------:|:---------------------------------------|
| a    |   b    |     1 | Short                                  |
| cc   |  ddd   |    22 | A longer cell to push the table wider  |
| eee  |   ff   |   333 | And another one, longer still, for fun |

## Callouts

{{< callout type="note" title="Note" >}}
A note callout. It takes **markdown** in its body, including [links](/about/).
{{< /callout >}}

{{< callout type="tip" title="Tip" >}}
A tip callout, for the helpful aside.
{{< /callout >}}

{{< callout type="warning" title="Warning" >}}
A warning callout, for the thing that will bite.
{{< /callout >}}

{{< callout type="important" title="Important" >}}
An important callout, for the thing that will bite hard.
{{< /callout >}}

{{< callout type="note" >}}
A callout with no title at all.
{{< /callout >}}

## Images

A block image, which the image render hook turns into a captioned figure:

![A penguin, standing about](penguin.png "Penguins are the theme mascot")

An inline image ![penguin](penguin.png) sitting in a line of text.

## Diagrams

Fenced `mermaid` blocks are rendered client side, and the script is only loaded
on pages that contain one.

```mermaid
flowchart LR
  A[Content] --> B{Render hook?}
  B -- yes --> C[Theme markup]
  B -- no --> D[Goldmark default]
  C --> E[Page]
  D --> E
```

## Maths

Inline maths, $e^{i\pi} + 1 = 0$, and a display block:

$$
\int_{a}^{b} f(x)\,dx = F(b) - F(a)
$$

## Horizontal rule

---

That is the lot.
