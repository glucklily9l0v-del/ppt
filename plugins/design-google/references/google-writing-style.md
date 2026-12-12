# Google Writing References — UX Copy Quick Reference

Sources:
- Material Design 3 — Content design: https://m3.material.io/foundations/content-design
- Google developer documentation style guide: https://developers.google.com/style
- Android — Writing for UI / Material writing guidance: https://developer.android.com
- Google Technical Writing courses: https://developers.google.com/tech-writing

## Core principles (Material content design)

1. **Clear:** Use plain words and say what happens.
2. **Concise:** Put the most important words first and cut filler. Users scan, they don't read.
3. **Useful:** Every string should help the user decide or act.
4. **Consistent:** Use one term per concept across the product. Keep a glossary.
5. **Accessible and global:** Use simple sentence structures, no idioms, and room for translation.

## Style rules

| Rule | Do | Don't |
|------|----|-------|
| Sentence case for UI text, buttons, titles, and headings | "Create new folder" | "Create New Folder" |
| Address the user as "you" | "Your files are synced" | "The user's files are synced" |
| Avoid "my" in navigation unless the user is speaking | "Your account" | "My Account" (mixed voices) |
| Active voice, present tense | "Drive saved your file" | "The file has been saved" |
| Lead with the goal, then the action | "To share, tap Share" | "Tap Share to share" (when the goal matters most) |
| Use "select" or "choose" for device-neutral actions | "Select a file" | "Click on the file" (excludes touch, keyboard, and assistive tech) |
| Skip "please" and "sorry" in routine UI | "Enter a password" | "Please enter your password" |
| No end punctuation on single-sentence labels, buttons, tooltips, or headings | "Saved to Drive" | "Saved to Drive." |
| Numerals for numbers | "3 files" | "three files" |
| Contractions are fine and sound human | "can't", "you'll" | "cannot" in a friendly context |
| Don't blame the user | "That password doesn't match" | "You entered the wrong password" |
| Avoid exclamation marks except real celebration | "Payment sent" | "Success!!" |
| No ALL CAPS for emphasis (screen readers may spell it) | Use weight or color | "WARNING" |
| Serial (Oxford) comma | "photos, videos, and files" | "photos, videos and files" |

## Pattern recipes

**Buttons:** Use a verb or a verb + noun that names the result ("Save", "Send invite", "Delete 3 files"). Dialog buttons repeat the action from the title and go in the order dismissive, then confirming ("Cancel", "Delete").

**Dialog titles:** Ask a specific question or state the action ("Discard draft?", "Delete 3 photos?"). Don't use "Are you sure?" or "Warning".

**Error messages:** State what happened, why if it helps, and how to fix it. Put the message next to its cause (inline for fields). Keep the user's input.
- "Can't connect. Check your internet connection and try again."
- Field: "Enter an email address like name@example.com"

**Snackbars:** Show a short status of a process, with at most one action (often "Undo"). Snackbars disappear on their own, so never put critical information in one.

**Empty states:** Say what will show here, why it's empty if that isn't obvious, and add one action to fill it.

**Onboarding:** Show the benefit first and explain one concept per screen. Let users skip.

**Placeholder vs. label:** Never use placeholder text as the only label. Keep the label visible.

## Localization

- Expect strings to grow 30–40% in translation (more for very short strings). Don't rely on fixed widths.
- Don't build sentences by joining string fragments. Use full strings with ICU plural and select placeholders.
- Avoid idioms, puns, culture-specific references, and directional words such as "left" and "right" (they flip in RTL).
- Use locale-aware date, time, number, and currency formatting.
