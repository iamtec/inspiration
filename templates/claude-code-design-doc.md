# Design Direction: [Project Name]

> This document is a set of specific instructions for a coding agent (Claude Code, Cursor, etc.) to implement a design that matches the user's taste. Every value is concrete. Every instruction is implementable without further interpretation. If something is ambiguous, the coding agent should ask — not guess.

## Inspiration Sources
- [Source 1]: [one-line summary of what we're taking from it]
- [Source 2]: [one-line summary]

## The Thesis
[2-3 sentences: what this project should FEEL like, grounded in the inspiration sources. Specific enough that two developers would make similar choices based on this description alone.]

---

## Typography

**Primary font:** [exact font name] — load from [exact URL or CDN or system font stack]
**Secondary font:** [exact font name, if any] — load from [exact URL]

**Scale:**
- Display/hero: [size in px or clamp()] / [weight] / [line-height] / [letter-spacing]
- H1: [size] / [weight] / [line-height] / [letter-spacing]
- H2: [size] / [weight] / [line-height] / [letter-spacing]
- H3: [size] / [weight] / [line-height] / [letter-spacing]
- Body: [size] / [weight] / [line-height] / [letter-spacing]
- Small/caption: [size] / [weight] / [line-height] / [letter-spacing]
- Label/UI: [size] / [weight] / [line-height] / [letter-spacing] / [text-transform if any]

**Hierarchy strategy:** [How is hierarchy primarily created? Weight? Size? Color? A combination? Be specific about the primary lever.]

---

## Color

**Background:** [hex or oklch value]
**Surface (cards, panels):** [hex or oklch value]
**Primary text:** [hex or oklch value]
**Secondary text:** [hex or oklch value]
**Tertiary text / muted:** [hex or oklch value]
**Accent / interactive:** [hex or oklch value]
**Accent hover:** [hex or oklch value]
**Destructive / error:** [hex or oklch value]
**Success:** [hex or oklch value]
**Border / divider:** [hex or oklch value]

**Palette strategy:** [What's the emotional register? Warm/cool? Saturated/muted? Tinted neutrals? What's the accent doing — drawing attention or carrying brand?]

**Dark mode:** [If applicable: specific value overrides, not just "invert." Or: "No dark mode — this is a light-only design."]

---

## Layout & Space

**Max content width:** [value in px or rem]
**Grid:** [CSS grid template or description — e.g., "single column at max 680px, centered" or "sidebar 280px + main 1fr"]
**Base spacing unit:** [value in px]
**Spacing scale:** [list of values — e.g., 4, 8, 12, 16, 24, 32, 48, 64, 96]

**Spacing rules:**
- Between related items: [value]
- Between sections: [value]
- Page padding (desktop): [value]
- Page padding (mobile): [value]
- Card/panel padding: [value]

**Layout personality:** [Centered and symmetrical? Left-aligned and asymmetric? Dense? Spacious? What's the compositional approach?]

---

## Borders & Surfaces

**Border-radius:** [specific values for different contexts — e.g., "0 for containers, 4px for buttons, 2px for inputs, 50% for avatars"]
**Border-width:** [if borders are used — specific values, e.g., "1px for dividers, 2px for active states"]
**Border-color:** [value]
**Shadow strategy:** [specific box-shadow values, or "no shadows" if that's the choice]
**Surface differentiation:** [How do you tell one surface from another? Background color shift? Border? Shadow? Spacing alone?]

---

## Interaction & Motion

**Transition duration:** [value for standard interactions — e.g., "150ms for hovers, 300ms for state changes"]
**Easing:** [specific easing function — e.g., "cubic-bezier(0.16, 1, 0.3, 1)"]
**Hover states:** [what changes on hover — color shift? Underline? Scale? Be specific.]
**Focus states:** [what the focus ring looks like — color, offset, width]
**Active states:** [what changes on click/press]
**Loading states:** [skeleton screens? Spinner? Fade? Be specific.]

---

## Voice & Copy

**Tone:** [1-2 words — e.g., "direct and human" or "precise and minimal"]
**Error messages:** [pattern — e.g., "First person, present tense, under 15 words. Example: 'That file's too big. Try under 10MB.'"]
**Empty states:** [pattern — e.g., "One sentence explaining what goes here + one action to get started"]
**Labels:** [pattern — e.g., "Plain language, no jargon. 'Your stuff' not 'Asset Management'"]
**Button text:** [pattern — e.g., "Verb + noun. 'Save changes' not 'Submit'. 'Delete project' not 'Confirm deletion'."]

---

## What NOT to Do

**CRITICAL: The coding agent MUST read this section. These are the specific defaults to override.**

- [ ] Do NOT use [font name] — it's the default and has no personality
- [ ] Do NOT use [color] as the accent — it's the AI default
- [ ] Do NOT use border-radius: [value] on everything — [what to do instead]
- [ ] Do NOT center everything — [what to do instead]
- [ ] Do NOT use identical card grids — [what to do instead]
- [ ] Do NOT use [specific pattern] — [why and what instead]
- [ ] Do NOT use gradient text on headings
- [ ] Do NOT use glassmorphism / blur effects unless specifically instructed
- [ ] Do NOT add decorative elements that don't serve hierarchy or function

---

## The Litmus Test

[One question that any design decision can be tested against. This is the taste filter. Example: "Would this feel at home in a well-curated independent bookstore?" or "Does this have the confidence of a hand-painted sign?" or "Would a tattoo artist respect this hierarchy?"]
