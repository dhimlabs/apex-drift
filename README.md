# APEX DRIFT — Late-Brake Overcharge Kart Racer · 12 Circuits · 16 Racers · 72 Named Corners

![APEX DRIFT Cover](./cover.png)

## Make.fun Submission Outline (Ready for Review)

**Title:**
`APEX DRIFT — Late-Brake Overcharge Kart Racer · 12 Circuits · 16 Racers · 72 Named Corners`

**One-Line Pitch:**
Brake late into 72 named corners to charge a 3-tier Late-Brake Overcharge meter, then release inside the glowing Apex Zone to unleash an explosive Apex Snap Boost against 15 live AI racers across 12 circuits.

**Core Unique Mechanic — Late-Brake Overcharge:**
- **Late-Brake Entry Bonus:** Initiating a drift at high speed entering a corner charges the 3-tier Overcharge bar faster (**Tier 1 Amber Spark → Tier 2 Cyan Surge → Tier 3 Violet Overcharge**).
- **Apex Snap Boost:** Releasing drift inside the glowing inner **Apex Zone** triggers a high-speed Snap Boost (+22% / +34% / +48%) that stacks with on-track **Boost Pads** and **Slipstream** drafting.
- **Risk vs. Reward:** Braking too early sacrifices pace; sliding off the asphalt onto grass/gravel shatters unspent Overcharge and drops speed.

**Content & Features (100% Playable in Build):**
- **12 Distinct Circuits across 4 Visual Themes:**
  - **Coastal (3):** `01. Riviera Grand Loop`, `02. Coral S-Curves`, `03. Lighthouse Hairpin`
  - **Neon Docks (3):** `04. Harbor Grid`, `05. Cyber Pier`, `06. Container Chicane`
  - **Alpine Switchback (3):** `07. Glacier Pass`, `08. Edelweiss Loops`, `09. Summit Hairpins`
  - **Desert Canyon (3):** `10. Red Rock Mesa`, `11. Sunburst Bowl`, `12. Mirage Sweep`
- **72 Unique Named Corners** (6 per circuit) with live corner callouts, directional badges, roadside corner boards, and glowing Apex Zones.
- **16 Racers Live Grid** (1 player + 15 named AI racers with unique liveries, slipstreaming, and live standings) + **Time Attack** mode.
- **Full Arcade HUD & Race Loop:** Circuit selector with SVG track silhouettes & theme filters → 3-2-1-GO countdown → live standings, lap counter (`1/3`), speedometer, 3-tier Overcharge gauge, real-time 2D minimap with all 16 dots, pause menu, and full 16-racer final results screen.
- **Zero External Assets:** Single self-contained `index.html` using Canvas 2D pseudo-3D rendering and synthesized Web Audio SFX — loads instantly offline or online with zero broken external dependencies.
- **Desktop & Mobile Ready:** Keyboard (`WASD` / `Arrow Keys` + `SPACE`/`SHIFT` Drift/Brake, `P`/`Esc` Pause, `R` Restart) and responsive multi-touch controls (`◀`, `▶`, `DRIFT / LATE BRAKE`, `AUTO-GAS` toggle).

## Files
- `index.html` — Complete standalone HTML5 game (zero external assets).
- `cover.png` — 1280×720 cover screenshot captured directly from live gameplay on Circuit 01 (`Riviera Grand Loop`).
