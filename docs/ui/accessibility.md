# Accessibility Guidelines

Gathered Pages targets WCAG 2.2 AA for the SSR shell.

Required contracts:

- exactly one document `<main>` comes from the base layout;
- every page has a skip link to `#content`;
- header, navigation, main, breadcrumbs, flash messages, and footer use semantic
  landmarks or labeled regions;
- form controls have visible labels;
- invalid forms use `components/error_summary` plus field-level
  `components/field_error` connected through `aria-describedby`;
- pagination is a labeled `<nav>`;
- status and moderation controls include text labels, not color-only cues;
- focus styles stay visible through `:focus-visible`;
- motion-sensitive behavior honors `prefers-reduced-motion`;
- print output removes transient shell controls and preserves readable content.

Automated checks:

- `t/65-accessible-theme.t` covers contrast tokens for every supported theme,
  theme selector rendering, fallback, focus, reduced motion, logical direction
  hooks, screen-reader utilities, and print mode;
- `t/67-ui-system.t` covers component presence, landmarks, localized SSR
  rendering, and representative admin/forum/notification pages.

ARIA should be used only where native HTML needs a name, status, or dialog
semantic. Prefer real labels, headings, lists, forms, and tables.

The Home link uses the community name as its accessible label. Hide the
decorative folded pages from assistive technology. The separate browser
icon at `/icon.svg` carries the escaped community name in its title.

When the navigation shows only the notification and message icons, verify
that a screen reader still announces both links in the selected language.

Use keyboard navigation to test the [header](design-system.md#layout-and-interaction).
Press Tab to reach the skip link, then the brand and navigation controls.
A focused discussion title must show an outline around its row.
On thread pages, check that sticky navigation leaves the targeted post
visible after zooming or changing the language.

Menu groups use native `details` and `summary` controls. They open without
JavaScript. Enhanced filtering expands matching groups and announces empty
results. Account and reaction disclosures close with Escape and return
focus to their summary when enhanced. Transfer errors retain values, provide a
linked error summary and describe the associated field. Transfer pagination is
an explicit non-mutating form action with `formnovalidate`, so an unfinished
reason or destination cannot prevent browsing or erase selected messages.
