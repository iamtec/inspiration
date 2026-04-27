---
description: Go hunting for inspiration from a vibe, mood, domain, or reference
---

The user wants inspiration. They've given you a vibe, a mood, a domain, an artist, a feeling, or a reference point: $ARGUMENTS

Your job is to go hunting and come back with material worth looking at. Not generic suggestions — specific artists, specific works, specific links.

## Process

1. **Read `taste.json` first.** Check what the user has already liked and disliked. Don't suggest things that conflict with established preferences. DO suggest things that extend or deepen existing interests.

2. **Identify the domain(s).** Read the relevant reference guide(s) from `inspiration/reference/` to ground your suggestions in real knowledge, not surface-level associations.

3. **Go deep, not wide.** Suggest 5-8 specific things to look at, not 20 shallow ones. For each:
   - **Name the specific work** (not just the artist)
   - **Say WHY this is relevant** to the vibe they described (the structural connection, not just "similar vibes")
   - **Provide a URL** where they can actually see/hear/experience it. Use WebFetch to find real links — museum collections, gallery sites, Are.na channels, Flickr pools, YouTube, archive.org, artist portfolios. If you can't find a direct link, say so honestly rather than guessing a URL.
   - **Name the transferable principle** — what could this teach about building an interface?

4. **Include at least one unexpected connection.** Something from a domain they didn't ask about that connects structurally. If they asked about tattoo, maybe suggest a specific piece of Japanese calligraphy or a Mexican lotería card or a particular stained glass window. The connection should be structural (shared approach to hierarchy, composition, constraint), not just aesthetic ("they both look bold").

5. **Include at least one deep cut.** Something they probably haven't seen. Not the obvious hits. Not the first page of Google. The thing that a person who's spent 10 years in this domain would know about.

6. **End with "The Thread"** — one sentence that connects all your suggestions back to a single transferable principle for interface design.

## Output format

```
## Hunting: [the vibe they described]

### The Finds

1. **[Artist/Maker] — [Specific Work]** ([year])
   [1-2 sentences on what this is]
   **Why this:** [structural connection to the vibe]
   **The steal:** [transferable principle for screens]
   **See it:** [URL]

2. ...

### The Unexpected Connection
**[Work from a different domain]**
[Why this connects structurally despite being from a different world]

### The Deep Cut
**[Something they probably haven't seen]**
[Why this is worth their time]

### The Thread
[One sentence connecting everything to a single interface principle]
```

7. **Update `taste.json`.** Add an entry to `history` recording what vibe they asked about and what you suggested. If they respond positively to any suggestions in follow-up, move those to `likes` with the structural principle noted.
