# Claude Design Prompt Template

A reusable skeleton for prompting Claude Design. Fill in the brackets. Brief notes under each section explain what goes there and why.

---

## The Template / Prompt

Research Claude Design best Practices from https://www.anthropic.com/news/claude-design-anthropic-labs
to create a Claude Design Prompt. Here is the template

```
Build a [MODE] [PAGE TYPE] for "[PROJECT NAME]" — [ONE-LINE DESCRIPTION].

STRUCTURE: [HOW MANY SECTIONS AND WHAT THEY ARE]

SECTION 1 — [SECTION NAME]
- [VISUAL BASE: background color, overlays, textures]
- [TOP CHROME OR NAV: what it says, what style]
- [HEADLINE + SUBHEAD: exact copy, font treatment]
- [PRIMARY VISUAL/INTERACTIVE ELEMENT: where it sits, what it
  does at rest, how it reacts to input]
- [SUPPORTING VISUALS OR DATA LABELS]
- [INTERACTIVE CARDS OR OPTIONS: list each with its content]
- [SELECTED STATE vs UNSELECTED STATE: what changes visually]
- [DEFAULT SELECTION]
- [PRIMARY CTA: exact label, style]

SECTION 2 — [SECTION NAME] ([HOW IT REACTS, IF IT DOES])
- [LAYOUT: columns, grid, flow]
- [BLOCK 1 NAME — contents]
- [BLOCK 2 NAME — contents]
- [BLOCK 3 NAME — contents]
- [HOW THIS SECTION UPDATES WHEN SECTION 1 CHANGES]

PALETTE — match exactly:
- Background: [HEX]
- Panels: [HEX]
- Hairlines: [rgba LOW ALPHA]
- Text: [HEX PRIMARY], [HEX DIM]
- Accent (single, no others): [COLOR — OKLCH OR HEX]

TYPOGRAPHY:
- [FONT 1] for headlines and display
- [FONT 2] for data readouts, labels, and chrome

MOTION — animations everywhere, always:
- [WHAT ANIMATES AT REST — continuous, always-on motion]
- [WHAT ANIMATES ON INTERACTION — state changes]
- [WHAT ANIMATES ON SCROLL — reveal behavior]
- [MICRO-INTERACTIONS — hover, press, focus]
- [OVERALL MOTION FEEL — slow/expensive, quick/snappy, etc.]

[NEGATIVE CONSTRAINTS — what to explicitly avoid.
 e.g., "No neon, no purple, no gradients, no second accent color."]
[FINAL VIBE REFERENCE — "Think A meets B."]
```

---

## What goes in each slot

**`[MODE]`** — `dark-mode` / `light-mode` / `editorial` / `minimal`. Sets the tonal baseline.

**`[PAGE TYPE]`** — `landing page` / `dashboard` / `pitch deck` / `mobile onboarding` / `product page`. Claude Design behaves very differently depending on type, so be specific.

**`[PROJECT NAME]` + `[ONE-LINE DESCRIPTION]`** — Give it a name and a single sentence about what it _does_. Not what it _is_. "A booking platform for trips to the ISS, the Moon, and Mars" beats "a space travel site."

**`STRUCTURE`** — Tell it how many sections upfront. Two sections is usually the sweet spot for a clean demo. More than four and the output gets thin everywhere.

**`SECTION — [NAME]`** — Give each section a name (HERO SELECTOR, DETAILS, MANIFEST, etc.). Names become anchors for iteration — you can later say "redesign the MANIFEST section" and it knows what you mean.

**Bullet points inside a section** — One concrete direction per bullet. Bad: "make a nice hero." Good: "Left of center: Earth as a rotating sphere, continents visible, slowly spinning on its axis." Specificity is the entire game.

**`PALETTE`** — Use hex codes, not color names, whenever possible. If you have an existing codebase, literally copy the palette variables from your CSS. One accent max.

**`TYPOGRAPHY`** — Two fonts. One for display, one for data/mono. More than two and the result looks like a brochure.

**`MOTION`** — The most under-used section. Claude Design will stay static if you don't ask. Split it into: always-on, on-interaction, on-scroll, micro. Then end with a one-line feel directive.

**Negative constraints** — What NOT to include. "No neon, no purple, no gradients" does more work than any amount of positive direction. Use this to steer past Opus 4.7's defaults.

**Final vibe reference** — One "X meets Y" comparison. Cultural references work better than design jargon. "NASA flight control meets luxury travel booking" > "futuristic and premium."

---

## Quick checklist before you send the prompt

- [ ] Named the project
- [ ] One sentence on what it does
- [ ] Counted the sections and named each one
- [ ] Every bullet is concrete, not abstract
- [ ] Exact hex codes in palette
- [ ] Two fonts max, roles assigned
- [ ] Motion section has something for at-rest, interaction, and scroll
- [ ] At least two negative constraints

# Space Prompt

Build a dark-mode landing page for "Agentic Space Travels" — a
booking platform for trips to the ISS, the Moon, and Mars.

STRUCTURE: one page, two sections.

SECTION 1 — HERO SELECTOR

- Full-bleed, deep space background (#05070D)
- Thin scanline overlay. Subtle starfield. Mission-control chrome  
  strip across the top: "EST. 2026 · LAX · REY · TYO · ATHENA ·
  NAV COMPUTER ACTIVE" in small mono caps
- Headline, serif display: "Welcome to Agentic Space Travels."  
  Subhead in mono: "Pick where. We handle the rest."
- LEFT of center: Earth as a rotating sphere, continents visible,  
  slowly spinning on its axis. Always present.
- RIGHT of center: the currently-selected destination body,  
  ALSO rotating on its own axis:
  - ISS: a slowly tumbling station module
  - Moon: a rotating grey sphere with visible craters
  - Mars: a rotating rust-red sphere with polar caps
- Between them: a dotted trajectory arc that animates drawing  
  itself whenever the destination changes. Live data labels  
  along the arc: distance, Δv, coast phase, arrival time. The
  numbers tick subtly as if live-updating.
- Three destination cards beneath/right of the visualization:
  1. The ISS — LEO-ISS — 408 km — 6 hours — from $48,500
  2. The Moon — CIS-LUNAR — 384,400 km — 3 days — from $1.2M
  3. Mars — INTERPLANETARY — 225M km — 7 months — from $18.4M
- Selected card: dark panel, amber accent border, amber price.  
  Unselected: transparent, hairline border, dim text. Hover:  
  subtle lift + border glow
- Default selection: The Moon
- Primary CTA below cards: "Reserve my seat →" (amber, mono)

SECTION 2 — DETAILS (updates live when destination changes)

- Three columns, dense readout style, heavy grid lines
- Column 1 "CABIN" — three stacked tiers (Standard / Premium /  
  Founders) with price and short description
- Column 2 "TIMELINE" — horizontal strip: Launch → Transit →  
  Arrival → Stay → Return, with durations that re-calc per  
  destination
- Column 3 "MANIFEST" — cost breakdown (seat, insurance, prep,
  transit support) with running total in amber at the bottom
- When destination changes in the hero, this whole section
  crossfades and the numbers re-tick into place

PALETTE — match exactly:

- Background: #05070D / #080C16
- Panels: #0B1220
- Hairlines: rgba(120,150,200,0.14)
- Text: #E6ECF5 primary, #8A97AE dim
- Accent (single, no others): amber — oklch(0.80 0.14 75)

TYPOGRAPHY:

- Space Grotesk for headlines and display
- JetBrains Mono for all data readouts, labels, and chrome

MOTION — animations everywhere, always:

- Earth rotates continuously
- Selected destination body rotates continuously on its own axis
- Trajectory arc redraws (dotted line tracing outward) on every
  destination change
- Data numbers along the trajectory tick/increment subtly like a
  live feed
- On destination change: old body scales/fades out, new body
  scales/fades in, camera reframes to fit both
- Section 2 crossfades on destination change
- Scroll reveal on details: fade + slight upward drift
- Cards lift on hover. Buttons have a quick press state
- Everything slow and deliberate. Navigation computer energy,
  not consumer-app energy

No neon, no purple, no gradients, no second accent color.  
 Mission-control editorial. Think NASA flight control meets
luxury travel booking.
