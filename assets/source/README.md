# Gathered Pages artwork

Three pages open from a common spine. Two use the text colour and the
last shares its terracotta colour with the cover. The shape stays legible
in one colour. The [brand guide](../../docs/BRANDING.md) describes the name
and its use on a community installation.

## Sources

The master is drawn on a 24 × 24 grid. Keep the edges of all three pages
separate. Use an empty alternative when adjacent text names the project,
or **Gathered Pages** for a standalone project logo. A forum uses its own title.

- [gpforum-logo-source.svg](gpforum-logo-source.svg) — editable mark on a transparent background.
- [gpforum-logo.svg](../img/gpforum-logo.svg) — ink on light backgrounds.
- [gpforum-logo-dark.svg](../img/gpforum-logo-dark.svg) — paper on dark backgrounds.
- [gpforum-mark.svg](../img/gpforum-mark.svg) — adaptive mark for the browser.
- [gpforum-symbol-v2.svg](../img/gpforum-symbol-v2.svg) — light mark retained for existing links.

## Forum icons

The [sprite](../img/gpforum-icons.svg) carries the same paths in its
`orbit` symbol. The forum header, error pages and browser icon share it.
To refresh the home-screen images, render the complete SVG returned by
`GPForum::Web::SiteIcon->svg('Forum')` at 180, 192 and 512 pixels. Package
16, 32 and 48 pixel frames together in `favicon.ico`. See the
[icon guide](../../docs/ui/icons.md) for export checks.

## Cover

The [cover image](../img/gathered-pages.webp) is an AI-generated
still life of turning paper. It is local to the project page and README.

[Social preview](../img/gpforum-social.jpg) is a 1200 × 630 capture of the project
page in the light theme, after the local typefaces have loaded.
