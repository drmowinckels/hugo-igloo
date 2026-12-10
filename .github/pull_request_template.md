## Summary

<!-- What changes, and why. -->

## Testing

<!--
What you checked that CI does not. CI already builds the example site on two
Hugo versions, all fourteen palettes, and several non-default configurations,
so there is no need to restate that.

Worth mentioning:
- the page you looked at, in both colour schemes
- the narrowest width you checked
-->

## Checklist

- [ ] The example site exercises this — a template, shortcode or parameter
      added here renders somewhere in `exampleSite/content/`
- [ ] Colours are `--ig-*` tokens, not raw SCSS colours
- [ ] A new UIkit component has its `@import` in `assets/igloo-site.scss`
- [ ] Checked in light and dark, and at a phone width
- [ ] `CHANGELOG.md` updated if this is user-visible
