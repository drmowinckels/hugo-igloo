---
title: Style guide
date: 2024-03-15
subtitle: Every component side by side, for contrast and dark-mode checking
toc: false
---

This page is a root-level page, outside any section, so it also exercises the
template path where no parent section exists.

## Type scale

# Heading one
## Heading two
### Heading three
#### Heading four
##### Heading five
###### Heading six

Body copy, for measure and colour. The quick brown fox jumps over the lazy dog,
and keeps jumping until the line is long enough to show where the measure
breaks. A [link in a paragraph](/about/) sits here, and some `inline code` too.

<p class="uk-text-lead">Lead paragraph, used for summaries and standfirsts.</p>

<p class="uk-text-muted">Muted text, used for metadata and captions.</p>

## Buttons

<p>
<button class="uk-button uk-button-default" type="button">Default</button>
<button class="uk-button uk-button-primary" type="button">Primary</button>
<button class="uk-button uk-button-secondary" type="button">Secondary</button>
<button class="uk-button uk-button-default" type="button" disabled>Disabled</button>
<a class="uk-button uk-button-text" href="#type-scale">Text button</a>
</p>

## Labels and badges

<p>
<span class="uk-label">Label</span>
<span class="uk-label uk-label-secondary tags">Tag</span>
<span class="uk-label uk-label-success">Success</span>
<span class="uk-label uk-label-warning">Warning</span>
<span class="uk-label uk-label-danger">Danger</span>
<span class="uk-badge">7</span>
</p>

## Cards

<div class="uk-grid uk-child-width-1-3@m" uk-grid>
  <div>
    <div class="uk-card uk-card-default uk-card-body">
      <h3 class="uk-card-title">Default card</h3>
      <p>With a paragraph of body copy and a <a href="/about/">link</a>.</p>
    </div>
  </div>
  <div>
    <div class="uk-card uk-card-primary uk-card-body">
      <h3 class="uk-card-title">Primary card</h3>
      <p>With a paragraph of body copy and a <a href="/about/">link</a>.</p>
    </div>
  </div>
  <div>
    <div class="uk-card uk-card-secondary uk-card-body">
      <h3 class="uk-card-title">Secondary card</h3>
      <p>With a paragraph of body copy and a <a href="/about/">link</a>.</p>
    </div>
  </div>
</div>

## Callouts

{{< callout type="note" title="Note" >}}
Every callout variant appears below, so their contrast can be checked in both
colour schemes at once.
{{< /callout >}}

{{< callout type="tip" title="Tip" >}}
Tip variant.
{{< /callout >}}

{{< callout type="warning" title="Warning" >}}
Warning variant.
{{< /callout >}}

{{< callout type="important" title="Important" >}}
Important variant.
{{< /callout >}}

## Table

| Component | Light | Dark |
|-----------|-------|------|
| Card      | ok    | ok   |
| Callout   | ok    | ok   |
| Table     | ok    | ok   |

## Code

```python
def extent(series, window=12):
    """Rolling mean of sea ice extent."""
    return series.rolling(window).mean()
```

## Quote

> Pull quotes sit at a larger size, in italic, with a coloured rule.

## Image shapes

`aesthetics.thumbShape` takes any of these. Only the configured one appears on
real cards, so they are all shown here to keep the clip-paths from rotting.

<div class="uk-flex uk-flex-wrap" style="gap:1rem">
{{< shapes >}}
</div>
