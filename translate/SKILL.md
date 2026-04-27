---
name: translate
description: Bridge non-design inspiration into concrete interface decisions. Takes raw inspiration and produces a design direction document with implementable choices.
user-invocable: true
argument-hint: [project name or description, or "from last inspiration"]
context: fork
aliases:
  - bridge
  - apply
---

## When to use

After `/inspiration` has been run and you have raw inspiration analysis stored. When the user says "okay, now what do we do with this?" or "apply that to the project" or "translate this into something I can build." When you need to go from "I love how this tattoo handles line weight" to "here's the border-width system for this project."

This is the bridge between looking and building. `/inspiration` extracts principles. `/translate` turns them into a design direction document with specific, implementable decisions.

## Procedure

### 1. Gather inspiration

Check for stored inspiration in memory:

```bash
$LOUPE_DIR/data/memory-venv/bin/python $LOUPE_DIR/scripts/memory_cli.py recall \
  --query "inspiration transferable principle" \
  --namespace design-history \
  --limit 20
```

Also check if `/inspiration` was run recently in this session. If the user provides inspiration directly ("I want this to feel like a punk zine"), that works too — read the relevant domain guide from `inspiration/reference/` and extract principles on the fly.

### 2. Understand the target

What are we building? Check for:
- An existing design brief (`.loupe/artifacts/design-brief.md`)
- A discovery brief (`.loupe/artifacts/discovery-brief.md`)
- The user's description of the project
- Existing code in the project (read the current state)

If none of these exist, ask: "What are we applying this to? Give me the one-sentence version of what we're building."

### 3. Filter and prioritize

Not every inspiration principle applies to every project. Filter the gathered principles:

**Keep:**
- Principles that address a real problem in the target project (hierarchy, navigation, density, mood)
- Principles that differentiate the project from its category's defaults
- Principles that the user has expressed interest in or that align with stated preferences

**Discard:**
- Principles that conflict with the project's constraints (accessibility requirements, performance budgets, platform conventions)
- Principles that would be purely decorative without functional benefit
- Principles that would require the user to explain the reference to understand the interface ("you have to know it's inspired by Japanese tattoo to get why the borders are like that")

**Flag for discussion:**
- Principles that are bold enough to be polarizing
- Principles that trade one value for another (e.g., more personality but less conventional usability)

### 4. Translate to design decisions

For each kept principle, produce a **concrete design decision** with enough specificity to implement:

```
## [Decision Name]

**Inspired by:** [source domain and specific observation]
**The principle:** [the abstract rule]
**The decision:** [what we're doing, specifically]

**Implementation:**
- [CSS property/value or HTML pattern]
- [Token or variable definition]
- [Component behavior]

**Example:**
[A code snippet or detailed description showing exactly how this manifests]

**What this replaces:**
[What the default/conventional choice would have been, and why we're not doing that]
```

### 5. Compose the direction document

Organize all translated decisions into a coherent design direction:

```markdown
# Design Direction: [Project Name]

## Inspiration Sources
- [Source 1]: [one-line summary of what we're taking from it]
- [Source 2]: [one-line summary]
- ...

## The Thesis
[2-3 sentences: what this project should FEEL like, grounded in the inspiration sources. Not abstract — specific enough that two designers would make similar choices based on this description.]

## Design Decisions

### Typography
[Translated decisions about type: scale, weight hierarchy, font choices, tracking, etc.]

### Color
[Translated decisions about palette: emotional register, accent strategy, contrast approach]

### Layout & Space
[Translated decisions about composition: grid strategy, spacing rhythm, density, negative space]

### Interaction & Motion
[Translated decisions about behavior: transition style, feedback patterns, pacing]

### Voice & Copy
[Translated decisions about language: tone, error messages, labels, personality]

### Component Patterns
[Translated decisions about specific components: card treatment, navigation model, form style]

## What We're NOT Doing
[Explicit list of conventional choices we're rejecting and why. This is as important as what we ARE doing — it prevents drift back to defaults.]

## The Litmus Test
[One question that any design decision can be tested against. Example: "Does this feel like it was made by hand, or does it feel like it was generated?" or "Would a punk zine maker approve of this hierarchy?"]
```

### 6. Store

Store the direction document:

```bash
$LOUPE_DIR/data/memory-venv/bin/python $LOUPE_DIR/scripts/memory_cli.py remember \
  --text "Design direction for [project]: [thesis]. Key decisions: [list]. Inspiration sources: [list]. Litmus test: [test]." \
  --type decision \
  --namespace project \
  --tags '["design-direction", "translated-inspiration"]' \
  --source-ref "translate-[date]"
```

Also write the full document to `.loupe/artifacts/design-direction.md` if the artifacts directory exists.

### 7. Present and discuss

Present the direction document to the user. Ask:
- "Does the thesis capture what you're going for?"
- "Any decisions that feel wrong or too far?"
- "Anything missing — a domain or principle we should pull in?"

The direction document is a living document. It should be updated as the project evolves and as new inspiration is incorporated.

## Integration with other skills

- **Receives from `/inspiration`:** The raw principles and observations that `/translate` turns into decisions.
- **Feeds into `/brief`:** The design direction can inform or replace the "Design Direction" section of a design brief.
- **Feeds into `frontend-design`:** The translated decisions are specific enough for @builder to implement directly. They're not mood — they're instructions with CSS values.
- **Feeds into `/review`:** The litmus test and "What We're NOT Doing" sections give the reviewer specific criteria to evaluate against.
- **Feeds into `/distill-taste`:** Over time, translated decisions that recur across projects become taste principles.

## The "so what" test

**CRITICAL:** Every decision in the direction document must pass the "so what" test. If a decision doesn't change anything about how the interface is built — if a developer would make the same choice without the direction document — it's not a decision. It's filler. Cut it.

Good: "Use a 3-tier border-width system (3px / 1.5px / 0.5px) inspired by tattoo line weight hierarchy, replacing the default 1px-everywhere approach."
Bad: "Use clean typography that feels modern and approachable." (This changes nothing. Everyone thinks they're doing this.)

Good: "Error messages in first person, present tense, under 10 words. 'That file's too big. Try under 10MB.' Inspired by zine voice — direct, human, no corporate buffer."
Bad: "Use friendly, human-centered copy." (This is a platitude, not a decision.)
