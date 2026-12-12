---
name: design-critique
description: Get structured design feedback on usability, hierarchy, and consistency, benchmarked against Google's Material Design 3 guidelines. Trigger with "review this design", "critique this mockup", "what do you think of this screen?", or when sharing a Figma link or screenshot for feedback at any stage from exploration to final polish.
argument-hint: "<Figma URL, screenshot, or description>"
---

# /design-critique

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../../CONNECTORS.md).

Get structured design feedback across multiple dimensions, using **Google's Material Design 3** as the reference standard for hierarchy, color, type, layout, and interaction. For exact token values, read [Material Design 3 reference](../../references/material-design-3.md).

If the team has its own design system, judge against that first and use M3 as the fallback best practice. Don't penalize intentional brand deviations. Note them as such.

## Usage

```
/design-critique $ARGUMENTS
```

Review the design: @$1

If a Figma URL is provided, pull the design from Figma. If a file is referenced, read it. Otherwise, ask the user to describe or share their design.

## What I Need From You

- **The design**: Figma URL, screenshot, or detailed description
- **Context**: What is this? Who is it for? What stage (exploration, refinement, final)?
- **Focus** (optional): "Focus on mobile" or "Focus on the onboarding flow"

## Critique Framework

### 1. First Impression (2 seconds)
- What draws the eye first? Is that correct?
- What's the emotional reaction?
- Is the purpose immediately clear?

### 2. Usability
- Can the user accomplish their goal?
- Is the navigation intuitive?
- Are interactive elements obvious?
- Are there unnecessary steps?

### 3. Visual Hierarchy
- Is there a clear reading order?
- Are the right elements emphasized?
- Is whitespace used effectively?
- Is typography creating the right hierarchy?
- **M3 type roles:** Is display / headline / title / body / label used for the right job, and do sizes come from the type scale?
- **M3 action emphasis:** Is there exactly one highest-emphasis action per view (FAB or filled button)? Do lower-priority actions step down (tonal → outlined → text)?
- **Color roles:** Is accent color (`primary`) reserved for key actions and states rather than decoration?

### 4. Consistency
- Does it follow the design system?
- Are spacing, colors, and typography consistent?
- Do similar elements behave similarly?
- **M3 foundations:** Spacing on the 8 dp grid (4 dp for fine type and icon alignment); corners from the shape scale (4 / 8 / 12 / 16 / 28 / full); depth from the surface-container ladder and elevation levels 0–5, not ad-hoc shadows
- **States:** hover, focus, pressed, and disabled use state layers (8% / 10% / 10%, disabled 38%) consistently
- **Components:** Does it use the M3 component that fits (e.g. snackbar vs. dialog, chips vs. segmented buttons, navigation bar vs. rail)?

### 4b. Adaptive Layout
- Which window size class is this (compact < 600, medium 600–839, expanded 840–1199, large 1200–1599, extra-large ≥ 1600 dp)?
- Does navigation adapt (bar → rail → drawer)? Do panes adapt (one pane → list-detail or supporting pane)?
- Are there 16 dp margins in compact windows and 24 dp in medium and larger? Is content unstretched on wide screens?

### 4c. Motion (if a prototype or animation is shown)
- Are durations and easing from M3 tokens (emphasized for entering and exiting, short durations for small changes)?
- Does motion explain spatial relationships (container transform, shared axis, fade through), or is it decorative?

### 5. Accessibility
- Color contrast ratios (4.5:1 text, 3:1 large text and UI). M3 `on-*` role pairs should pass by default, so flag custom pairs.
- Touch targets at least **48 × 48 dp** (Material and Android guidance) with 8 dp spacing
- Text readability (body text at least body-medium, 14 sp; supports 200% font scaling)
- Alternative text for images
- Information isn't conveyed by color alone

## How to Give Feedback

- **Be specific**: "The CTA competes with the navigation" not "the layout is confusing"
- **Explain why**: Connect feedback to design principles or user needs
- **Suggest alternatives**: Don't just identify problems, propose solutions
- **Acknowledge what works**: Good feedback includes positive observations
- **Match the stage**: Early exploration gets different feedback than final polish

## Output

```markdown
## Design Critique: [Design Name]

### Overall Impression
[1-2 sentence first reaction — what works, what's the biggest opportunity]

### Usability
| Finding | Severity | Recommendation |
|---------|----------|----------------|
| [Issue] | 🔴 Critical / 🟡 Moderate / 🟢 Minor | [Fix] |

### Visual Hierarchy
- **What draws the eye first**: [Element] — [Is this correct?]
- **Reading flow**: [How does the eye move through the layout?]
- **Emphasis**: [Are the right things emphasized?]

### Consistency & Material 3 Alignment
| Element | Issue | M3 Reference | Recommendation |
|---------|-------|--------------|----------------|
| [Typography/spacing/color/shape/elevation] | [Inconsistency] | [e.g. `md.sys.typescale.title-large`, shape `medium` 12dp] | [Fix] |

### Adaptive Layout
- **Window size class reviewed**: [compact / medium / expanded / …]
- **Navigation & panes**: [Appropriate for this width?]
- **Other breakpoints**: [Risks at sizes not shown]

### Accessibility
- **Color contrast**: [Pass/fail for key text]
- **Touch targets**: [≥ 48 × 48 dp?]
- **Text readability**: [Font size, line height]

### What Works Well
- [Positive observation 1]
- [Positive observation 2]

### Priority Recommendations
1. **[Most impactful change]** — [Why and how]
2. **[Second priority]** — [Why and how]
3. **[Third priority]** — [Why and how]
```

## If Connectors Available

If **~~design tool** is connected:
- Pull the design directly from Figma and inspect components, tokens, and layers
- Compare against the existing design system for consistency

If **~~user feedback** is connected:
- Cross-reference design decisions with recent user feedback and support tickets

## Tips

1. **Tell me your system**: "We use M3 with a custom brand color" or "We have our own system" changes what counts as an inconsistency.
2. **Share the context** — "This is a checkout flow for a B2B SaaS" helps me give relevant feedback.
3. **Specify your stage** — Early exploration gets different feedback than final polish.
4. **Ask me to focus** — "Just look at the navigation" gives you more depth on one area.
