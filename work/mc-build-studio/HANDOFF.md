# mc-build-studio handoff — 2026-12-07

State: two active builds in ~/dev/mc-build-studio.
- Last commit: 68eb0d5.
- 123 pytest tests pass.

Owner standing preferences (said "from now on" / decided):
- One main .litematic per build, with the modules as sub-regions. No separate module files.
- Brutalism = one base block; the other blocks only shade it.
- No green, wool, concrete powder or moss on buildings. Greenery goes only in overlays.
- cliff_house uses the tuff family (cliff_tuff).
- Every balcony and roof projection must match (cliff_house).
- Floor names (cliff_house): 2층 = the floor below the platform, 3층 = deck C level.

## monolith (new, 2026-12-07)

Owner ask:
- A huge exposed-concrete cube, hollow and open along x.
- Thin walls.
- Going right (east), the parts protrude forward (south), slightly staggered.
- Much bigger and more majestic than the cliff house.
- Inside dark: only the floor dressed with a water channel and a few lights, and lights only in the floor.

Build: builds/monolith/build.py.
- size 160, thickness 5, 5 slices of 32. Slice i is shifted +z by i*step (step 4).
- Shading is scaled up: ShadeRules(streak_min=6, streak_max=36, patch_size=16).
- Tie holes:
  - polished_blackstone_button on the outer front and back faces, grid 4 x 3.
  - Added as overlays named after the slices, so they skip the shading pass but stay in each slice's sub-region.
- Floor:
  - A 5-wide flush water channel down each slice's centre, 12 from the open ends.
  - It is joined across the steps, with 8 underwater lights (every 16) and a pair of floor lights at each of the 4 steps. 16 lights in total.
- Palettes:
  - monolith_concrete (light_gray_concrete; tones tuff/stone) is the default, chosen for "완전히 노출 콘크리트".
  - The variant `--variant tuff` uses monolith_tuff.
- File: Builds/monolith/monolith.litematic.
  - 160x160x178, 499640 blocks.
  - Sub-regions slice_1..slice_5, so the owner can move slices to tune the stagger.
- Build takes ~22 s and peaks at 1.3 GB RSS.

Render change: mcb/render.py `Voxels` picks the resolution automatically (4, then 2, then 1 sub-voxels per block), keeping the grid under `BUDGET` = 40M cells. monolith renders at 2.

To ask/confirm with the owner:
- Is concrete OK as the default, or should tuff be the default as for the cliff house?
- Size, slice count, step and tie holes are all params.

## cliff_house (round 6, commit 065f636)

See git log and README. Main state:
- Free-standing glazed tower base on 2층, linked to the passage shaft.
- The fold is kept only at its front corner.
- 2층 west balcony pulled back 4; 3층 west balcony carries the water channel from the mountain.
- Pavilion is x 20..41 with a wedge room; spruces sit on the open roof.

Not verified: in-game loading of either file.

How to work:
- `cd ~/dev/mc-build-studio && .venv/bin/mcb build <name> [--set k=v] [--variant name] [--no-write]`
- Previews: builds/<name>/out/NNN.png and NNN+planting.png (the iso of the whole, overlays included).
- Rotated or cropped views: use a scratch script with `Canvas().paste(res.full, turns=t)` + `iso_image`.

Gotchas:
- Stairs `shape` clashes with `Palette.block(shape=)`.
- Tone blocks resolve to primary in `role_of`.
- Leaves need persistent=true.
- A paste never carves.
- Overlays are pasted with their names as tags: give an overlay a module's name to merge it into that sub-region.
- The owner interrupts on silence: post short progress lines.
