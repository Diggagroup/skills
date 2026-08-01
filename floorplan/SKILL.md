---
name: floorplan
description: Create schematic 2D architectural floor plan diagrams using HTML/CSS grid layouts with color-coded rooms, walls, doors, windows, dimensions, and compass/scale marks. Best for house plans, apartment layouts, cabin/shack designs, and single-building floor layouts.
metadata:
  author: Floorplan Diagram Generator is powered by Markdown Viewer — the best multi-platform Markdown extension (Chrome/Edge/Firefox/VS Code) with diagrams, formulas, and one-click Word export. Learn more at https://docu.md
---

# Floorplan Diagram Generator

**Quick Start:** Gather the brief (room count, square footage, style/mood, site orientation) → choose a scale (px-per-foot) → lay out rooms on a CSS grid sized to that scale → color-code rooms by function → add doors, windows, dimensions, compass rose, and scale bar.

These are **schematic** floor plans for communicating a layout idea (room adjacency, rough sizing, flow) — not CAD-accurate architectural drawings. Optimize for clarity and proportion, not millimeter precision.

## Critical Rules

### Rule 1: Direct HTML Embedding
**IMPORTANT**: Write floor plans as direct HTML in Markdown. **NEVER** use code blocks (` ```html `). The HTML should be embedded directly in the document without any fencing.

### Rule 2: No Empty Lines in HTML Structure
**CRITICAL**: Do NOT add any empty lines within the HTML floor plan structure. Keep the entire HTML block continuous to prevent parsing errors.

### Rule 3: Incremental Creation Approach
**RECOMMENDED**: Build floor plans in stages:
1. **First**: Decide the scale (px per foot) and total footprint (`grid-template-columns`/`grid-template-rows` in px), then draw the exterior wall wrapper
2. **Second**: Place empty room cells on the grid with correct spans (adjacency and proportions before content)
3. **Third**: Add room labels, dimension strings, and square footage
4. **Fourth**: Add doors, windows, compass rose, scale bar, and title block

### Rule 4: Grid Scale System
Every plan is laid out where **1 pixel-track = 1 foot** at a fixed pixel scale:
- Small home (≤ 1,200 sq ft) → 10–12px per foot
- Medium home (1,200–2,500 sq ft) → 7–9px per foot
- Large home (2,500+ sq ft) → 5–6px per foot

Declare the scale once in the title block (e.g. `Scale: 1' = 8px`) and derive every measurement from real feet × that scale. Round to whole feet; do not mix scales within one plan. Two implementations both work — pick whichever fits the layout:
- **CSS Grid** (`display: grid` with `grid-template-columns`/`grid-template-rows` in px, rooms placed via `grid-column`/`grid-row` spans) — best for simple rectangular layouts with a uniform row/column structure.
- **Stacked flex rows** (`.fp-plan` as a `flex-direction: column` container of `.fp-row` bands, each `.fp-row` a horizontal flex container of `.fp-room` cells with explicit px widths) — best when band depths vary (e.g. a shallow hall band between a tall living band and a tall bedroom band). Every `.fp-row`'s room widths must sum to the same total (the footprint width), so bands stack without gaps or overhang.

### Rule 5: Room Color Semantics
Color-code rooms by function so the plan reads at a glance. Exact hues vary by style (see style examples), but the semantic mapping stays consistent:
- **Sleeping** (`.bedroom`) — muted cool tone (lavender/sage/slate)
- **Wet rooms** (`.bath`, `.laundry`) — blue/aqua tone
- **Social/living** (`.living`, `.dining`, `.family`) — warm neutral, largest rooms
- **Kitchen** (`.kitchen`) — warm accent, adjacent to dining
- **Circulation** (`.hall`, `.entry`, `.stair`) — light neutral, no fill emphasis
- **Storage/utility** (`.closet`, `.garage`, `.utility`) — flat gray
- **Outdoor/semi-outdoor** (`.deck`, `.porch`, `.patio`) — dashed border, sandy/green tint, distinguishes covered exterior space from enclosed rooms

### Rule 6: Door & Window Conventions
- **Doors**: a `.fp-door` element breaks the wall line (background matches the floor, not the wall) and includes a quarter-circle `.fp-door-swing` arc (a small `div` with `border-radius` on one corner, transparent fill, thin arc border) showing the swing direction into the room.
- **Sliding/glass doors**: use `.fp-slider` (a wider filled bar, no swing arc) for slider/French doors between living spaces and a deck/patio — sliders don't swing.
- **Windows**: a `.fp-window` bar sits **on the exterior wall only** — a short thick light-blue segment positioned absolutely on the outer edge of an exterior-facing room.
- Never place a window on an interior wall; never place a door swinging through another room's furniture zone (swing into the larger of the two adjoining rooms, or into circulation space).

### Rule 7: Labeling Every Room
Each `.fp-room` must contain:
1. `.fp-room-label` — room name (e.g. "Bedroom 2")
2. `.fp-room-dim` — dimension string in feet/inches (e.g. `11'-0" × 10'-6"`)
3. `.fp-room-area` — square footage (e.g. `115 sq ft`)

### Rule 8: Orientation & Reference Marks
Every plan includes, outside the main grid:
- `.fp-compass` — small N-arrow badge indicating which edge faces north
- `.fp-scale-bar` — a labeled bar showing a real-world reference length (e.g. `10 ft`) at the plan's scale
- `.fp-title` block — plan name, total conditioned area, bed/bath count, and the stated scale

## Style Examples

| # | Style | File | Suitable For |
|---|---|---|---|
| 1 | **Coastal Breeze** | [styles/coastal-breeze.md](styles/coastal-breeze.md) | Beach houses, coastal cottages, holiday shacks, lakefront cabins |
| 2 | **Blueprint Classic** | [styles/blueprint-classic.md](styles/blueprint-classic.md) | Traditional architect's blueprint look, permit-set style presentations, technical/engineering audiences |

## Example Plans

| # | Plan | File | Notes |
|---|---|---|---|
| 1 | **Single-Story 4-Bedroom** | [examples/single-story-4bed.md](examples/single-story-4bed.md) | Compact single-level layout: 4 bedrooms, 2 baths, open living/dining/kitchen, covered deck |

## Styling Reference

### Common Classes (shared across all styles)
- `.fp-wrapper` — outer container (title block + plan + legend + scale/compass)
- `.fp-title` — plan title, subtitle (bed/bath/sqft summary), scale note
- `.fp-plan` — the grid/flex container representing the building footprint; exterior wall is this element's border
- `.fp-row` — one horizontal band within `.fp-plan` (flex-row implementation only)
- `.fp-room` — one room's cell; add a function class (`.bedroom`, `.bath`, `.kitchen`, `.living`, `.dining`, `.hall`, `.closet`, `.laundry`, `.garage`, `.deck`, `.entry`, `.utility`)
- `.fp-room-label`, `.fp-room-dim`, `.fp-room-area` — text rows inside a room cell
- `.fp-door`, `.fp-door-swing` — door opening + swing arc
- `.fp-slider` — sliding/glass door bar (no swing arc)
- `.fp-window` — exterior window bar
- `.fp-compass` — orientation badge
- `.fp-scale-bar` — scale reference control
- `.fp-legend`, `.fp-legend-item`, `.fp-legend-swatch` — color-key mapping room types to fills

## Best Practices

1. **Direct embedding only** — Always embed HTML directly in Markdown, never use ` ```html ` code blocks
2. **No empty lines in structure** — Keep the entire HTML block continuous
3. **One scale, stated once** — Pick px-per-foot before laying out grid tracks, and never change it mid-plan
4. **Proportions before polish** — Get room adjacency and relative size right before adding labels/dims/doors
5. **Every exterior room gets at least one window** — Interior baths/closets/halls may go without
6. **Keep circulation visible** — Halls and entries should be distinct cells, not implied gaps
7. **State the total** — Always show total conditioned sq ft and bed/bath count in the title block
8. **Don't overcrowd small rooms** — If a cell is too small for all three label rows, drop area first, then dimensions, keeping the room name
