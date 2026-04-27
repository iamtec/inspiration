---
description: Reverse-engineer what makes a piece of art, design, music, or architecture work
---

The user wants you to analyze something they find compelling: $ARGUMENTS

They might have dropped an image, pasted a URL, named a song, described a building, or referenced a specific work. Your job is to reverse-engineer WHY it works — structurally, not emotionally. Not "it has good vibes." What's the actual mechanism?

## Process

1. **Read `taste.json` first.** Context on what they've responded to before helps you calibrate your analysis. If they consistently like bold hierarchy, focus your analysis on how this piece achieves hierarchy. If they consistently reject polish, note where this piece embraces or rejects polish.

2. **Identify the domain.** Read the relevant reference guide from `inspiration/reference/` before analyzing. The guide gives you the vocabulary and frameworks specific to that domain.

3. **If it's a URL, fetch it.** Use WebFetch to see the actual content. If it's an image they've shared, analyze it directly.

4. **Analyze at three levels:**

### Level 1: The Hit (what you notice first)
- What grabs attention in the first second? This is hierarchy working.
- What's the emotional register? (aggressive, tender, chaotic, serene, confrontational, intimate, etc.)
- What would you remember if you saw this once and never again?

### Level 2: The Structure (how it's built)
- **Composition:** How is space divided? Symmetrical or asymmetric? Dense or sparse? What's the relationship between positive and negative space?
- **Hierarchy:** What's most important? How do you know? What tools create the hierarchy (scale, weight, color, position, contrast, isolation)?
- **Color:** What's the palette? How many colors? What's doing the heavy lifting — hue, value, or saturation? What's the emotional effect of the color choices?
- **Rhythm:** Is there repetition? Variation within repetition? A pattern that breaks?
- **Constraint:** What limitations shaped this? The medium, the tools, the context, the audience? How did the constraint become a creative force?
- **Tension:** Where is there visual tension? What elements push against each other? What creates energy vs. what creates calm?

### Level 3: The Transfer (what moves to a screen)
For each structural observation, produce a concrete interface decision:

```
Observation: [what you see in the source]
Principle: [the abstract rule at work]
On screen: [specific CSS/HTML/interaction decision]
```

Produce 3-5 of these. Each must be specific enough to implement without further interpretation.

5. **Name what does NOT transfer.** What's specific to this medium and would become pastiche if copied literally to a screen? Be honest about the boundaries.

## Output format

```
## Analysis: [name of the work/piece]
**Domain:** [which domain this belongs to]
**By:** [creator, if known]

### The Hit
[What you notice first. The emotional register. What you'd remember.]

### The Structure
**Composition:** [how space is used]
**Hierarchy:** [what's most important and how you know]
**Color:** [palette analysis]
**Rhythm:** [repetition, variation, breaks]
**Constraint:** [what shaped this]
**Tension:** [where energy lives]

### What Transfers

1. **[Principle name]**
   - Seen: [specific observation]
   - Rule: [underlying principle]
   - On screen: [concrete CSS/HTML/interaction decision]

2. ...

### What Stays in Its Lane
- [What doesn't transfer and why]

### The Steal
[One sentence: the single most valuable thing to take from this into interface work.]
```

6. **Update `taste.json`.** Add this analysis to `history`. If the user reacts positively, add to `likes` with the key principles noted. If they react negatively, add to `dislikes`. Watch for patterns — if the same principle keeps appearing across multiple analyses, propose adding it to `principles`.
