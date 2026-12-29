# SSR Design System

Use Mojolicious partials and `assets/css/gpforum-ssr.css` for consistent
server-rendered pages. No frontend build step is required.

Use **Gathered Pages** for the project. Each community chooses its own display
name. See the [brand guide](../BRANDING.md).

## Colour

Use one paper surface for the header, navigation and reading column.
Separate rows with fine rules. Amber identifies the current link, the
section labels on Home and the outer page of the mark.

| Role | Light | Dark | High contrast |
| --- | --- | --- | --- |
| Paper | `#faf9f6` | `#171715` | White |
| Ink | `#1d1d1f` | `#f4f2eb` | Black |
| Links | `#80531d` | `#deb479` | `--color-primary` |
| Icon accent | `#9b6d32` | `#c69955` | Black |

Primary actions pair `--color-action` with `--color-text-on-action`. Light
mode uses white text on ink. Dark mode reverses the pair. High contrast
uses white on deep blue. Use semantic colours for warnings, errors and
success states. See the [theme tokens](../../THEMING.md#token-files)
and run the [contrast checks](../../t/188-theme-contrast.t) after
palette changes.

## Typography

**Source Serif 4** sets the community name, page and discussion titles, excerpts
and long-form prose in Latin-script locales. **Inter** sets navigation,
controls, metadata and wide console headings. Other scripts keep the UI
fallback. Both families load from this site. See the [serif font files and
licence](../../assets/css/source-serif-4.README.md).

These sizes assume a 16px root. Browser zoom and text settings still apply.

| Role | Size | Treatment |
| --- | --- | --- |
| Page title | 38–64px | Medium weight, balanced lines, up to 24ch |
| Thread title | 32–52px | Up to 28ch |
| Discussion list title | 22–28px | Medium weight, aligned with the excerpt |
| Reading text | 19px | 1.65 line height, up to 66ch |
| Controls and metadata | 13–17px | Inter, with tabular figures for counts |

Let headings wrap and text scale with the browser. Preserve paragraph
spacing and the reading measure inside posts. Code keeps its monospace
face, literal characters and horizontal scrolling. For a smaller screen,
reduce the margins before reducing the type size.

## Layout and interaction

[Functionality coverage](functional-coverage.md) maps every forum area to its
GUI entry and describes the router/form coverage guard. Attachments are visible
on editable posts, and the inbox always offers a new-conversation entry.

The forum header stays in view as the page scrolls. Its Home link combines
the community name and the folded pages. Keep **Menu** (`/menu`) beside the
identity controls. Guests can sign in or register. Members get notifications,
messages and the **Account** disclosure with Settings and a POST sign-out form.

| Forum viewport | Header behaviour |
| --- | --- |
| Over 1100px | Brand, search field, navigation and identity share a line. |
| 801–1100px | Navigation moves below the brand, search and identity. |
| Up to 800px | A Search link replaces the field. Navigation wraps to fit. |
| Up to 480px | Notification and message links show icons and retain accessible names. |

Keep links in document order. Use `aria-current="page"`
for the active link and `aria-pressed` for language and theme buttons.

Menu keeps the complete role-aware catalogue in native disclosures, ordered
forum, account, moderation, administration and information. Groups show their
link count; an enhanced local search opens matching groups, filters links and
announces empty results. Without JavaScript the same links remain reachable
by opening a group. Media approval is labelled **Photos and uploads to review**.
No permission lookup is added to ordinary discussion pages. A new standalone
screen needs a menu entry or a documented contextual/authentication entry point;
the navigation coverage test enforces this. See
[ADR 0170](../adr/0170-focused-navigation-and-recoverable-forms.md).

Home starts with recent discussions. The category column sits alongside
them above 800px and follows them in the same document order on smaller
screens. Keep the section label, titles and excerpts on one leading edge.
A thin rule separates rows. The title link covers the whole row, with its own
visible focus outline. Author and category links remain separate targets.

Thread pages centre a column up to 54rem wide. Each post begins with a
byline. Prose keeps the reading measure, while attachments may use the
available width. Empty notices take up no space. High-contrast and
forced-colour modes outline each post.

Use `--radius-sm` for controls and `--radius-md` for forms. Account headings
align to the start of the line, with recovery links below a fine rule. An
amber rule marks the top of the account panel.

Browser enhancements load when their corresponding interface appears. The
shell declares fingerprinted local asset URLs; the loader accepts only its
own origin and initializes each module once, including after fragment swaps.
The math renderer waits for its local library and remains absent when the
plugin is disabled. Native forms, links and escaped source remain available
when an enhancement cannot load.

Reading navigation measures its own height and the header with
`ResizeObserver`. Post anchors clear both bars after a resize, translated
label or text-size change. This is progressive enhancement; ordinary post
links and server-rendered pagination remain available without JavaScript.

The reading bar has one message selector, previous/next controls with
accessible names, and a thin progress track. The selector includes the first
and last loaded message, so separate endpoint links are unnecessary. The
discussion's primary action is Reply; exploration stays in its own named
control in the header. Follow, bookmarks, polls, export and administrative
actions share the Options sheet. The three header controls wrap when needed
instead of hiding actions beyond a horizontal scroll area. Common options
come first; reports, editing and moderation expand only when requested.
The sheet header stays within reach while a long form scrolls.

Post footers keep likes, replies and full-post quotes visible. A single native
Reactions disclosure exposes the four choices, their counts and selected state;
its summary shows the total and whether the member has reacted. Attaching files,
editing, deleting, reporting and enhanced copy/selection tools live in a
native More actions disclosure. Opening it preserves a selected passage for
quoting; quote insertion still appends to the existing draft. The disclosure
and all server-rendered forms work without JavaScript.

The integrations console puts Discord and moderated feed workflows before a
collapsed, compact catalogue of every installed module and its prerequisites.
Thread organization keeps the action and selected count in a sticky toolbar.
Native POST browsing carries selections across pages, displays removable
selections from other pages, and preserves the form after invalid/conflicting
writes. Browsing does not call the transfer write function. Enhanced controls
show the destination for move/merge and a required title for split; server
validation remains authoritative. History is a separate disclosure.

Administrator pages use the same page-header primitive, keeping a short
action group beside its title when it fits. Plugin cards align their form
actions, separate the current status from technical details and retain real
checkbox semantics for switches. A switch's label supplies the full touch
target. General settings use one surface per group, with labels, fields and
hints sharing an alignment; the enclosing form adds no redundant frame.

For coarse pointers, the forum shell gives primary controls at least
`2.75rem` of height. Reduced motion removes the press transform. The masthead
and reading bar are opaque in all themes. Forced colours outline selected
controls and content boundaries. Use `--ease` for transitions.

The masthead, manifest and browser icon use `GPFORUM_SITE_NAME`. The
home introduction uses `GPFORUM_SITE_DESCRIPTION`. Translations accept `{site}`.
`GPForum::Web::SiteIcon` escapes the community name for the SVG title at
`/icon.svg`. The sprite key is `orbit`.

Use the [icon catalogue](icons.md) for all interface symbols and reactions.

`GPForum::Theme::Registry` is the runtime contract for theme names, color
schemes, label keys, theme-color metadata, and semantic color tokens. The SSR
shell applies `data-theme` and `data-color-scheme`; invalid theme values fall
back before rendering.

Core components live in `templates/components/`:

- shell: `site_header`, `primary_nav`, `identity_nav`, `locale_selector`,
  `theme_selector`, `breadcrumbs`, `flash_messages`, `site_footer`;
- content: `page_header`, `section_header`, `card`, `empty_state`;
- feedback: `alert`, `status_banner`, `confirmation`, `error_summary`,
  `field_error`;
- operational UI: `badge`, `status_badge`, `moderation_indicator`,
  `admin_table`, `notification_surface`;
- utility: `pagination`, `loading`, `dialog`.

The authenticated `/settings` surface combines locale, theme, and notification
channel preferences in ordinary SSR forms. It should remain the canonical place
for durable account preferences; shell selectors are quick controls for the same
locale/theme state.

Add new UI by extending semantic tokens and components first. Route-specific CSS
should be rare and justified by a surface that cannot be expressed as a shared
primitive. Theme token changes must update the registry, `gpforum-ssr.css`, and
the matching `themes/*/tokens.css` reference file together.
