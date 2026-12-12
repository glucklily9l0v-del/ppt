---
name: ux-copy
description: Write or review UX copy — microcopy, error messages, empty states, CTAs — following Material Design content guidance and the Google developer documentation style guide. Trigger with "write copy for", "what should this button say?", "review this error message", or when naming a CTA, wording a confirmation dialog, filling an empty state, or writing onboarding text.
argument-hint: "<context or copy to review>"
---

# /ux-copy

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../../CONNECTORS.md).

Write or review UX copy for any interface context. The default house style is **Google's**: Material Design content design and the Google developer documentation style guide. For the full rule table and pattern recipes, read [Google writing reference](../../references/google-writing-style.md). If the user supplies a brand voice guide, it wins over these defaults.

## Usage

```
/ux-copy $ARGUMENTS
```

## What I Need From You

- **Context**: What screen, flow, or feature?
- **User state**: What is the user trying to do? How are they feeling?
- **Tone**: Formal, friendly, playful, reassuring?
- **Constraints**: Character limits, platform guidelines?

## Principles

1. **Clear**: Say exactly what you mean. No jargon, no ambiguity.
2. **Concise**: Use the fewest words that convey the full meaning.
3. **Consistent**: Same terms for the same things everywhere.
4. **Useful**: Every word should help the user accomplish their goal.
5. **Human**: Write like a helpful person, not a robot.

## Google Style Defaults

- **Sentence case** for buttons, titles, headings, menu items, and tabs
- Address the user as **"you"**. Use active voice and present tense.
- **Device-neutral verbs**: "select" or "choose" over "click" or "tap" unless the platform is specific
- **No "please" or "sorry"** in routine UI. Save apologies for real failures caused by the product.
- **No end punctuation** on single-sentence labels, buttons, tooltips, and snackbars
- **Numerals** for numbers ("3 files"). Contractions are OK.
- **Don't blame the user**: "That password doesn't match", not "You entered a wrong password"
- **Front-load** the important words. Users scan.
- No ALL CAPS for emphasis. No exclamation marks except real celebration.

## Copy Patterns

### CTAs
- Start with a verb: "Start free trial", "Save changes", "Download report"
- Be specific: "Create account" not "Submit"
- Match the outcome to the label

### Error Messages
Structure: What happened + Why + How to fix
- "Payment declined. Your card was declined by your bank. Try a different card or contact your bank."

### Empty States
Structure: What this is + Why it's empty + How to start
- "No projects yet. Create your first project to start collaborating with your team."

### Confirmation Dialogs (Material)
- Title as a specific question: "Delete 3 files?" or "Discard draft?", not "Are you sure?"
- Body describes consequences: "This can't be undone"
- Buttons: dismissive first, then the confirming action that repeats the title verb ("Cancel" · "Delete"). Never "OK" / "Cancel" for destructive actions.

### Snackbars (Material)
- Brief status of a completed process: "Message archived"
- At most one action, usually "Undo". Never put critical information in a snackbar because it times out.

### Tooltips
- Concise, helpful, never obvious

### Loading States
- Set expectations, reduce anxiety

### Onboarding
- Progressive disclosure, one concept at a time

## Voice and Tone

Adapt tone to context:
- **Success**: Celebratory but not over the top
- **Error**: Empathetic and helpful
- **Warning**: Clear and actionable
- **Neutral**: Informative and concise

## Output

```markdown
## UX Copy: [Context]

### Recommended Copy
**[Element]**: [Copy]

### Alternatives
| Option | Copy | Tone | Best For |
|--------|------|------|----------|
| A | [Copy] | [Tone] | [When to use] |
| B | [Copy] | [Tone] | [When to use] |
| C | [Copy] | [Tone] | [When to use] |

### Rationale
[Why this copy works — user context, clarity, action-orientation]

### Google Style Check
| Rule | Pass? | Note |
|------|-------|------|
| Sentence case | ✅/❌ | |
| "You" + active voice | ✅/❌ | |
| Device-neutral verbs | ✅/❌ | |
| No "please"/"sorry"/blame | ✅/❌ | |
| Punctuation & numerals | ✅/❌ | |

### Localization Notes
[Anything translators should know: idioms to avoid, 30–40% text expansion, ICU plurals instead of joined fragments, RTL, cultural context]
```

## If Connectors Available

If **~~knowledge base** is connected:
- Pull your brand voice guidelines and content style guide
- Check for existing copy patterns and terminology standards

If **~~design tool** is connected:
- View the screen context in Figma to understand the full user flow
- Check character limits and layout constraints from the design

## Tips

1. **Be specific about context** — "Error message when payment fails" is better than "error message."
2. **Share your brand voice** — "We're professional but warm" helps me match your tone.
3. **Consider the user's emotional state** — Error messages need empathy. Success messages can celebrate.
