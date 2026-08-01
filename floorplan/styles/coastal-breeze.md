# Coastal Breeze Style

**Style**: Sandy whitewash walls, seafoam/aqua room tints, driftwood-gray wall lines, dashed sandy-green outdoor zones
**Best for**: Beach houses, coastal cottages, holiday shacks, lakefront cabins

## Style Characteristics

| Property | Value |
|---|---|
| Exterior wall | 6px solid `#8a8377` (driftwood gray) on `#faf6ee` (whitewash) background |
| Interior wall | 2px solid `#c9c2b3` |
| Radius | 4px room corners |
| Bedroom fill | `#e4ecec` (seafoam mist), text `#3c5a5a` |
| Bath/laundry fill | `#dbeef2` (soft aqua), text `#2b6777` |
| Kitchen fill | `#f6e9d7` (sand), text `#8a5a2b` |
| Living/dining fill | `#fdf8ee` (warm white), text `#5c5344` |
| Hall/entry fill | `#f2efe7` (light neutral), text `#7a7364` |
| Closet/utility/garage fill | `#e8e6e0` (flat gray), text `#6b6858` |
| Deck/porch | dashed 2px `#93a68a`, fill `#eef2e6`, text `#4c5a44` |
| Window bar | `#7ec8d8` |
| Door swing | `#8a8377` thin arc, gap fill matches room |

## Template

<div class="fp-wrapper" style="width: 900px; box-sizing: border-box; font-family: sans-serif;">
  <style scoped>
    .fp-title { text-align: center; margin-bottom: 10px; }.fp-title h2 { margin: 0; font-size: 20px; color: #4c5a44; }.fp-title .fp-sub { font-size: 12px; color: #8a8377; margin-top: 2px; }
    .fp-plan { position: relative; display: grid; background: #faf6ee; border: 6px solid #8a8377; box-sizing: border-box; }
    .fp-room { position: relative; border: 2px solid #c9c2b3; border-radius: 4px; box-sizing: border-box; padding: 6px; display: flex; flex-direction: column; justify-content: flex-end; }
    .fp-room-label { font-size: 12px; font-weight: 700; }.fp-room-dim { font-size: 10px; opacity: 0.85; }.fp-room-area { font-size: 10px; opacity: 0.7; }
    .fp-room.bedroom { background: #e4ecec; color: #3c5a5a; }.fp-room.bath, .fp-room.laundry { background: #dbeef2; color: #2b6777; }.fp-room.kitchen { background: #f6e9d7; color: #8a5a2b; }.fp-room.living, .fp-room.dining { background: #fdf8ee; color: #5c5344; }.fp-room.hall, .fp-room.entry { background: #f2efe7; color: #7a7364; }.fp-room.closet, .fp-room.utility, .fp-room.garage { background: #e8e6e0; color: #6b6858; }
    .fp-room.deck { background: #eef2e6; color: #4c5a44; border: 2px dashed #93a68a; }
    .fp-window { position: absolute; background: #7ec8d8; border-radius: 2px; }
    .fp-door { position: absolute; background: inherit; z-index: 2; }.fp-door-swing { position: absolute; border: 1.5px solid #8a8377; border-radius: 0 100% 0 0; background: transparent; }
    .fp-compass { position: absolute; top: 8px; right: 8px; width: 34px; height: 34px; border-radius: 50%; border: 1.5px solid #8a8377; display: flex; align-items: center; justify-content: center; font-size: 11px; font-weight: 700; color: #4c5a44; background: rgba(255,255,255,0.85); }
    .fp-scale-bar { display: flex; align-items: center; gap: 6px; font-size: 10px; color: #6b6858; margin-top: 8px; }.fp-scale-bar .fp-scale-line { width: 80px; height: 4px; background: #8a8377; position: relative; }.fp-scale-bar .fp-scale-line::before, .fp-scale-bar .fp-scale-line::after { content: ""; position: absolute; top: -3px; width: 1.5px; height: 10px; background: #8a8377; }.fp-scale-bar .fp-scale-line::before { left: 0; }.fp-scale-bar .fp-scale-line::after { right: 0; }
    .fp-legend { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 10px; font-size: 10px; color: #6b6858; }.fp-legend-item { display: flex; align-items: center; gap: 4px; }.fp-legend-swatch { width: 10px; height: 10px; border-radius: 2px; display: inline-block; }
  </style>
  <div class="fp-title"><h2>Sample Cottage — Entry Wing</h2><div class="fp-sub">3 rooms shown · Scale: 1&#39; = 10px</div></div>
  <div class="fp-plan" style="grid-template-columns: 140px 180px; grid-template-rows: 120px 100px; width: 320px; height: 220px;">
    <div class="fp-room entry" style="grid-column: 1 / 2; grid-row: 1 / 3;"><div class="fp-room-label">Entry</div><div class="fp-room-dim">7&#39;-0" × 12&#39;-0"</div><div class="fp-room-area">84 sq ft</div><div class="fp-door" style="bottom: -2px; left: 40%; width: 24px; height: 6px;"></div><div class="fp-door-swing" style="bottom: 0; left: 40%; width: 24px; height: 24px;"></div></div>
    <div class="fp-room living" style="grid-column: 2 / 3; grid-row: 1 / 2;"><div class="fp-window" style="top: -3px; left: 20%; width: 40px; height: 6px;"></div><div class="fp-room-label">Living</div><div class="fp-room-dim">18&#39;-0" × 12&#39;-0"</div><div class="fp-room-area">216 sq ft</div></div>
    <div class="fp-room bath" style="grid-column: 2 / 3; grid-row: 2 / 3;"><div class="fp-room-label">Bath</div><div class="fp-room-dim">18&#39;-0" × 10&#39;-0"</div><div class="fp-room-area">180 sq ft</div></div>
    <div class="fp-compass">N&#8593;</div>
  </div>
  <div class="fp-scale-bar"><div class="fp-scale-line"></div><span>10 ft</span></div>
  <div class="fp-legend"><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#e4ecec;"></span>Bedroom</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#dbeef2;"></span>Bath/Laundry</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#f6e9d7;"></span>Kitchen</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#fdf8ee;"></span>Living/Dining</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#f2efe7;"></span>Hall/Entry</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#e8e6e0;"></span>Closet/Utility</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#eef2e6; border: 1px dashed #93a68a;"></span>Deck/Porch</div></div>
</div>
