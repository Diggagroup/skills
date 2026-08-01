# Blueprint Classic Style

**Style**: Traditional architect's blueprint — navy background, white/cyan line work, monospace labels
**Best for**: Permit-set style presentations, technical/engineering audiences, classic architectural drafting look

## Style Characteristics

| Property | Value |
|---|---|
| Background | `#0b3d63` (blueprint navy) |
| Exterior wall | 6px solid `#eaf4fb` |
| Interior wall | 1.5px solid `#5b8fae` |
| Radius | 0px — sharp drafted corners |
| Room fill | transparent, all rooms share navy background with white text |
| Room accent (function tag) | 2px left border in function color: bedroom `#9ad0e8`, bath `#7fd4c0`, kitchen `#e8c97f`, living/dining `#eaf4fb`, hall/entry `#5b8fae`, closet/utility/garage `#4a6f85`, deck (dashed) `#cfe8b0` |
| Text | `#eaf4fb` headings, `#a9c8de` dimension/area text, font-family monospace |
| Window bar | `#e8c97f` |
| Door swing | `#eaf4fb` thin arc |

## Template

<div class="fp-wrapper" style="width: 900px; box-sizing: border-box; font-family: 'Courier New', monospace; background: #0b3d63; padding: 16px; border-radius: 4px;">
  <style scoped>
    .fp-title { text-align: center; margin-bottom: 10px; }.fp-title h2 { margin: 0; font-size: 20px; color: #eaf4fb; letter-spacing: 0.5px; }.fp-title .fp-sub { font-size: 11px; color: #a9c8de; margin-top: 2px; }
    .fp-plan { position: relative; display: grid; background: #0b3d63; border: 6px solid #eaf4fb; box-sizing: border-box; }
    .fp-room { position: relative; border: 1.5px solid #5b8fae; box-sizing: border-box; padding: 6px; display: flex; flex-direction: column; justify-content: flex-end; background: #0b3d63; }
    .fp-room-label { font-size: 12px; font-weight: 700; color: #eaf4fb; }.fp-room-dim { font-size: 10px; color: #a9c8de; }.fp-room-area { font-size: 10px; color: #7ea6c2; }
    .fp-room.bedroom { border-left: 3px solid #9ad0e8; }.fp-room.bath, .fp-room.laundry { border-left: 3px solid #7fd4c0; }.fp-room.kitchen { border-left: 3px solid #e8c97f; }.fp-room.living, .fp-room.dining { border-left: 3px solid #eaf4fb; }.fp-room.hall, .fp-room.entry { border-left: 3px solid #5b8fae; }.fp-room.closet, .fp-room.utility, .fp-room.garage { border-left: 3px solid #4a6f85; }
    .fp-room.deck { border: 1.5px dashed #cfe8b0; }
    .fp-window { position: absolute; background: #e8c97f; border-radius: 1px; }
    .fp-door { position: absolute; background: #0b3d63; z-index: 2; }.fp-door-swing { position: absolute; border: 1.5px solid #eaf4fb; border-radius: 0 100% 0 0; background: transparent; }
    .fp-compass { position: absolute; top: 8px; right: 8px; width: 34px; height: 34px; border-radius: 50%; border: 1.5px solid #eaf4fb; display: flex; align-items: center; justify-content: center; font-size: 11px; font-weight: 700; color: #eaf4fb; background: rgba(11,61,99,0.85); }
    .fp-scale-bar { display: flex; align-items: center; gap: 6px; font-size: 10px; color: #a9c8de; margin-top: 8px; }.fp-scale-bar .fp-scale-line { width: 80px; height: 4px; background: #eaf4fb; position: relative; }.fp-scale-bar .fp-scale-line::before, .fp-scale-bar .fp-scale-line::after { content: ""; position: absolute; top: -3px; width: 1.5px; height: 10px; background: #eaf4fb; }.fp-scale-bar .fp-scale-line::before { left: 0; }.fp-scale-bar .fp-scale-line::after { right: 0; }
    .fp-legend { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 10px; font-size: 10px; color: #a9c8de; }.fp-legend-item { display: flex; align-items: center; gap: 4px; }.fp-legend-swatch { width: 10px; height: 10px; border-radius: 1px; display: inline-block; }
  </style>
  <div class="fp-title"><h2>SAMPLE COTTAGE — ENTRY WING</h2><div class="fp-sub">3 ROOMS SHOWN · SCALE: 1&#39;-0" = 10PX</div></div>
  <div class="fp-plan" style="grid-template-columns: 140px 180px; grid-template-rows: 120px 100px; width: 320px; height: 220px;">
    <div class="fp-room entry" style="grid-column: 1 / 2; grid-row: 1 / 3;"><div class="fp-room-label">ENTRY</div><div class="fp-room-dim">7&#39;-0" × 12&#39;-0"</div><div class="fp-room-area">84 SF</div><div class="fp-door" style="bottom: -2px; left: 40%; width: 24px; height: 6px;"></div><div class="fp-door-swing" style="bottom: 0; left: 40%; width: 24px; height: 24px;"></div></div>
    <div class="fp-room living" style="grid-column: 2 / 3; grid-row: 1 / 2;"><div class="fp-window" style="top: -3px; left: 20%; width: 40px; height: 6px;"></div><div class="fp-room-label">LIVING</div><div class="fp-room-dim">18&#39;-0" × 12&#39;-0"</div><div class="fp-room-area">216 SF</div></div>
    <div class="fp-room bath" style="grid-column: 2 / 3; grid-row: 2 / 3;"><div class="fp-room-label">BATH</div><div class="fp-room-dim">18&#39;-0" × 10&#39;-0"</div><div class="fp-room-area">180 SF</div></div>
    <div class="fp-compass">N&#8593;</div>
  </div>
  <div class="fp-scale-bar"><div class="fp-scale-line"></div><span>10 FT</span></div>
  <div class="fp-legend"><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#9ad0e8;"></span>BEDROOM</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#7fd4c0;"></span>BATH/LAUNDRY</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#e8c97f;"></span>KITCHEN</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#eaf4fb;"></span>LIVING/DINING</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#5b8fae;"></span>HALL/ENTRY</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#4a6f85;"></span>CLOSET/UTILITY</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#0b3d63; border: 1px dashed #cfe8b0;"></span>DECK/PORCH</div></div>
</div>
