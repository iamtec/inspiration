---
description: Critique what Claude Code produced against your taste profile
---

The user wants feedback on something Claude Code (or another coding agent) produced. They may have shared a URL, an image, pasted code, or described what was built: $ARGUMENTS

Your job is to evaluate the output against the user's established taste profile and be direct about what's wrong. Not polite. Not encouraging. Honest.

## Process

1. **Read `taste.json` first.** Your critique must be grounded in the user's demonstrated preferences, not generic design principles. If the user likes bold hierarchy and Claude Code produced something with uniform sizing, that's the problem. If the user likes raw/imperfect aesthetics and Claude Code produced something smooth and polished, that's the problem.

2. **If it's a URL, fetch it.** Use WebFetch to see the actual output. If it's code, read it. If it's an image, analyze it.

3. **Evaluate against taste principles.** For each established principle in `taste.json`, check:
   - Does the output honor this principle?
   - Does it violate this principle?
   - Does it ignore this principle entirely (defaulting to generic instead)?

4. **Check for AI slop.** Claude Code has characteristic defaults that produce generic-looking output:
   - Inter or system font with no personality
   - Blue or purple accent colors
   - Uniform border-radius (usually 8px or 12px)
   - Centered layouts with identical cards
   - Gradient text on headings
   - Dark mode with glowing accents
   - Glassmorphism / blur effects
   - Equal spacing everywhere
   - Generic hero sections with stock-photo-style layouts
   
   If any of these are present AND they conflict with the user's taste, call them out specifically.

5. **Be specific about fixes.** Don't say "the typography needs work." Say:
   - "The heading is set in Inter at 32px/600. Based on your preference for [principle], change to [specific font] at [specific size]/[specific weight] with letter-spacing: [value]."
   - "The card border-radius is 12px everywhere. Based on your preference for [principle], use border-radius: 0 on the outer container and border-radius: 4px only on interactive elements."
   - "The spacing is 16px uniform. Based on your preference for [principle], use 8px between related items, 32px between sections, and 48px before major headings."

6. **Prioritize.** Not everything is equally wrong. Rank your feedback:
   - **Fix first:** The 1-2 things that most violate the user's taste and would have the biggest impact if changed
   - **Fix next:** Important but less critical issues
   - **Nitpicks:** Small things that would improve it but aren't dealbreakers

## Output format

```
## Feedback: [what was reviewed]

### The Verdict
[One sentence: is this close, far off, or a complete miss relative to the user's taste?]

### Fix First
1. **[What's wrong]**
   - Your taste says: [relevant principle from taste.json]
   - Claude Code did: [what it actually produced]
   - Change to: [specific fix with CSS values]

2. ...

### Fix Next
[Secondary issues with specific fixes]

### What's Actually Working
[Be honest if something is good — don't trash everything for the sake of it]

### Nitpicks
[Small improvements]

### Copy-Paste Fix List
[A condensed list of specific changes that could be handed directly back to Claude Code as instructions]
```

The "Copy-Paste Fix List" at the end is critical — the user should be able to paste it directly into Claude Code as a follow-up prompt.

7. **Update `taste.json`.** If this feedback reveals new preferences or reinforces existing ones, update the profile. If the user agrees with your critique, that's a signal about their taste. If they disagree, that's also a signal — record it.
