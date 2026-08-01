# Single-Story 4-Bedroom Plan

**Plan**: Single-loaded corridor, open living/kitchen/dining facing a covered deck
**Best for**: Beach shacks, holiday houses, single-level family homes
**Shown in**: [Coastal Breeze](../styles/coastal-breeze.md) style — swap the `<style scoped>` block for any other floorplan style to restyle without touching the layout

## Brief

- 4 bedrooms (1 primary w/ ensuite + walk-in access, 3 secondary), 2 bathrooms
- Open-plan living / kitchen / dining across the ocean-facing (north) side, opening onto a full-width covered deck via two sliding doors
- Single central hall serving all four bedrooms and the main bath (single-loaded corridor)
- Laundry at one end of the hall, entry/mudroom with front door at the other
- Scale: 1' = 8px · ~1,920 sq ft conditioned + 480 sq ft covered deck

## Template

<div class="fp-wrapper" style="width: 640px; box-sizing: border-box; font-family: sans-serif;">
  <style scoped>
    .fp-title { text-align: center; margin-bottom: 10px; }.fp-title h2 { margin: 0; font-size: 20px; color: #4c5a44; }.fp-title .fp-sub { font-size: 12px; color: #8a8377; margin-top: 2px; }
    .fp-plan { position: relative; display: flex; flex-direction: column; background: #faf6ee; border: 6px solid #8a8377; box-sizing: border-box; width: 480px; height: 320px; }
    .fp-row { display: flex; width: 100%; box-sizing: border-box; }
    .fp-room { position: relative; border: 2px solid #c9c2b3; border-radius: 4px; box-sizing: border-box; padding: 5px 6px; display: flex; flex-direction: column; justify-content: flex-end; overflow: hidden; }
    .fp-room-label { font-size: 12px; font-weight: 700; line-height: 1.2; }.fp-room-dim { font-size: 9px; opacity: 0.85; }.fp-room-area { font-size: 9px; opacity: 0.7; }
    .fp-room.bedroom { background: #e4ecec; color: #3c5a5a; }.fp-room.bath, .fp-room.laundry { background: #dbeef2; color: #2b6777; }.fp-room.kitchen { background: #f6e9d7; color: #8a5a2b; }.fp-room.living, .fp-room.dining { background: #fdf8ee; color: #5c5344; }.fp-room.hall, .fp-room.entry { background: #f2efe7; color: #7a7364; }.fp-room.closet, .fp-room.utility, .fp-room.garage { background: #e8e6e0; color: #6b6858; }
    .fp-room.deck { background: #eef2e6; color: #4c5a44; border: 2px dashed #93a68a; align-items: center; }
    .fp-window { position: absolute; background: #7ec8d8; border-radius: 2px; z-index: 3; }
    .fp-door { position: absolute; background: #faf6ee; z-index: 2; }.fp-door-swing { position: absolute; border: 1.5px solid #8a8377; border-radius: 0 100% 0 0; background: transparent; z-index: 2; }
    .fp-slider { position: absolute; background: #9fd6e6; border: 1px solid #5b9fb0; z-index: 3; border-radius: 2px; }
    .fp-compass { position: absolute; top: 8px; right: 8px; width: 34px; height: 34px; border-radius: 50%; border: 1.5px solid #8a8377; display: flex; align-items: center; justify-content: center; font-size: 11px; font-weight: 700; color: #4c5a44; background: rgba(255,255,255,0.85); z-index: 4; }
    .fp-scale-bar { display: flex; align-items: center; gap: 6px; font-size: 10px; color: #6b6858; margin-top: 10px; }.fp-scale-bar .fp-scale-line { width: 80px; height: 4px; background: #8a8377; position: relative; }.fp-scale-bar .fp-scale-line::before, .fp-scale-bar .fp-scale-line::after { content: ""; position: absolute; top: -3px; width: 1.5px; height: 10px; background: #8a8377; }.fp-scale-bar .fp-scale-line::before { left: 0; }.fp-scale-bar .fp-scale-line::after { right: 0; }
    .fp-legend { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 10px; font-size: 10px; color: #6b6858; }.fp-legend-item { display: flex; align-items: center; gap: 4px; }.fp-legend-swatch { width: 10px; height: 10px; border-radius: 2px; display: inline-block; }
  </style>
  <div class="fp-title"><h2>The Dune Shack</h2><div class="fp-sub">4 Bed · 2 Bath · 1,920 sq ft + 480 sq ft deck · Scale: 1&#39; = 8px</div></div>
  <div class="fp-plan">
    <div class="fp-row" style="height: 64px;"><div class="fp-room deck" style="width: 480px;"><div class="fp-room-label">Covered Deck — Ocean View</div><div class="fp-room-dim">60&#39;-0" × 8&#39;-0"</div><div class="fp-room-area">480 sq ft</div></div></div>
    <div class="fp-row" style="height: 120px;">
      <div class="fp-room living" style="width: 208px;"><div class="fp-slider" style="top: -3px; left: 40px; width: 120px; height: 6px;"></div><div class="fp-window" style="left: -3px; top: 40px; width: 6px; height: 40px;"></div><div class="fp-room-label">Living</div><div class="fp-room-dim">26&#39;-0" × 15&#39;-0"</div><div class="fp-room-area">390 sq ft</div></div>
      <div class="fp-room kitchen" style="width: 144px;"><div class="fp-window" style="top: -3px; left: 62px; width: 40px; height: 6px;"></div><div class="fp-room-label">Kitchen</div><div class="fp-room-dim">18&#39;-0" × 15&#39;-0"</div><div class="fp-room-area">270 sq ft</div></div>
      <div class="fp-room dining" style="width: 128px;"><div class="fp-slider" style="top: -3px; left: 28px; width: 80px; height: 6px;"></div><div class="fp-window" style="left: 125px; top: 26px; width: 6px; height: 40px;"></div><div class="fp-room-label">Dining</div><div class="fp-room-dim">16&#39;-0" × 15&#39;-0"</div><div class="fp-room-area">240 sq ft</div></div>
    </div>
    <div class="fp-row" style="height: 32px;">
      <div class="fp-room laundry" style="width: 80px;"><div class="fp-window" style="left: -3px; top: 10px; width: 6px; height: 18px;"></div><div class="fp-room-label" style="font-size: 10px;">Laundry</div></div>
      <div class="fp-room hall" style="width: 340px; align-items: center;"><div class="fp-room-label" style="font-size: 10px;">Hall</div></div>
      <div class="fp-room entry" style="width: 60px;"><div class="fp-door" style="right: -2px; top: 8px; width: 6px; height: 26px;"></div><div class="fp-door-swing" style="right: 0; top: 8px; width: 26px; height: 26px; border-radius: 100% 0 0 0;"></div><div class="fp-room-label" style="font-size: 10px;">Entry</div></div>
    </div>
    <div class="fp-row" style="height: 104px;">
      <div class="fp-room bedroom" style="width: 104px;"><div class="fp-door" style="top: -2px; left: 84px; width: 24px; height: 6px;"></div><div class="fp-door-swing" style="top: 0; left: 84px; width: 24px; height: 24px;"></div><div class="fp-door" style="right: -2px; top: 34px; width: 6px; height: 28px;"></div><div class="fp-door-swing" style="right: 0; top: 34px; width: 28px; height: 28px; border-radius: 0 0 100% 0;"></div><div class="fp-window" style="left: -3px; top: 30px; width: 6px; height: 40px;"></div><div class="fp-window" style="left: 22px; bottom: -3px; width: 50px; height: 6px;"></div><div class="fp-room-label">Primary Bedroom</div><div class="fp-room-dim">13&#39;-0" × 13&#39;-0"</div><div class="fp-room-area">169 sq ft</div></div>
      <div class="fp-room bath" style="width: 48px;"><div class="fp-room-label" style="font-size: 10px;">Ensuite</div><div class="fp-room-area">78 sq ft</div></div>
      <div class="fp-room bedroom" style="width: 88px;"><div class="fp-door" style="top: -2px; left: 30px; width: 28px; height: 6px;"></div><div class="fp-door-swing" style="top: 0; left: 30px; width: 28px; height: 28px;"></div><div class="fp-window" style="left: 24px; bottom: -3px; width: 40px; height: 6px;"></div><div class="fp-room-label">Bedroom 2</div><div class="fp-room-dim">11&#39;-0" × 13&#39;-0"</div><div class="fp-room-area">143 sq ft</div></div>
      <div class="fp-room bath" style="width: 64px;"><div class="fp-door" style="top: -2px; left: 18px; width: 28px; height: 6px;"></div><div class="fp-door-swing" style="top: 0; left: 18px; width: 28px; height: 28px;"></div><div class="fp-window" style="left: 20px; bottom: -3px; width: 24px; height: 6px;"></div><div class="fp-room-label" style="font-size: 10px;">Bath</div><div class="fp-room-area">104 sq ft</div></div>
      <div class="fp-room bedroom" style="width: 88px;"><div class="fp-door" style="top: -2px; left: 30px; width: 28px; height: 6px;"></div><div class="fp-door-swing" style="top: 0; left: 30px; width: 28px; height: 28px;"></div><div class="fp-window" style="left: 24px; bottom: -3px; width: 40px; height: 6px;"></div><div class="fp-room-label">Bedroom 3</div><div class="fp-room-dim">11&#39;-0" × 13&#39;-0"</div><div class="fp-room-area">143 sq ft</div></div>
      <div class="fp-room bedroom" style="width: 88px;"><div class="fp-door" style="top: -2px; left: 4px; width: 24px; height: 6px;"></div><div class="fp-door-swing" style="top: 0; left: 4px; width: 24px; height: 24px;"></div><div class="fp-window" style="left: 18px; bottom: -3px; width: 40px; height: 6px;"></div><div class="fp-window" style="right: -3px; top: 34px; width: 6px; height: 40px;"></div><div class="fp-room-label">Bedroom 4</div><div class="fp-room-dim">11&#39;-0" × 13&#39;-0"</div><div class="fp-room-area">143 sq ft</div></div>
    </div>
    <div class="fp-compass">N&#8593;</div>
  </div>
  <div class="fp-scale-bar"><div class="fp-scale-line"></div><span>10 ft</span></div>
  <div class="fp-legend"><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#e4ecec;"></span>Bedroom</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#dbeef2;"></span>Bath/Laundry</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#f6e9d7;"></span>Kitchen</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#fdf8ee;"></span>Living/Dining</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#f2efe7;"></span>Hall/Entry</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#eef2e6; border: 1px dashed #93a68a;"></span>Deck</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#7ec8d8;"></span>Window</div><div class="fp-legend-item"><span class="fp-legend-swatch" style="background:#9fd6e6;"></span>Sliding Door</div></div>
</div>

## Notes

- Every band's room widths sum to the full 60ft (480px) footprint width, so the plan stacks cleanly with no gaps or overhang.
- The Hall spans from the Living/Dining band down to every room in the Bedroom band except the Ensuite, which is accessed only through the Primary Bedroom (a vertical door on their shared wall) — a realistic single-loaded corridor with one en-suite exception.
- Swap the `.fp-plan`/`.fp-room` color rules for the [Blueprint Classic](../styles/blueprint-classic.md) palette to restyle this exact same layout for a more technical/drafting look.
