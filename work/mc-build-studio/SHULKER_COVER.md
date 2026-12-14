# shulker_cover (2026-12-14, commit 8f3c8de)

Ask: brutalist cover (reference: concrete sculpture of stacked offset rectangular boxes) round the nether-portal part of schematics/Farms/End Monster/Shulker/shulker_farm_gap8.litematic, kept far enough out for shulker teleport range. Owner: "first only the rectangular-box concept; develop other ideas together".

Farm facts (farm schematic coords, 43x147x39): portal block x5-41 y0-78 z0-38; 64 portals (17x18, axis x) = 16 cells (2 x-columns x 2 z-halves x 4 levels). Machinery above y81-146 inside x0-42; redstone at x0-4.

Build: builds/shulker_cover/build.py, palette cover_concrete (light_gray_concrete + tones). Output schematics/Builds/shulker_cover/shulker_cover.litematic, 81x113x83, sub-regions course_1..4, bridges, legs.
- Core sheet 1 thick at clearance 9 (cover 10 from farm box; check_clearance raises if <= 8).
- 4 courses of 22, log-cabin corners (long faces alternate per course), 1-3 plates per face, depths 3/6/9, slots glazed in core plane.
- Bridges spiral N,E,S,W across joints; pinwheel legs to y=-20; crown plates +0/4/8.
- Hollow plates ribbed every 3rd layer; outdoor tops = bottom slabs (enderman spawn-proof). ShadeRules.indoor=True so ribs stay plain.
- Placement: schematic origin = farm origin + (-18, -20, -21).
- Materials: light_gray_concrete 78.5k, slab 5.2k, tuff 8.2k, stone 1.4k, glass_pane 588.

Open ideas to discuss with owner: entrance/access path, top treatment round the machinery, lighting, tie holes, ground/base (End void?), fewer blocks (thinner plates).
