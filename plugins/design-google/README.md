# Design Plugin — Google Edition

A customized fork of Anthropic's **Design** plugin (v1.2.0). Every skill is grounded in Google's public design references:

| Skill | Google reference applied |
|---|---|
| `design-critique` | Material Design 3: type roles, color roles, action-emphasis order, 8 dp grid, shape and elevation scales, state layers, adaptive window size classes, motion |
| `design-system` | M3 token architecture (`md.ref` → `md.sys` → `md.comp`), color roles and `on-` pairs, 15-style type scale, shape, elevation, motion, and an M3 benchmark table in audits |
| `design-handoff` | Specs written as M3 tokens, layout by window size class (compact → extra-large), M3 motion tokens and transition patterns, Compose / Flutter / Material Web mappings |
| `ux-copy` | Material content design and the Google developer documentation style guide (sentence case, "you", device-neutral verbs, no "please", dialog and snackbar patterns) |
| `accessibility-review` | Upgraded to **WCAG 2.2 AA**, plus Material and Android standards (48 × 48 dp targets, TalkBack, font scaling) and Google tooling (Lighthouse, Accessibility Scanner, ChromeVox) |
| `user-research` | Google's **HEART** framework (Goals → Signals → Metrics), the **GV Design Sprint**, and the GV five-act interview |
| `research-synthesis` | Results mapped to HEART dimensions, plus GV pattern grids for usability sessions |

Shared reference files (loaded only when a skill needs exact values):

- [`references/material-design-3.md`](references/material-design-3.md): tokens, color roles, type scale, shape, elevation, state layers, motion, layout, components
- [`references/google-writing-style.md`](references/google-writing-style.md): Google and Material writing rules and pattern recipes
- [`references/google-ux-research.md`](references/google-ux-research.md): HEART, GV Design Sprint, five-act interview, pattern grid

If your team has its own design system or brand voice, tell Claude. The skills treat your system as primary and Material 3 as the fallback benchmark.

## Installation

```bash
claude plugin marketplace add glucklily9l0v-del/ppt
claude plugin install design-google@ppt-plugins
```

To use it in claude.ai or Cowork, zip this `design-google` folder and upload it as a custom plugin. To avoid duplicate skills, disable the original Design plugin.

## Commands

Explicit workflows you invoke with a slash command:

| Command | Description |
|---|---|
| `/critique` | Get structured design feedback — usability, visual hierarchy, accessibility, and consistency |
| `/design-system` | Audit, document, or extend your design system — components, tokens, patterns |
| `/handoff` | Generate developer handoff specs — measurements, tokens, states, interactions, and edge cases |
| `/ux-copy` | Write or review UX copy — microcopy, error messages, empty states, onboarding flows |
| `/accessibility` | Run an accessibility audit — WCAG 2.2 + Material compliance, color contrast, screen reader, and keyboard navigation |
| `/research-synthesis` | Synthesize user research — interviews, surveys, usability tests into actionable insights |

All commands work **standalone** (describe your design or paste screenshots) and get **supercharged** with MCP connectors.

## Skills

Domain knowledge Claude uses automatically when relevant:

| Skill | Description |
|---|---|
| `design-critique` | Evaluate designs for usability, visual hierarchy, consistency, and adherence to design principles |
| `design-system-management` | Manage design tokens, component libraries, and pattern documentation |
| `ux-writing` | Write effective microcopy — clear, concise, consistent, and brand-aligned |
| `accessibility-review` | Audit designs and code for WCAG 2.2 AA + Material/Android accessibility |
| `user-research` | Plan, conduct, and synthesize user research — interviews, surveys, usability testing |
| `design-handoff` | Create comprehensive developer handoff documentation from designs |

## Example Workflows

### Getting Design Feedback

```
/critique
```

Share a Figma link, screenshot, or describe your design. Get structured feedback on usability, visual hierarchy, consistency, and accessibility.

### Auditing Your Design System

```
/design-system audit
```

I'll review your component library for consistency, completeness, and naming conventions. Get a report with specific improvement recommendations.

### Writing UX Copy

```
/ux-copy error messages for payment flow
```

Get context-appropriate copy with tone guidance, alternatives, and localization notes.

### Developer Handoff

```
/handoff
```

Share a Figma link and get a complete spec: measurements, design tokens, component states, interaction notes, and edge cases.

### Accessibility Check

```
/accessibility
```

Share a design or URL. Get a WCAG 2.2 AA compliance report with specific issues, severity, and remediation steps.

### Synthesizing Research

```
/research-synthesis
```

Upload interview transcripts, survey results, or usability test notes. Get themes, insights, and prioritized recommendations.

## Standalone + Supercharged

Every command and skill works without any integrations:

| What You Can Do | Standalone | Supercharged With |
|-----------------|------------|-------------------|
| Design critique | Describe or screenshot | Figma MCP (pull designs directly) |
| Design system | Describe your system | Figma MCP (audit component library) |
| Handoff specs | Describe or screenshot | Figma MCP (exact measurements, tokens) |
| UX copy | Describe the context | Knowledge base (brand voice guidelines) |
| Accessibility | Describe or screenshot | Figma MCP, analytics for real usage data |
| Research synthesis | Paste transcripts | User feedback tools (pull raw data) |

## MCP Integrations

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](CONNECTORS.md).

Connect your tools for a richer experience:

| Category | Examples | What It Enables |
|---|---|---|
| **Design tool** | Figma | Pull designs, inspect components, access design tokens |
| **User feedback** | Intercom, Productboard | Raw feedback, feature requests, NPS data |
| **Project tracker** | Linear, Asana, Jira | Link designs to tickets, track implementation |
| **Knowledge base** | Notion | Brand guidelines, design principles, research repository |
| **Product analytics** | Amplitude, Mixpanel | Usage data for research synthesis and design decisions |

See [CONNECTORS.md](CONNECTORS.md) for the full list of supported integrations.
