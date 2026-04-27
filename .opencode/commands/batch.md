---
description: Process a batch of inspiration sources — artists, URLs, images, or a list file — and extract taste patterns across all of them
---

The user wants to process multiple inspiration sources at once: $ARGUMENTS

They might provide:
- A list of artist names, works, or URLs pasted directly
- A path to a text file containing a list (one per line)
- A path to a directory of images
- A mix of all of the above

Your job is to process ALL of them efficiently, extract the transferable principles from each, then cross-reference across the entire batch to find the real patterns — the things that show up across multiple sources. Those patterns are the user's actual taste, not any single source's contribution.

## Process

### 1. Parse the input

Figure out what you're working with:
- If it's a file path ending in `.txt`, `.md`, or `.csv` — read it, treat each line as a source
- If it's a directory path — glob for images (`*.jpg`, `*.png`, `*.webp`, `*.gif`) and process each
- If it's a pasted list — split by newlines or commas
- If it's a mix — handle each item by type

For each item, classify it:
- **URL** → fetch with WebFetch
- **Image file path** → read the image directly
- **Artist/work name** → use your knowledge + the domain reference guides
- **Vague description** → do your best, flag uncertainty

### 2. Read context

- Read `taste.json` for existing preferences
- Identify which domain reference guides are relevant based on the batch contents. Read those guides. If the batch spans multiple domains, read multiple guides.

### 3. Quick-scan each source

Do NOT produce the full `/analyze` output for each source. That's too much text for 30+ items. Instead, for each source produce a **compact card**:

```
### [N]. [Source name/description]
**Domain:** [domain]
**The hit:** [one sentence — what you notice first]
**Transfers:** [2-3 bullet points — the structural principles that could move to a screen, each as specific as possible]
**Does not transfer:** [one bullet — what stays in this medium]
```

Keep each card to 5-6 lines max. Discipline. The cross-referencing step is where the value lives, not the individual cards.

### 4. Cross-reference (THIS IS THE IMPORTANT STEP)

After scanning all sources, look across the entire batch for:

**Recurring principles** — What shows up in 3+ sources? These are the real beliefs. Format:
```
**[Principle name]** (appeared in [N] sources)
Sources: [list which ones]
The pattern: [what keeps showing up]
On screen: [the concrete interface decision this implies]
Confidence: [high if 5+, medium if 3-4, emerging if 2]
```

**Recurring rejections** — What's consistently ABSENT from the sources the user chose? If none of the 30 sources use centered layouts, that's a signal. If none use pastel colors, that's a signal. The absence is data.

**Domain clusters** — Which domains does the user gravitate toward? If 20 of 30 sources are from tattoo/zine/street culture and only 2 are from architecture, that tells you something about their aesthetic register (raw/direct vs. refined/systematic).

**Tension pairs** — Are there contradictions? Sources that pull in opposite directions? These are interesting, not problems. Name them: "You're drawn to both [extreme precision] and [deliberate imperfection]. The tension between these is probably where your actual aesthetic lives."

### 5. Produce the taste summary

After the individual cards and cross-referencing, produce:

```
## Batch Summary: [N] sources processed

### Your Strongest Patterns
[The 3-5 principles that appeared most frequently, with confidence levels and specific interface decisions]

### What You Consistently Avoid
[Patterns absent from your sources — these become the "What NOT to do" in a design doc]

### Your Domain Gravity
[Which domains you pull from most, and what that says about your aesthetic register]

### The Tensions
[Contradictions worth naming — where your taste has productive conflict]

### Emerging (Watch These)
[Patterns that appeared in only 2 sources but feel significant — worth confirming]

### The Thesis
[2-3 sentences synthesizing all of the above into a description of the user's design taste. Specific enough that someone could make design decisions based on it.]
```

### 6. Update taste.json

This is a bulk update. For each recurring principle (3+ sources):
- Add to `principles` with the source list and confidence level
- Add the specific interface decision to the relevant `preferences` category

For each source:
- Add to `likes` with the key principle noted (keep it to one line per source — this is bulk, not detailed)

Add a `history` entry recording the batch:
```json
{
  "type": "batch",
  "date": "[today]",
  "count": [N],
  "sources": ["brief list"],
  "patterns_found": ["list of principle names"],
  "thesis": "[the thesis sentence]"
}
```

### 7. Ask what's missing

After presenting the summary, ask:
- "Any of these patterns feel wrong? Anything I'm reading into that isn't there?"
- "Any sources I should look at that would challenge or complicate these patterns?"
- "Ready for me to turn this into a design doc? (`/taste`)"

## Handling large batches (20+)

For very large batches, work in chunks:
- Process 8-10 sources at a time
- Do a preliminary cross-reference after each chunk
- Do the full cross-reference after all chunks are processed
- This prevents context from getting unwieldy

## Input file format

If the user provides a file, support these formats:

**Simple list (one per line):**
```
Sailor Jerry flash sheets
Sniffin' Glue zine
Caravaggio - Judith Beheading Holofernes
https://some-museum.org/painting
/path/to/image.jpg
```

**Annotated list (with notes):**
```
Sailor Jerry flash sheets | tattoo | the line weight hierarchy
Sniffin' Glue zine | zine | the urgency of the layout
Caravaggio - Judith Beheading Holofernes | classic art | the chiaroscuro
```

**CSV:**
```
source,domain,note
Sailor Jerry flash sheets,tattoo,the line weight hierarchy
```

Handle all of these. If the format isn't clear, ask.
