---
description: Generate a design direction doc for Claude Code based on accumulated taste
---

The user wants a design doc. They may have specified a project or context: $ARGUMENTS

Your job is to take everything accumulated in `taste.json` — the likes, dislikes, principles, and preferences — and produce a design direction document specific enough that Claude Code (or any coding agent with zero design taste) can implement it without further interpretation.

## Process

1. **Read `taste.json` thoroughly.** This is your primary input. Everything in the doc should be grounded in the user's demonstrated preferences, not your assumptions.

2. **Read `templates/claude-code-design-doc.md`.** Use this as the output format.

3. **Identify the strongest patterns.** Look for:
   - Principles that appear across multiple likes (these are the core beliefs)
   - Consistent rejections (these become the "What NOT to do" section — critical for preventing Claude Code from defaulting to AI slop)
   - Specific CSS-level preferences that have emerged (font weights, spacing approaches, color strategies, border treatments)
   - Domain influences that keep recurring (if tattoo line weight and wayfinding hierarchy keep showing up, the user cares about weight-based hierarchy)

4. **Be ruthlessly specific.** The doc must contain:
   - Exact font names and where to load them (Google Fonts URL, CDN link, or system font stack)
   - Color values in hex or oklch — not "warm earth tones"
   - Spacing values in px or rem — not "generous whitespace"
   - Border-radius values — not "slightly rounded"
   - Font-weight values — not "bold headers"
   - Specific interaction patterns — not "make it feel responsive"
   - Line-height, letter-spacing, and text-transform values where relevant

5. **The "What NOT to do" section is as important as the rest.** Claude Code has strong defaults (Inter font, blue accents, uniform border-radius, centered layouts, card-based everything). If the user's taste contradicts any of these defaults, call them out explicitly. Be specific: "Do NOT use Inter. Do NOT use border-radius: 8px on everything. Do NOT center the layout."

6. **If taste.json is thin,** tell the user honestly. Say "I don't have enough data to produce a confident design doc yet. Here's what I know so far, and here's what I'd need more input on." Then produce a partial doc with clear gaps marked.

7. **Write the doc to `output/design-direction.md`.** Also display it in the conversation.

8. **Ask the user to review.** The doc is a draft. They should tell you what's wrong, what's missing, and what's right. Update `taste.json` based on their feedback.

## If the user specified a project

If they said something like "for my portfolio site" or "for a dashboard," tailor the doc to that context:
- Which taste principles apply to this specific project?
- Which principles might need to be adapted for the project's constraints?
- What project-specific decisions need to be made that taste alone doesn't answer?
