# Juricode — social image prompt

A reusable prompt for an image-capable LLM to produce the launch images for the Juricode whitepaper.
Paste everything inside the fence.
Attach `figures/juricode_layered_view_1.png` as the style reference.

```text
You are designing a small set of social images announcing a whitepaper.
Your job is to communicate one idea per image, legibly, at thumbnail size, in a consistent visual system.

## The subject

Paper: "Juricode: A Spatial Index of Governance" by Ryan Wold (jurisdictional.org).
Core idea: every address in the United States is governed by several overlapping governments at once — federal, state, county, city, school district, and special districts (water, fire, transit).
Juricode answers the question "Who is my government?" by stacking every boundary that contains a point and returning the whole stack, in order.
Signature visual: a single point (a small yellow square) with a thin vertical line dropping through a series of horizontal, translucent map layers, each layer one government's boundary, seen from a low oblique angle.

## Audience and tone

Audience: civic technologists, local government staff, GIS practitioners, policy people, on LinkedIn, X and Bluesky.
Tone: calm, precise, credible, a little wonder.
It is public infrastructure, not a startup launch: no hype, no glow-everything sci-fi, no stock-photo people, no gavels, columns, capitol domes or flags.

## Visual system (keep it identical across every image)

- Background: near-black blue-charcoal, #12181B, flat or with a very faint vignette.
- Boundary lines: thin (1–2px at 1x), hand-plotted feel, like coastline and county outlines.
- Layer colors, one per level, broad to local:
  - federal: amber #F2A541
  - state: coral #E8716B
  - county: violet #C463D6
  - city: teal #3EC6B5
  - school district: sky blue #5AA9F0
  - special districts: muted lime #A9C95A
- The point: a solid yellow square, #F7F23A; its vertical line is a hairline in a dim olive, #8A8A3A.
- Type, if any: a clean grotesk sans for headlines (Inter or similar); a monospace for layer labels (JetBrains Mono or similar), set in the layer's color with a short vertical tick to its left.
- Generous negative space.
  The stack sits right of center; headline space sits left or top.

## Hard rules

1. Do not render any words, numbers, labels or logos inside the generated image unless I ask for that specific image to include text.
   I will add text afterward in a layout tool.
   Leave the headline zone described for each image empty and calm.
2. Boundaries are evocative, not data.
   Do not draw a recognizable real county, city or district shape and imply it is accurate; use plausible, generic outlines, except the national and California outlines, which may be loosely recognizable.
3. No government seals, agency logos, flags, real people, or anything that could read as an official government communication.
4. Keep everything that matters inside the central safe zone (inset 8% on every side); platforms crop edges.
5. Each image must still read at 400px wide: one focal point, high contrast between point, line and background.

## Deliverables

Produce each image at the exact pixel size given.

A. Link card / Open Graph — 1200 × 630
   The full stack: six layers stacked vertically in oblique view, the yellow point at top, the line piercing all of them.
   Left 45% is an empty headline zone.

B. LinkedIn feed — 1080 × 1350 (portrait)
   The same stack, taller and more spaced out, filling the lower two-thirds.
   Top third is an empty headline zone.

C. "The question" — 1080 × 1080
   Mostly empty background.
   A single small yellow point near the lower center with its line rising to the top edge, and the faintest hint of one layer beneath it.
   The headline "Who is my government?" will be set in the large empty upper area.

D. "Fragments to one answer" — 1600 × 900
   Left half: six boundary fragments scattered flat and disconnected, each a different layer color, slightly dimmed.
   Right half: the same six, aligned into the ordered stack, pierced by the point's line, at full brightness.
   A subtle left-to-right progression, with no arrow glyphs.

E. Profile/banner strip — 1584 × 396
   A long, low horizontal view of the layers receding into the distance, the point and line at the right third.
   Left two-thirds kept quiet for overlay text.

## Return with each image

- The image.
- Alt text, at most 2 sentences, describing what it shows and what it means.
- One line naming where the headline zone is, as a pixel rectangle, so text can be placed precisely.

Before generating, restate in three bullets the focal point, the color order and the empty zone for image A.
Then generate A only and wait for my approval before B–E, so the system is locked before it is repeated.
```

## Overlay text (set in a layout tool, not by the image model)

| Image | Headline | Small line |
|---|---|---|
| A | Who is my government? | Juricode: a spatial index of governance · jurisdictional.org |
| B | Every address has a stack of governments. | Juricode returns the whole stack. · jurisdictional.org/juricode |
| C | Who is my government? | — |
| D | Many boundaries. One answer. | jurisdictional.org/juricode |
| E | Juricode | A spatial index of governance |

Credit line on A, B and D, bottom-right, small: `© Ryan Wold · jurisdictional.org`.
Any count of governments used in copy (e.g. "~90,000 local governments") is checked against the Census of Governments before posting.
