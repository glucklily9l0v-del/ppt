---
name: design-handoff
description: Generate developer handoff specs from a design, expressed in Material Design 3 tokens, window size classes, and motion tokens. Use when a design is ready for engineering and needs a spec sheet covering layout, design tokens, component props, interaction states, responsive breakpoints, edge cases, and animation details.
argument-hint: "<Figma URL or design description>"
---

# /design-handoff

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../../CONNECTORS.md).

Generate comprehensive developer handoff documentation from a design. Express values as **Material Design 3** tokens where possible (or the team's equivalents) so engineers can map them straight to Compose `MaterialTheme`, MDC, Flutter, or Material Web. For exact values, read [Material Design 3 reference](../../references/material-design-3.md).

## Usage

```
/design-handoff $ARGUMENTS
```

Generate handoff specs for: @$1

If a Figma URL is provided, pull the design from Figma. Otherwise, work from the provided description or screenshot.

## What to Include

### Visual Specifications
- Exact measurements (padding, margins, widths)
- Design token references (colors, typography, spacing)
- Responsive behavior by **M3 window size class**: compact < 600 · medium 600–839 · expanded 840–1199 · large 1200–1599 · extra-large ≥ 1600 dp (width), plus height classes where relevant
- Component variants and states

### Interaction Specifications
- Click/tap behavior
- Hover states
- Transitions and animations, using M3 motion tokens (e.g. `medium2` 300 ms + `emphasized-decelerate` for entering) and an M3 transition pattern (container transform, shared axis, fade through, fade)
- Gesture support (swipe, pinch, long-press)

### Content Specifications
- Character limits
- Truncation behavior
- Empty states
- Loading states
- Error states

### Edge Cases
- Minimum/maximum content
- International text (longer strings)
- Slow connections
- Missing data

### Accessibility
- Focus order
- ARIA labels and roles
- Keyboard interactions
- Screen reader announcements

## Principles

1. **Don't assume** — If it's not specified, the developer will guess. Specify everything.
2. **Use tokens, not values** — Reference `md.sys.color.primary` or `md.sys.typescale.title-large`, not `#6750A4` or `22px`. Give the resolved value next to the token for convenience.
3. **Show all states** — Default, hover, focus, pressed, dragged, disabled, loading, error, empty. Spec them as M3 state layers (hover 8%, focus 10%, pressed 10%, dragged 16%; disabled 38% content).
4. **Describe the why** — "This collapses on mobile because users primarily use one-handed" helps developers make good judgment calls.

## Output

```markdown
## Handoff Spec: [Feature/Screen Name]

### Overview
[What this screen/feature does, user context]

### Layout
[Grid system, breakpoints, responsive behavior]

### Design Tokens Used
| Token | Value | Usage |
|-------|-------|-------|
| `md.sys.color.primary` / `on-primary` | #[hex] / #[hex] | Filled button container / label |
| `md.sys.color.surface-container` | #[hex] | Card background |
| `md.sys.typescale.headline-medium` | 28/36, 400 | Page title |
| `md.sys.shape.corner.medium` | 12dp | Cards |
| `md.sys.elevation.level1` | 1dp | Elevated card |
| spacing | [X]dp (8dp grid) | Between sections |

### Components
| Component | M3 Equivalent | Variant | Props | Notes |
|-----------|---------------|---------|-------|-------|
| [Component] | [e.g. `FilledTonalButton`, `md-outlined-text-field`] | [Variant] | [Props] | [Special behavior] |

### States and Interactions
| Element | State | Behavior |
|---------|-------|----------|
| [CTA Button] | Hover | [8% `on-primary` state layer] |
| [CTA Button] | Focus | [10% state layer + focus ring] |
| [CTA Button] | Loading | [Spinner, disabled] |
| [Form] | Error | [Red border, error message below] |

### Responsive Behavior
| Window size class | Width | Navigation | Panes / Layout | Margins |
|-------------------|-------|-----------|----------------|---------|
| Compact | < 600dp | [Navigation bar] | [Single pane] | 16dp |
| Medium | 600–839dp | [Navigation rail] | [Single pane or list-detail] | 24dp |
| Expanded | 840–1199dp | [Rail] | [Two panes, 24dp spacer] | 24dp |
| Large / Extra-large | ≥ 1200dp | [Expanded rail or drawer] | [Two or three panes, max content width] | 24dp |

### Edge Cases
- **Empty state**: [What to show when no data]
- **Long text**: [Truncation rules]
- **Loading**: [Skeleton or spinner]
- **Error**: [Error state appearance]

### Animation / Motion
| Element | Trigger | M3 Pattern | Duration token | Easing token |
|---------|---------|-----------|----------------|--------------|
| [Element] | [Trigger] | [Container transform / shared axis / fade through / fade] | [e.g. `medium4` 400ms] | [e.g. `emphasized-decelerate` cubic-bezier(0.05, 0.7, 0.1, 1)] |

Reduced motion: [What happens when the user turns off animations or sets `prefers-reduced-motion`]

### Accessibility Notes
- [Focus order]
- [ARIA labels / Android `contentDescription` needed]
- [Keyboard interactions]
- [Touch targets ≥ 48 × 48dp, including for 24dp icons]
- [Font scaling to 200% without clipping]
```

## If Connectors Available

If **~~design tool** is connected:
- Pull exact measurements, tokens, and component specs from Figma
- Export assets and generate a complete spec sheet

If **~~project tracker** is connected:
- Link the handoff to the implementation ticket
- Create sub-tasks for each section of the spec

## Tips

1. **Share the Figma link** — I can pull exact measurements, tokens, and component info.
2. **Mention edge cases** — "What happens with 100 items?" helps me spec boundary conditions.
3. **Specify the tech stack** — "We use Jetpack Compose Material 3", "Flutter", "Material Web", or "React + Tailwind" helps me map tokens to code (e.g. `MaterialTheme.colorScheme.primary`, `Theme.of(context).colorScheme.primary`, `var(--md-sys-color-primary)`).
