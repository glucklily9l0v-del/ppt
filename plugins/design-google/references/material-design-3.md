# Material Design 3 — Quick Reference

Source of truth: https://m3.material.io (foundations, styles, components).
Implementation sources: Jetpack Compose `androidx.compose.material3`, Material Components for Android / Web, Flutter `ThemeData(useMaterial3: true)`.

Values below are the **M3 baseline**. Material 3 Expressive (2025) adds extra shape sizes, spring-based motion schemes, and emphasized type styles on top of this baseline. When a team uses Expressive, check its exact tokens on m3.material.io before you quote numbers.

## Token architecture

Three tiers. Components should reference **system** tokens only, never raw values.

| Tier | Prefix | Example | Purpose |
|------|--------|---------|---------|
| Reference | `md.ref.*` | `md.ref.palette.primary40` | Every available value (tonal palettes, typefaces) |
| System | `md.sys.*` | `md.sys.color.primary`, `md.sys.typescale.body-large` | Semantic roles that define the theme |
| Component | `md.comp.*` | `md.comp.filled-button.container.color` | Which system token each component part uses |

CSS custom-property form: `--md-sys-color-primary`, `--md-sys-typescale-body-large-size`, `--md-sys-shape-corner-medium`.

## Color roles

Colors come from **tonal palettes** (tones 0–100) that a seed (source) color generates with the HCT color space (Material Color Utilities / Dynamic Color). Every role used as a background has an `on-` pair for content on top of it.

| Group | Roles |
|-------|-------|
| Accent | `primary`, `on-primary`, `primary-container`, `on-primary-container` (same set for `secondary` and `tertiary`) |
| Fixed accents | `primary-fixed`, `primary-fixed-dim`, `on-primary-fixed`, `on-primary-fixed-variant` (stay the same in light and dark) |
| Error | `error`, `on-error`, `error-container`, `on-error-container` |
| Surface | `surface`, `on-surface`, `on-surface-variant`, `surface-dim`, `surface-bright`, `surface-container-lowest`, `-low`, `surface-container`, `-high`, `-highest` |
| Inverse | `inverse-surface`, `inverse-on-surface`, `inverse-primary` |
| Outline | `outline` (important boundaries, 3:1), `outline-variant` (decorative dividers) |
| Other | `scrim`, `shadow` |

Rules of thumb:
- Never put text on a role that isn't its `on-` pair (e.g. `on-primary-container` text goes on `primary-container`).
- Use the surface-container ladder for depth instead of tinting with arbitrary greys.
- Light theme accent roles use tone 40, dark theme uses tone 80, and containers use 90 (light) and 30 (dark). The tonal gap keeps the role pairs at accessible contrast.

## Typography — type scale (baseline, Roboto)

Five roles × three sizes. Size / line height in sp (≈ px on web), tracking in px.

| Token | Size | Line height | Weight | Tracking |
|-------|------|-------------|--------|----------|
| display-large | 57 | 64 | 400 | -0.25 |
| display-medium | 45 | 52 | 400 | 0 |
| display-small | 36 | 44 | 400 | 0 |
| headline-large | 32 | 40 | 400 | 0 |
| headline-medium | 28 | 36 | 400 | 0 |
| headline-small | 24 | 32 | 400 | 0 |
| title-large | 22 | 28 | 400 | 0 |
| title-medium | 16 | 24 | 500 | 0.15 |
| title-small | 14 | 20 | 500 | 0.1 |
| body-large | 16 | 24 | 400 | 0.5 |
| body-medium | 14 | 20 | 400 | 0.25 |
| body-small | 12 | 16 | 400 | 0.4 |
| label-large | 14 | 20 | 500 | 0.1 |
| label-medium | 12 | 16 | 500 | 0.5 |
| label-small | 11 | 16 | 500 | 0.5 |

Usage: **display** for short, large hero text; **headline** for page and section titles; **title** for medium-emphasis text such as app bars, cards, and dialogs; **body** for long-form text; **label** for buttons, chips, tabs, and captions.

## Shape scale (corner radius, dp)

| Token | Radius | Typical use |
|-------|--------|-------------|
| none | 0 | Full-bleed surfaces |
| extra-small | 4 | Text fields (top corners), menus, snackbars |
| small | 8 | Chips |
| medium | 12 | Cards |
| large | 16 | Navigation drawers, FAB, side sheets |
| extra-large | 28 | Dialogs, bottom sheets (top corners) |
| full | 50% | Buttons, badges, search bars, sliders |

## Elevation

Elevation is shown mainly by a **tonal surface color** (the surface-container ladder) and only secondarily by shadow.

| Level | dp | Examples |
|-------|----|----------|
| 0 | 0 | Flat surfaces, filled and outlined cards |
| 1 | 1 | Elevated cards, modal bottom sheets, elevated buttons |
| 2 | 3 | Menus, navigation bar, scrolled top app bar |
| 3 | 6 | FAB, dialogs, search, date and time pickers |
| 4 | 8 | Hover or focus raise from level 3 |
| 5 | 12 | Hover or focus raise from level 4 |

## Interaction states — state layers

A state is shown by a semi-transparent overlay of the content (`on-*`) color drawn over the container.

| State | State-layer opacity |
|-------|---------------------|
| Hover | 8% |
| Focus | 10% (plus a visible focus indicator) |
| Pressed | 10% (plus ripple) |
| Dragged | 16% |
| Disabled | Content 38% opacity, container `on-surface` at 12% |

## Motion

Duration tokens (ms): short1 50 · short2 100 · short3 150 · short4 200 · medium1 250 · medium2 300 · medium3 350 · medium4 400 · long1 450 · long2 500 · long3 550 · long4 600 · extra-long1 700 · extra-long2 800 · extra-long3 900 · extra-long4 1000.

Easing tokens (CSS cubic-bezier):

| Token | Curve | Use |
|-------|-------|-----|
| emphasized | path-based; approximate on web with `cubic-bezier(0.2, 0, 0, 1)` | Most M3 transitions that begin and end on screen |
| emphasized-decelerate | `cubic-bezier(0.05, 0.7, 0.1, 1)` | Elements entering the screen |
| emphasized-accelerate | `cubic-bezier(0.3, 0, 0.8, 0.15)` | Elements leaving the screen |
| standard | `cubic-bezier(0.2, 0, 0, 1)` | Small utility transitions |
| standard-decelerate | `cubic-bezier(0, 0, 0, 1)` | Small elements entering |
| standard-accelerate | `cubic-bezier(0.3, 0, 1, 1)` | Small elements exiting |

Guidance: Small, simple changes are short (50–200 ms), and large or full-screen changes are longer (300–500 ms). Exits are faster than entrances. Material 3 Expressive replaces fixed curves with **spring** motion schemes (spatial and effects springs, standard and expressive). In Compose these come from `MotionScheme`. Honor `prefers-reduced-motion` / "Remove animations".

Transition patterns: container transform, shared axis (x / y / z), fade through, fade.

## Layout and adaptive design

- **Grid:** 4 dp baseline for type and icons, 8 dp increments for components and spacing.
- **Window size classes (width, dp):** compact < 600 · medium 600–839 · expanded 840–1199 · large 1200–1599 · extra-large ≥ 1600.
- **Height classes (dp):** compact < 480 · medium 480–899 · expanded ≥ 900.
- Window size classes describe the **window**, not the device (think split screen, foldables, desktop windows).
- **Margins:** 16 dp in compact windows, 24 dp in medium and larger.
- **Canonical layouts:** list-detail, supporting pane, feed.
- **Navigation by width:** navigation bar (compact) → navigation rail (medium and expanded) → expanded rail or drawer (large and above).
- **Panes:** one pane in compact and medium windows, two panes from expanded up. The spacer between panes is 24 dp.

## Touch targets and icons

- Minimum touch target **48 × 48 dp**, even when the visible element is smaller (e.g. a 24 dp icon).
- Keep at least 8 dp between targets.
- Icons: Material Symbols with variable axes FILL / wght / GRAD / opsz. The default size is 24 dp, with a 20 dp option for dense UI.

## Component families (M3)

Actions: buttons (filled, tonal, elevated, outlined, text), button groups, icon buttons, FAB / extended FAB / FAB menu, segmented buttons, split button.
Communication: badges, progress indicators, snackbar, tooltips (plain and rich).
Containment: cards (elevated, filled, outlined), carousel, dialogs, lists, bottom and side sheets, dividers.
Navigation: navigation bar, navigation rail, navigation drawer, top app bar, tabs, search, toolbars.
Selection: checkbox, chips (assist, filter, input, suggestion), date and time pickers, menus, radio, sliders, switch.
Text input: text fields (filled, outlined).

**Button emphasis order:** FAB > filled > tonal > elevated > outlined > text. Give each view only one highest-emphasis action.
