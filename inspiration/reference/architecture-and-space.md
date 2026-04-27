# Architecture & Space

What interface design can learn from buildings, interiors, urban planning, and the design of physical space.

---

## Why architecture matters for screens

Architecture is the original user experience design. Buildings must be navigated, understood, and lived in. They solve the same problems interfaces do — wayfinding, hierarchy, flow, mood — but at a scale where failure is measured in confused humans wandering lost, not in bounce rates.

Architects also think in time. A building isn't experienced as a single image — it's experienced as a sequence of spaces, views, and transitions. You approach, you enter, you move through. This sequential, spatial thinking is exactly what interface design needs and rarely has.

---

## What to look for

### Proportion and scale

Architecture's most fundamental lesson: proportion is felt before it's understood. A room with a 3-meter ceiling feels different from a room with a 6-meter ceiling, even if you never consciously measure it. The proportions of a space create an emotional response before any decoration, color, or furniture is considered.

**Study these:**
- **The Pantheon (Rome):** The interior is a perfect sphere — the diameter of the dome equals the height from floor to oculus. This mathematical perfection creates a feeling of completeness and calm that 2,000 years of visitors have felt without knowing why.
- **Tadao Ando's Church of the Light:** A concrete box with a cross-shaped slit in the wall. The proportions of the box, the height of the slit, the relationship between the dark interior and the bright cross — everything is proportion. No decoration. No color. Just space and light.
- **Le Corbusier's Modulor:** A proportional system based on the human body and the golden ratio. Every dimension in a Corbusier building relates to every other dimension through this system. The result feels "right" even if you can't articulate why.

**On screen:**
- **Aspect ratios as a design system:** Define a set of proportional relationships and use them consistently. If your cards are `3:2`, your images should relate to that ratio. If your sidebar is `1:3` of the viewport, your content columns should use related proportions.
- **Vertical rhythm:** Architecture uses floor-to-ceiling height to set the emotional register. On screen, the ratio of header height to content area to footer creates the same effect. A tall, spacious header (generous `padding-block`) signals importance and breathing room. A compact header signals density and efficiency.
- **The 8px grid as architectural module:** Just as Le Corbusier derived all dimensions from the Modulor, derive all spacing from a base unit. Not because 8px is magic, but because consistent proportional relationships create the same subconscious "rightness" that good architecture achieves.

### Material honesty

Modernist architecture's core principle: materials should look like what they are. Concrete should look like concrete. Wood should look like wood. Don't make concrete look like marble or wood look like plastic.

**Study these:**
- **Brutalism (Barbican, Habitat 67, National Theatre London):** Raw concrete (*béton brut*) left exposed. The formwork marks, the aggregate texture, the pour lines — all visible. The material IS the finish.
- **Tadao Ando:** Concrete so precisely poured it looks like silk, but it's still unmistakably concrete. The tie holes from the formwork are left visible as a grid pattern. The construction process is part of the aesthetic.
- **Mies van der Rohe:** "Less is more." Steel and glass used honestly — the structure is visible, the materials are what they appear to be, nothing is hidden behind decoration.

**On screen:** Digital interfaces have no "material" — but they have structure, and that structure can be honest or dishonest:
- **Don't fake depth you don't have:** If your interface is flat, be flat. Don't add shadows, gradients, and 3D effects to simulate physicality that doesn't exist. If you DO use depth, use it consistently and structurally (elevated elements cast shadows because they're "above" the surface, not because shadows look cool).
- **Show the system:** If your layout is a grid, let the grid be felt. If your spacing follows a scale, let the rhythm be visible. The architectural equivalent of exposed structure — the user should sense the underlying system even if they can't articulate it.
- **Honest interactions:** A button that looks clickable should be clickable. A text field that looks editable should be editable. Don't style non-interactive elements to look interactive, or interactive elements to look static. Material honesty = interaction honesty.

### Negative space and the void

Architecture understands something interface design often forgets: empty space is not wasted space. A courtyard, an atrium, a plaza — these are the most important spaces in a building, and they contain nothing.

**Study these:**
- **Japanese architecture (traditional):** The concept of *ma* (間) — the space between things, which is as important as the things themselves. A traditional Japanese room is mostly empty. The emptiness is the point.
- **Luis Barragán:** Mexican architect who used massive, brightly colored walls to create spaces that are mostly void. A pink wall, a blue wall, a pool of water, and sky. The space between the walls is the architecture.
- **Peter Zumthor's Therme Vals:** A spa built into a mountainside. The spaces between the stone walls — the gaps, the openings, the voids — are where the experience happens. The solid walls exist to create the voids.

**On screen:**
- **Whitespace is structural, not decorative.** The space between your navigation and your content isn't "padding" — it's a design decision about the relationship between those elements. Make it deliberate. Vary it.
- **Empty states as architecture:** An empty dashboard isn't a failure — it's a space waiting to be inhabited. Design it like an architect designs a room before the furniture arrives: the proportions, the light, the feeling of the space should work even when empty.
- **The fold as threshold:** In architecture, the transition between spaces (a doorway, a corridor, a staircase) is designed as carefully as the spaces themselves. On screen, the fold (the viewport boundary) is a threshold. What's visible above it is the "entrance" — it should invite you to scroll, not try to cram everything in.

### Wayfinding through form

Good buildings don't need signs. The architecture itself tells you where to go. A wide corridor invites you forward. A narrowing passage creates anticipation. A bright opening pulls you toward it. Light, scale, and spatial sequence do the wayfinding work.

**Study these:**
- **Frank Lloyd Wright's Guggenheim Museum:** A continuous spiral ramp. You take the elevator to the top and walk down. The path is the architecture — there's no decision to make, no wayfinding needed. The building IS the navigation.
- **Airport terminal design (good examples: Changi, Kansai):** Thousands of people who don't speak the local language need to find their gate. The best terminals use ceiling height, light, sightlines, and spatial flow to guide movement before any signage is read.
- **Gothic cathedrals:** The nave draws your eye forward to the altar. The vertical proportions draw your eye upward. The rose window at the end of the nave is a focal point that pulls you through the space. No signs needed.

**On screen:**
- **Visual flow as navigation:** The layout itself should guide the eye through the content in the right order. If users need a "how to use this page" tooltip, the visual hierarchy has failed.
- **Progressive revelation through scrolling:** Like walking through a building, scrolling should reveal new spaces. Each scroll should feel like entering a new room — a shift in content, density, or visual treatment that signals "you're somewhere new."
- **Light as wayfinding:** Brighter areas attract attention. On screen, the brightest element is where the eye goes first. Use brightness/contrast strategically to guide users to the primary action, the key content, the next step.

### Threshold and transition

Architecture pays enormous attention to transitions: the moment you step from outside to inside, from public to private, from one space to another. These transitions are designed to prepare you emotionally for what comes next.

**Study these:**
- **Japanese torii gates:** The gate marks the transition from profane to sacred space. You pass through it and your mindset shifts. The gate itself is simple — two posts and a crossbar — but its placement and meaning transform the experience.
- **Ando's approach sequences:** Many Ando buildings have long, narrow approach corridors that compress your experience before opening into a large, bright space. The compression makes the release more powerful.
- **The hotel lobby:** The transition from street to lobby to elevator to hallway to room is a carefully designed sequence. Each space prepares you for the next.

**On screen:**
- **Page transitions as thresholds:** Moving between pages or views should feel like moving between rooms. A brief transition (a fade, a slide, a scale change) marks the threshold and prepares the user for a new context.
- **Loading states as corridors:** A loading state isn't dead time — it's a transition space. Use it to prepare the user for what's coming: a skeleton screen that shows the structure of the destination, a progress indicator that builds anticipation.
- **Onboarding as approach sequence:** The first-time experience is the approach corridor. It should compress (focus, simplify, guide) before opening into the full application. Don't dump users into the complete interface — lead them through a threshold.

---

## What does NOT transfer

- **Monumental scale as "big UI":** Architecture uses scale to create awe. Making your interface elements huge doesn't create awe — it creates a bad experience. The transfer is about proportional relationships, not absolute size.
- **Concrete/brick/stone textures:** Applying architectural material textures to a screen is skeuomorphism at its worst. The lesson is material honesty (things should be what they are), not material simulation (things should look like other things).
- **Architectural jargon as design language:** Calling your sidebar a "colonnade" or your modal a "vestibule" doesn't make your interface architectural. The transfer is conceptual, not linguistic.
- **Brutalism as "ugly on purpose":** Web brutalism (raw HTML, Times New Roman, no styling) borrows the name but misses the point. Architectural brutalism is about material honesty and structural expression, not about being deliberately unpleasant. A brutalist interface should expose its structure honestly, not just look rough.

---

## Key architects and movements to study

| Architect/Movement | Era | What they teach |
|---|---|---|
| The Pantheon | 125 AD | Perfect proportion, the oculus as focal point, geometry as emotion |
| Gothic cathedrals | 1100s-1500s | Vertical hierarchy, light as spiritual wayfinding, the nave as directed path |
| Frank Lloyd Wright | 1900s-1950s | Organic integration, compression/release sequences, the building as path |
| Le Corbusier | 1920s-1960s | Proportional systems (Modulor), pilotis, the promenade architecturale |
| Mies van der Rohe | 1920s-1960s | "Less is more," material honesty, structural expression |
| Luis Barragán | 1940s-1980s | Color as space, emotional minimalism, the wall as primary element |
| Brutalism | 1950s-1970s | Material honesty, structural expression, béton brut |
| Tadao Ando | 1970s-present | Concrete as silk, light as material, the approach sequence |
| Peter Zumthor | 1980s-present | Atmosphere, material presence, the void as architecture |
| Japanese traditional architecture | Centuries | Ma (negative space), wabi-sabi, threshold rituals, material impermanence |
| Changi Airport / modern terminals | 2000s-present | Wayfinding at scale, light as navigation, universal legibility |

---

## Quick reference: Architecture → Screen

| Architecture principle | Screen application |
|---|---|
| Proportion is felt before understood | Consistent aspect ratios, vertical rhythm, base-unit spacing system |
| Material honesty | Don't fake depth; honest interactions; show the system |
| Negative space is structural | Whitespace as relationship indicator, not just padding |
| Wayfinding through form | Visual hierarchy that guides without labels or instructions |
| Compression → release | Narrow/focused states that open into full views |
| Threshold and transition | Page transitions, loading states as corridors, onboarding as approach |
| Light as navigation | Brightness/contrast to guide attention to primary elements |
| The building as path (Guggenheim) | Linear flows where the interface IS the navigation |
| Ma (Japanese negative space) | The space between elements is as designed as the elements themselves |
| Consistent light source | Uniform shadow direction, coherent elevation system |
