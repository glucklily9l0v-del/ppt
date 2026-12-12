---
name: design-system
description: Audit, document, or extend your design system using Google's Material Design 3 token architecture (reference/system/component tokens, color roles, type scale, shape, elevation, motion) as the benchmark. Use when checking for naming inconsistencies or hardcoded values across components, writing documentation for a component's variants, states, and accessibility notes, or designing a new pattern that fits the existing system.
argument-hint: "[audit | document | extend] <component or system>"
---

# /design-system

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../../CONNECTORS.md).

Manage your design system — audit for consistency, document components, or design new patterns. Use **Google's Material Design 3** as the reference model for token structure and component completeness. For exact values, read [Material Design 3 reference](../../references/material-design-3.md).

## Usage

```
/design-system audit                    # Full system audit
/design-system document [component]     # Document a component
/design-system extend [pattern]         # Design a new component or pattern
```

## Reference Model: Material Design 3 Tokens

Audit and extend against M3's three-tier token architecture:

| Tier | Example | Rule |
|------|---------|------|
| Reference (`md.ref.*`) | `md.ref.palette.primary40` | Raw palette and typeface values. Components never use these directly. |
| System (`md.sys.*`) | `md.sys.color.primary`, `md.sys.typescale.body-large`, `md.sys.shape.corner.medium` | Semantic roles. This is the theming layer. |
| Component (`md.comp.*`) | `md.comp.filled-button.container.color` | Maps each component part to a system token |

A healthy system can be re-themed (light and dark, brand, dynamic color, high contrast) by changing only reference → system mappings. If a theme change requires editing components, the token architecture is leaking.

## Components of a Design System

### Design Tokens
Atomic values that define the visual language:
- Colors: tonal palettes generated from a seed color → M3 color roles (`primary` / `on-primary` / `primary-container` / `on-primary-container`, the same for secondary, tertiary, and error; the surface-container ladder; `outline` / `outline-variant`; inverse roles)
- Typography: the 15-style M3 type scale (display / headline / title / body / label × large / medium / small)
- Spacing: 4 dp baseline, 8 dp increments; margins of 16 dp (compact) and 24 dp (medium and up)
- Shape: corner scale none 0 · extra-small 4 · small 8 · medium 12 · large 16 · extra-large 28 · full
- Elevation: levels 0–5 (0 / 1 / 3 / 6 / 8 / 12 dp), expressed through tonal surfaces first and shadow second
- State layers: hover 8%, focus 10%, pressed 10%, dragged 16%; disabled content 38%, container 12%
- Motion: duration tokens short1–extra-long4 (50–1000 ms); easing tokens emphasized, emphasized-decelerate, emphasized-accelerate, standard (or M3 Expressive spring schemes)

### Components
Reusable UI elements with defined:
- Variants (primary, secondary, ghost)
- States (default, hover, active, disabled, loading, error)
- Sizes (sm, md, lg)
- Behavior (interactions, animations)
- Accessibility (ARIA, keyboard)

### Patterns
Common UI solutions combining components:
- Forms (input groups, validation, submission)
- Navigation (sidebar, tabs, breadcrumbs). M3 adapts by window size class: navigation bar (compact) → rail (medium and expanded) → drawer or expanded rail (large and up)
- Data display (tables, cards, lists)
- Feedback (toasts, modals, inline messages). M3 maps these to snackbar, dialog, banner, and supporting text
- Canonical adaptive layouts: list-detail, supporting pane, feed

## Principles

1. **Consistency over creativity** — The system exists so teams don't reinvent the wheel
2. **Flexibility within constraints** — Components should be composable, not rigid
3. **Document everything** — If it's not documented, it doesn't exist
4. **Version and migrate** — Breaking changes need migration paths
5. **Semantic over literal** — Name tokens by role (`color.surface-container-high`), not by appearance (`grey-100`). This is how M3 supports dark theme, dynamic color, and contrast levels.
6. **Pairs, not singles** — Every background role has an `on-` content role, and the pair carries the contrast guarantee

## Output — Audit

```markdown
## Design System Audit

### Summary
**Components reviewed:** [X] | **Issues found:** [X] | **Score:** [X/100]

### Naming Consistency
| Issue | Components | Recommendation |
|-------|------------|----------------|
| [Inconsistent naming] | [List] | [Standard to adopt] |

### Token Coverage
| Category | Defined | Hardcoded Values Found |
|----------|---------|----------------------|
| Colors | [X] | [X] instances of hardcoded hex |
| Spacing | [X] | [X] instances of arbitrary values |
| Typography | [X] | [X] instances of custom fonts/sizes |
| Shape | [X] | [X] off-scale radii |
| Elevation | [X] | [X] ad-hoc shadows |
| Motion | [X] | [X] hardcoded durations/easings |

### Material 3 Benchmark
| M3 Foundation | Your System | Gap | Recommendation |
|---------------|-------------|-----|----------------|
| Token tiers (ref → sys → comp) | [How tokens are layered] | [Leaks / missing tier] | [Fix] |
| Color roles + `on-` pairs | [Roles defined] | [Missing roles, e.g. containers, surface ladder] | [Fix] |
| Type scale (15 styles) | [Styles defined] | [Missing / off-scale] | [Fix] |
| Shape scale | [Radii used] | [Off-scale values] | [Fix] |
| Elevation & state layers | [Approach] | [Gap] | [Fix] |
| Motion tokens | [Approach] | [Gap] | [Fix] |
| Theming: dark / dynamic color / contrast | [Supported?] | [Gap] | [Fix] |
| Adaptive (window size classes) | [Breakpoints] | [Gap] | [Fix] |

### Component Completeness
| Component | States | Variants | Docs | Score |
|-----------|--------|----------|------|-------|
| Button | ✅ | ✅ | ⚠️ | 8/10 |
| Input | ✅ | ⚠️ | ❌ | 5/10 |

### Priority Actions
1. [Most impactful improvement]
2. [Second priority]
3. [Third priority]
```

## Output — Document

```markdown
## Component: [Name]

### Description
[What this component is and when to use it]

### Variants
| Variant | Use When |
|---------|----------|
| [Primary] | [Main actions] |
| [Secondary] | [Supporting actions] |

### Props / Properties
| Property | Type | Default | Description |
|----------|------|---------|-------------|
| [prop] | [type] | [default] | [description] |

### States
| State | Visual | Behavior |
|-------|--------|----------|
| Default | [description] | — |
| Hover | [description] | [interaction] |
| Active | [description] | [interaction] |
| Disabled | [description] | Non-interactive |
| Loading | [description] | [animation] |

### Accessibility
- **Role**: [ARIA role]
- **Keyboard**: [Tab, Enter, Escape behavior]
- **Screen reader**: [Announced as...]

### Do's and Don'ts
| ✅ Do | ❌ Don't |
|------|---------|
| [Best practice] | [Anti-pattern] |

### Code Example
[Framework-appropriate code snippet]
```

## Output — Extend

```markdown
## New Component: [Name]

### Problem
[What user need or gap this component addresses]

### Existing Patterns
| Related Component | Similarity | Why It's Not Enough |
|-------------------|-----------|---------------------|
| [Component] | [What's shared] | [What's missing] |

### Proposed Design

#### API / Props
| Property | Type | Default | Description |
|----------|------|---------|-------------|
| [prop] | [type] | [default] | [description] |

#### Variants
| Variant | Use When | Visual |
|---------|----------|--------|
| [Variant] | [Scenario] | [Description] |

#### States
| State | Behavior | Notes |
|-------|----------|-------|
| Default | [Description] | — |
| Hover | [Description] | [Interaction] |
| Disabled | [Description] | Non-interactive |
| Loading | [Description] | [Animation] |

#### Tokens Used
- Colors: [Which color roles, e.g. `sys.color.secondary-container` / `on-secondary-container`]
- Spacing: [Which tokens]
- Typography: [Which type-scale styles]
- Shape: [Corner token]
- Elevation: [Level 0–5]
- Motion: [Duration and easing tokens]

#### Closest M3 Component
[Which M3 component this resembles or extends, and why the standard one isn't enough]

### Accessibility
- **Role**: [ARIA role]
- **Keyboard**: [Expected interactions]
- **Screen reader**: [Announced as...]

### Open Questions
- [Decision that needs design review]
- [Edge case to resolve]
```

## If Connectors Available

If **~~design tool** is connected:
- Audit components directly in Figma — check naming, variants, and token usage
- Pull component properties and layer structure for documentation

If **~~knowledge base** is connected:
- Search for existing component documentation and usage guidelines
- Publish updated documentation to your wiki

## Tips

1. **Name your baseline**: Tell me whether you're built on M3 (Compose, MDC, Flutter, Material Web) or a custom system. I'll benchmark against M3 either way.
2. **Start with an audit** — Know where you are before deciding where to go.
3. **Document as you build** — It's easier to document a component while designing it.
4. **Prioritize coverage over perfection** — 80% of components documented beats 100% of 10 components.
