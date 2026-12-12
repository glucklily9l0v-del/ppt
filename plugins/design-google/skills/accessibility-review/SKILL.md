---
name: accessibility-review
description: Run a WCAG 2.2 AA accessibility audit on a design or page, plus Google/Material accessibility standards (48dp touch targets, TalkBack, font scaling) and Google tooling (Lighthouse, Accessibility Scanner). Trigger with "audit accessibility", "check a11y", "is this accessible?", or when reviewing a design for color contrast, keyboard navigation, touch target size, or screen reader behavior before handoff.
argument-hint: "<Figma URL, URL, or description>"
---

# /accessibility-review

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../../CONNECTORS.md).

Audit a design or page for WCAG 2.2 AA accessibility compliance and Google's Material and Android accessibility guidance.

## Usage

```
/accessibility-review $ARGUMENTS
```

Audit for accessibility: @$1

## WCAG 2.2 AA Quick Reference

WCAG 2.2 (W3C Recommendation, Oct 2023) is the current standard. It includes everything in 2.1 except 4.1.1 Parsing, which is obsolete. New criteria are marked 🆕.

### Perceivable
- **1.1.1** Non-text content has alt text
- **1.3.1** Info and structure conveyed semantically
- **1.4.1** Color is not the only way to convey information
- **1.4.3** Contrast ratio >= 4.5:1 (normal text), >= 3:1 (large text: 18pt / 24px, or 14pt / ~18.7px bold)
- **1.4.4 / 1.4.10** Text resizes to 200% and reflows at 320 CSS px width without horizontal scrolling
- **1.4.11** Non-text contrast >= 3:1 (UI components, focus indicators, graphics)

### Operable
- **2.1.1** All functionality available via keyboard
- **2.4.3** Logical focus order
- **2.4.7** Visible focus indicator
- 🆕 **2.4.11** Focus not obscured (focused element not hidden by sticky headers, banners, or chat widgets)
- 🆕 **2.5.7** Dragging movements have a single-pointer alternative
- 🆕 **2.5.8** Target size minimum 24 × 24 CSS px, or enough spacing (AA)

### Understandable
- **3.2.1** Predictable on focus (no unexpected changes)
- 🆕 **3.2.6** Consistent help (help mechanisms in the same place across pages)
- **3.3.1** Error identification (describe the error)
- **3.3.2** Labels or instructions for inputs
- 🆕 **3.3.7** Redundant entry (don't make users re-enter information already given)
- 🆕 **3.3.8** Accessible authentication (no cognitive tests such as transcription; allow paste and password managers)

### Robust
- **4.1.2** Name, role, value for all UI components
- **4.1.3** Status messages announced without moving focus

## Google / Material Accessibility Standards

Apply these alongside WCAG. They are often stricter.

- **Touch targets:** at least **48 × 48 dp** on Android and Material (about 9 mm physical), with 8 dp between targets. WCAG 2.5.8 AA requires only 24 × 24 px, and 2.5.5 (AAA) asks for 44 × 44 px. Report each threshold separately.
- **Color roles:** M3 `on-*` / container role pairs are designed to meet contrast. Flag any custom pairs and any text placed on a non-paired role.
- **Contrast levels:** M3 supports standard, medium, and high contrast schemes. Check that the design supports the user's system contrast setting where the platform offers one.
- **Font scaling:** Layouts must survive Android font scale up to 200% and browser zoom up to 200% without clipping or overlap. Use sp for text, never fixed-height text containers.
- **Labels:** Every actionable icon needs a `contentDescription` (Android) or accessible name (web). Decorative images get `null` or `alt=""`. Don't put words like "button" or "image" in the label, because the platform announces the role.
- **Grouping and traversal:** Group related content so TalkBack reads it as one unit (e.g. a list item's title and metadata), and check that traversal order matches visual order.
- **Motion:** Respect "Remove animations" (Android) and `prefers-reduced-motion`. Nothing flashes more than 3 times per second.

## Common Issues

1. Insufficient color contrast
2. Missing form labels
3. No keyboard access to interactive elements
4. Missing alt text on meaningful images
5. Focus traps in modals
6. Missing ARIA landmarks
7. Auto-playing media without controls
8. Time limits without extension options
9. Icon-only buttons without accessible names
10. Touch targets under 48 dp, often 24 dp icons with no padding
11. Focus hidden behind sticky headers or cookie banners (2.4.11)

## Testing Approach (Google tooling)

1. **Automated scan:** Lighthouse accessibility audit in Chrome DevTools (built on axe-core) for web. **Accessibility Scanner** app and Android Studio / Espresso **Accessibility Test Framework** checks for Android. Automated tools catch only about 30–40% of issues.
2. **Keyboard-only navigation:** Tab, Shift+Tab, Enter, Space, Escape, arrow keys. On Android, also try a hardware keyboard and Switch Access.
3. **Screen reader testing:** **TalkBack** (Android), **ChromeVox** (ChromeOS), VoiceOver (iOS/macOS), NVDA (Windows).
4. **Color contrast verification:** Chrome DevTools color picker contrast ratio and CSS Overview, or the Scanner app.
5. **Zoom and font scale:** 200% browser zoom, 320 px reflow, Android font size and display size at maximum.
6. **Emulate vision deficiencies:** Chrome DevTools > Rendering > "Emulate vision deficiencies".

## Output

```markdown
## Accessibility Audit: [Design/Page Name]
**Standard:** WCAG 2.2 AA + Material/Android accessibility | **Date:** [Date]

### Summary
**Issues found:** [X] | **Critical:** [X] | **Major:** [X] | **Minor:** [X]

### Findings

#### Perceivable
| # | Issue | WCAG Criterion | Severity | Recommendation |
|---|-------|---------------|----------|----------------|
| 1 | [Issue] | [1.4.3 Contrast] | 🔴 Critical | [Fix] |

#### Operable
| # | Issue | WCAG Criterion | Severity | Recommendation |
|---|-------|---------------|----------|----------------|
| 1 | [Issue] | [2.1.1 Keyboard] | 🟡 Major | [Fix] |

#### Understandable
| # | Issue | WCAG Criterion | Severity | Recommendation |
|---|-------|---------------|----------|----------------|
| 1 | [Issue] | [3.3.2 Labels] | 🟢 Minor | [Fix] |

#### Robust
| # | Issue | WCAG Criterion | Severity | Recommendation |
|---|-------|---------------|----------|----------------|
| 1 | [Issue] | [4.1.2 Name, Role, Value] | 🟡 Major | [Fix] |

### Color Contrast Check
| Element | Foreground | Background | Ratio | Required | Pass? |
|---------|-----------|------------|-------|----------|-------|
| [Body text] | [color] | [color] | [X]:1 | 4.5:1 | ✅/❌ |

### Keyboard Navigation
| Element | Tab Order | Enter/Space | Escape | Arrow Keys |
|---------|-----------|-------------|--------|------------|
| [Element] | [Order] | [Behavior] | [Behavior] | [Behavior] |

### Touch Targets
| Element | Size | WCAG 2.5.8 (24px) | Material (48dp) |
|---------|------|-------------------|-----------------|
| [Icon button] | [X × Y] | ✅/❌ | ✅/❌ |

### Screen Reader (TalkBack / VoiceOver / NVDA)
| Element | Announced As | Issue |
|---------|-------------|-------|
| [Element] | [What SR says] | [Problem if any] |

### Priority Fixes
1. **[Critical fix]** — Affects [who] and blocks [what]
2. **[Major fix]** — Improves [what] for [who]
3. **[Minor fix]** — Nice to have
```

## If Connectors Available

If **~~design tool** is connected:
- Inspect color values, font sizes, and touch targets directly from Figma
- Check component ARIA roles and keyboard behavior in the design spec

If **~~project tracker** is connected:
- Create tickets for each accessibility finding with severity and WCAG criterion
- Link findings to existing accessibility remediation epics

## Tips

1. **Start with contrast and keyboard** — These catch the most common and impactful issues.
2. **Test with real assistive technology** — My audit is a great start, but manual testing with TalkBack, VoiceOver, or NVDA catches things I can't.
3. **Prioritize by impact** — Fix issues that block users first, polish later.
