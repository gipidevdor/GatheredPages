# Gathered Pages

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/img/gpforum-logo-dark.svg">
  <img src="../assets/img/gpforum-logo.svg" width="56" alt="Three pages opening from a shared spine">
</picture>

One person opens a discussion. Others add a reply, a correction or a question.
Over time, the pages they write together become a reference for the next reader.

## Writing the name

Write **Gathered Pages** in full in titles, introductions and accessible labels.
Use [GatheredPages](https://github.com/gipidevdor/GatheredPages) for the repository.

Commands use `gpforum`, settings use `GPFORUM_*` and Perl modules use the
`GPForum::` namespace. Copy paths, headers and diagnostic output exactly.
Keep **GPForum Contributors** in copyright notices and attribution as specified
in [ADR 0092](adr/0092-github-project-success-contract.md).

## Each community has its own name

Gathered Pages identifies the software project. An installation uses its own
community name through `GPFORUM_SITE_NAME` and an optional introduction
through `GPFORUM_SITE_DESCRIPTION`. Member-facing pages, mail and
the installation manifest use the configured name. Browser push uses the
project name and a generic message to keep the contents of a conversation
off the lock screen. See the [design system](ui/design-system.md).

## Visual identity

Three pages open to the right from a shared spine. A single terracotta
leaf completes the fan. Use dark ink on pale paper and the light mark on
dark backgrounds. In the forum, the accent follows the active theme.

Source Serif 4 sets the project title and reading text. Inter sets controls,
navigation and technical labels. Both families ship with the project.

Treat the cover as the page’s only large image. Leave space around the title,
use borders only where they separate related sections, and reserve the strongest
contrast for the action that starts a task. On a narrow display, keep that
action next to its heading in the reading order. Respect the reader’s colour
and motion preferences.

See the [editable artwork](../assets/source/README.md) and
[theming guide](../THEMING.md) for the source files and visual system.

## Browser and system pages

Normal pages, 404s and 500s use the installation name, locale, theme and local
icons. The lightweight system layout omits database-backed navigation and
announcements. If shared UI rendering fails, an independent fallback keeps the
response branded without exposing diagnostics; details remain in the logs.
JSON and text error contracts retain their existing behavior.

`/favicon.ico` serves a real multi-size ICO derived from the folded page mark;
`/icon.svg`, the Apple touch icon and 192/512px installation icons use the same
source. The linked manifest describes the configured community. Framework
favicon, debugger artwork and other bundled public assets are disabled.

Restart the application after deploying these assets and templates. Existing
page links fingerprint the ICO and Apple icon; a manually pinned browser icon
may still need its local cache refreshed.
