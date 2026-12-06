# mc-build-studio handoff — 2026-12-07

State: two active builds in ~/dev/mc-build-studio.
- Last commit: 5215daf.
- 123 pytest tests pass.

Owner standing preferences (said "from now on" / decided):
- One main .litematic per build, with the modules as sub-regions. No separate module files.
- Brutalism = one base block; the other blocks only shade it.
- No green, wool, concrete powder or moss on buildings. Greenery goes only in overlays.
- cliff_house uses the tuff family (cliff_tuff).
- Every balcony and roof projection must match (cliff_house).
- Floor names (cliff_house): 2층 = the floor below the platform, 3층 = deck C level.

## monolith (2026-12-07, round 2)

Owner asks:
- Round 1:
  - A huge exposed-concrete cube, hollow and open along x, with thin walls.
  - Going right (east), the parts protrude forward (south), slightly staggered.
  - Much bigger and more majestic than the cliff house.
  - Inside dark: only the floor dressed with a water channel and a few lights, and lights only in the floor.
- Round 2:
  - Narrower and smaller steps, so the stagger is smoother.
  - Height and open-axis length reduced somewhat.
  - The side-to-side spacing (depth) a little wider.

Build: builds/monolith/build.py.
- Dimensions: length 136 (x), height 136, depth 168 (z), thickness 5.
- 17 slices of 8. Slice i is shifted +z by i*step (step 1), so the total lean is 16 (the same as round 1's 5 x 4).
- Shading is scaled up: ShadeRules(streak_min=6, streak_max=36, patch_size=16).
- Tie holes:
  - polished_blackstone_button on the outer front and back faces.
  - Grid: every 4 along x (global, x % 4 == 2), every 3 in y.
  - Added as overlays named after the slices: they skip shading but stay in each slice's sub-region.
- Floor:
  - A 5-wide flush water channel, 12 from the open ends, following the slices.
  - 6 underwater lights (every 16), plus a pair of floor lights at every 4th step (steps 2, 6, 10, 14). 14 lights in total.
- Palettes:
  - monolith_concrete (light_gray_concrete; tones tuff/stone) is the default.
  - `--variant tuff` uses monolith_tuff.
- File: Builds/monolith/monolith.litematic.
  - 136x136x186, 402744 blocks.
  - 17 sub-regions, slice_1..slice_17.
- Build takes ~12 s and peaks at 1.0 GB RSS.

Render: mcb/render.py `Voxels` picks the resolution automatically (4, then 2, then 1 sub-voxels per block), keeping the grid under `BUDGET` = 40M cells.

Open with the owner: concrete or tuff as the default.

## cliff_house (round 6, commit 065f636)

- Free-standing glazed tower base on 2층, linked to the passage shaft.
- The fold is kept only at its front corner.
- 2층 west balcony pulled back 4; 3층 west balcony carries the water channel from the mountain.
- Pavilion is x 20..41 with a wedge room; spruces sit on the open roof.

Not verified: in-game loading of either file.

How to work:
- `cd ~/dev/mc-build-studio && .venv/bin/mcb build <name> [--set k=v] [--variant name] [--no-write]`
- Previews: builds/<name>/out/NNN.png and NNN+planting.png (the iso of the whole).
- Rotated or cropped views: use a scratch script with `Canvas().paste(res.full, turns=t)` + `iso_image`.

Gotchas:
- Stairs `shape` clashes with `Palette.block(shape=)`.
- Tone blocks resolve to primary in `role_of`.
- Leaves need persistent=true.
- A paste never carves.
- Overlays are pasted with their names as tags: give an overlay a module's name to merge it into that sub-region.
- The owner interrupts on silence: post short progress lines.
