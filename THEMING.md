# Gathered Pages Theming

Use semantic tokens to keep light, dark and high-contrast pages consistent.
`GPForum::Theme::Registry` declares supported themes; `assets/css/gpforum-ssr.css`
and `themes/*/tokens.css` provide their values.

See the [design system](docs/ui/design-system.md) for layout and typography,
the [brand guide](docs/BRANDING.md) for naming and
[artwork sources](assets/source/README.md) for the mark.

## Themes

| Value | Behavior |
| --- | --- |
| `auto` | Follow the device's light or dark preference |
| `default` | Always light; shown as “Light” |
| `dark` | Always dark |
| `high_contrast` | High-contrast palette |

`GPFORUM_DEFAULT_THEME` sets the SSR default (`auto` unless configured).
The stylesheet's automatic dark palette matches the explicit dark theme;
`t/188-theme-contrast.t` checks parity. The page declares both color schemes
and a media-specific `theme-color` for each device preference in `auto` mode.

The CSRF-protected POST `/theme` selector and `/settings` use the same preference.
Guests keep a validated `gpforum_theme` cookie; signed-in members also store
`users.preferred_theme`. New members start with `auto`; existing `default`
preferences stay light. Invalid values fall back to the configured default
before entering HTML attributes.

## Token Files

```text
themes/default/tokens.css
themes/dark/tokens.css
themes/high_contrast/tokens.css
```

The registry owns semantic colours and browser `theme-color` metadata.
The forum stylesheet adds roles for prose, links, actions and separators. Use
`--color-paper` for the page and sticky bars. The browser toolbar uses the
registry background.

| Role | Token | Light | Dark |
| --- | --- | --- | --- |
| Page | `--color-paper` | `#faf9f6` | `#171715` |
| Text links | `--color-link` | `#80531d` | `#deb479` |
| Metadata | `--color-subtle` | `#625f58` | `#b5b1a8` |
| Row separators | `--color-hairline` | `#d8d5cd` | `#413e39` |

For filled actions, pair `--color-action` with `--color-text-on-action`.
For search highlights, use `--color-mark`. Keep the automatic and explicit
dark declarations identical. High contrast uses a white page, black
text and dark blue links and buttons.

## Type and layout

See the [design system](docs/ui/design-system.md) for layout examples.

- **Type:** locally served Inter for controls and metadata; Source Serif 4 for
  Latin titles and long-form prose. Use native monospace for code.
- **Scale:** prose uses `--font-size-body` (1.1875rem),
  `--line-height-reading` (1.65) and `--measure-readable` (66ch).
  Titles use the fluid display, thread and topic scales.
- **Color:** semantic tokens for every theme. Use `--color-subtle` for metadata
  and preserve tested contrast on each surface.
- **Layout:** logical `inline`/`block` properties, shared spacing and width
  tokens. Consoles can request the wide shell; prose keeps a readable measure.
- **Navigation:** native links, `aria-current` for the active destination and
  visible focus. Reading and reply controls stay prominent.
- **Lists:** separate rows with full-width hairlines. Keep the title link
  keyboard accessible and give each secondary link its own focus target.
- **Choices:** language and theme controls expose the selected value with
  `aria-pressed`.
- **Sheets:** `components/sheet` uses native popovers with Escape and outside-click
  dismissal. Without popover support, its form stays available in the page.
- **Code:** preserve characters and spacing; let fenced blocks scroll horizontally.

Font files, provenance and licenses are recorded in
[Inter](assets/css/inter-LICENSE.txt) and
[Source Serif 4](assets/css/source-serif-4.README.md).

## Accessibility

Check WCAG 2.2 AA contrast in each theme.
Prefer AAA for normal body text and long-form reading surfaces. The registry,
main stylesheet, and `themes/*/tokens.css` files are tested for token parity.

Run these checks before merging visual changes:

```sh
script/test t/65-accessible-theme.t t/67-ui-system.t \
    t/188-theme-contrast.t t/320-thread-page-reading-first.t
```
