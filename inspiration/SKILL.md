---
name: inspiration
description: Pull design inspiration from non-design sources — tattoos, zines, classic art, street culture, architecture, craft. Extract transferable principles for interface work.
user-invocable: true
argument-hint: [domain, URL, image, or description of what you're looking at]
context: fork
aliases:
  - inspo
  - muse
---

## When to use

When starting a project and you need direction that doesn't come from looking at other SaaS apps. When the user says "I saw this tattoo" or "this zine layout is sick" or "look at how this building handles light." When you need to break out of the software design echo chamber.

Most design agents study Stripe, Linear, and Vercel. That's how you end up designing Stripe, Linear, and Vercel. This skill studies everything else — the sources that actually produce original work.

**The premise:** The best interface designers don't get their ideas from interfaces. They get them from tattoo flash sheets, Bauhaus posters, brutalist architecture, hand-lettered show flyers, Japanese woodblock prints, zine layouts, album covers, wayfinding systems, textile patterns, and the backs of cereal boxes. The transfer is where the originality lives.

## Supported domains

Each domain has a deep reference guide in the `reference/` directory. Read the relevant guide before analyzing a source from that domain.

| Domain | Reference | What it teaches |
|---|---|---|
| Tattoo | [tattoo.md](reference/tattoo.md) | Line weight hierarchy, constraint-driven design, permanence as a design filter |
| Zine & DIY print | [zine.md](reference/zine.md) | Deliberate imperfection, layout as rebellion, texture and materiality |
| Classic art | [classic-art.md](reference/classic-art.md) | Composition, color theory in practice, directing the eye, emotional weight |
| Street & vernacular | [street-and-vernacular.md](reference/street-and-vernacular.md) | Urgency, environmental context, type as image, rawness with purpose |
| Architecture & space | [architecture-and-space.md](reference/architecture-and-space.md) | Proportion, material honesty, negative space, wayfinding through form |
| Fashion & textile | [fashion-and-textile.md](reference/fashion-and-textile.md) | Pattern, rhythm, drape/flow, seasonal thinking, silhouette |
| Film & photography | [film-and-photography.md](reference/film-and-photography.md) | Framing, light as hierarchy, pacing, mood through palette |
| Music & album art | [music-and-album-art.md](reference/music-and-album-art.md) | Genre as design system, cover as compression, identity at thumbnail scale |
| Craft & maker | [craft-and-maker.md](reference/craft-and-maker.md) | Material constraints, handmade warmth, tool marks as character |
| Signage & wayfinding | [signage-and-wayfinding.md](reference/signage-and-wayfinding.md) | Clarity under pressure, environmental legibility, information hierarchy at speed |

## Procedure

### 1. Identify the source

Determine what the user is looking at and which domain it belongs to. Sources can be:
- A URL (use WebFetch or `scripts/browser.mjs` to capture)
- An image the user shares
- A description ("I saw this old boxing poster" or "think about how tattoo flash sheets are laid out")
- A general domain prompt ("pull from zine culture for this project")

If the source is a URL, screenshot it:
```bash
node scripts/browser.mjs screenshot <url> --width 1440 --height 900 --out inspo-capture.png
```

If the source is a description or general domain, work from the reference guide and your knowledge of that domain. Be specific — name real artists, real works, real movements. Don't be vague.

### 2. Read the domain guide

Before analyzing, read the relevant reference doc from `reference/`. Each guide contains:
- What to look for in that domain
- The transferable principles (what crosses over to screens)
- The non-transferable elements (what stays in that medium)
- Real examples with specific observations
- Common mistakes when borrowing from that domain

**IMPORTANT:** Read the guide first. Don't wing it. The guides contain the specific vocabulary and frameworks for extracting useful principles from each domain. Without them, analysis stays surface-level.

### 3. Analyze the source

For each source, extract:

**The immediate hit:**
- What do you notice in the first second? This is hierarchy working.
- What's the emotional register? (aggressive, tender, chaotic, serene, confrontational, intimate)
- What would you remember if you saw this once and never again?

**The structural lesson:**
- How is space used? (dense vs. sparse, structured vs. organic, symmetrical vs. asymmetric)
- How is hierarchy created? (scale, weight, position, color, contrast, isolation)
- What's the relationship between elements? (tension, harmony, rhythm, repetition, disruption)
- What constraints shaped this? (the medium, the tools, the context, the audience)

**The transferable principle:**
- What specific visual decision could move to a screen?
- What's the underlying logic, not just the surface aesthetic?
- How would this principle manifest in CSS/HTML/interaction, not as a mood board but as a concrete decision?

**What does NOT transfer:**
- What's specific to this medium and would look like cosplay on a screen?
- What would become pastiche if copied literally?

### 4. Synthesize into interface decisions

This is the critical step. Raw inspiration is useless without translation. For each transferable principle, produce a **concrete interface decision** using this pattern:

```
Source observation: [what you saw in the non-design source]
Underlying principle: [the abstract rule at work]
Interface decision: [specific CSS/HTML/interaction choice]
```

**Examples:**

```
Source: Traditional Japanese tattoo (irezumi) sleeve layout
Observation: The dragon wraps around the arm, using the body's contours as compositional guides. Negative space (untouched skin) is as deliberate as the ink.
Underlying principle: The medium's constraints become compositional tools, not limitations.
Interface decision: Let the viewport shape the layout. On narrow screens, don't just stack — let content wrap and flow like ink following the body. Use the screen edges as compositional anchors, not just boundaries to pad away from.
```

```
Source: 1970s punk zine (Sniffin' Glue)
Observation: Typewriter text mixed with hand-lettered headlines. Photocopier artifacts left in. The "mistakes" ARE the aesthetic.
Underlying principle: Controlled imperfection signals authenticity. Over-polish signals corporate.
Interface decision: Mix a precise geometric sans with a rougher display face. Don't smooth every edge — let border-radius: 0 and sharp corners coexist with rounded elements. Asymmetric spacing that feels placed by hand, not computed.
```

```
Source: Caravaggio's chiaroscuro technique
Observation: Figures emerge from near-total darkness. Light hits only what matters. Everything else recedes.
Underlying principle: Extreme contrast as hierarchy. You don't need to show everything — you need to light what matters.
Interface decision: Dark UI where the primary content area is the only bright surface. Navigation, chrome, and secondary elements sit in deep shadow (low-contrast, dark-on-dark). The content IS the light source.
```

Produce 3-5 synthesized decisions per source. Each must be specific enough to implement without further interpretation.

### 5. Store

Store the analysis in memory for future reference:

```bash
$LOUPE_DIR/data/memory-venv/bin/python $LOUPE_DIR/scripts/memory_cli.py remember \
  --text "Inspiration: [source]. Domain: [domain]. Observation: [what was seen]. Principle: [what transfers]. Interface decision: [concrete application]. Does NOT transfer: [what to avoid copying]." \
  --type context \
  --namespace design-history \
  --tags '["inspiration", "[domain]", "transferable-principle"]' \
  --source-ref "[source URL or citation]"
```

### 6. Present

```markdown
## Inspiration: [Source Name]
**Domain:** [domain]
**Source:** [URL, image reference, or description]

### The Hit
[What you notice first. The emotional register. What you'd remember.]

### What Transfers

1. **[Principle name]**
   - Seen in: [specific observation from the source]
   - The rule: [underlying principle]
   - On screen: [concrete interface decision with enough detail to implement]

2. **[Principle name]**
   - Seen in: [specific observation]
   - The rule: [underlying principle]
   - On screen: [concrete interface decision]

3. ...

### What Stays in Its Lane
- [What doesn't transfer and why]
- [What would become pastiche if copied literally]

### The Steal
[One sentence: the single most valuable thing to take from this source into the current project.]
```

## Batch mode

When given multiple sources or a general domain prompt ("pull from zine culture"):
- Analyze each source independently
- Then cross-reference: what principles appear across multiple sources? Those are the deep truths of the domain, not just one artist's quirk.
- Produce a unified set of 5-7 interface decisions that represent the domain's contribution to the project.

## Integration with other skills

- **Feeds into `/reference`:** Inspiration analysis stores to the `design-history` namespace, which `/reference` recalls during its synthesis step. This is how non-design sources influence direction-setting.
- **Feeds into `/brief`:** When writing a design brief, recall stored inspiration to ground the tone and direction in something beyond "clean and modern."
- **Feeds into `frontend-design`:** The interface decisions produced here are concrete enough for @builder to implement directly. They're not mood — they're instructions.
- **Feeds into `/distill-taste`:** Over time, inspiration patterns accumulate. When the same principle keeps emerging from different domains (tattoo line weight hierarchy + editorial type hierarchy + wayfinding scale hierarchy), that's a real belief forming.
- **Pairs with `/translate`:** For deeper synthesis work, use the `/translate` skill to take a batch of inspiration and produce a complete design direction document.

## The anti-Pinterest rule

**CRITICAL:** This skill produces interface decisions, not mood boards. Every observation must terminate in a concrete CSS/HTML/interaction choice. If the output reads like a Pinterest caption ("love the vibes of this" or "inspired by the raw energy"), it has failed. The question is always: **what does this change about the thing we're building?**

Read `antipatterns/bad-inspiration.md` for examples of inspiration-pulling gone wrong.
