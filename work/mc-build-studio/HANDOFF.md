# mc-build-studio handoff — 2026-12-07

State: two active builds in ~/dev/mc-build-studio. Last commit d6ccd09; 124 pytest tests green.

Owner standing preferences (said "from now on" / decided):
- One main .litematic per build, with modules as sub-regions. No separate module files.
- Brutalism = one base block; the other blocks only shade it.
- No green, wool, concrete powder or moss on buildings. Greenery goes only in overlays.
- cliff_house: tuff family (cliff_tuff); every balcony/roof projection must match. Floor names: 2층 = below the platform, 3층 = deck C level.
- monolith: no tuff variant ("tuff 변형 버전은 앞으로 만들진 말고"). The variant and its palette were removed. Concrete (monolith_concrete) only.
- The owner approved the monolith shell as it is ("이대로가 좋아", round 2 shape).

## monolith (round 3)

Shell (approved):
- Length 136 (x, open axis), height 136, depth 168 (z), thickness 5.
- 17 slices of 8, each stepping 1 forward (+z) going east.
- Shading ScaledRules: streak_min 6, streak_max 36, patch_size 16.
- Tie-hole buttons on the outer front and back faces (overlays named after the slices).

Interior (round 3 ask: "수로 정도 크기로 길을 구조물 중심에서 서로 교차되도록 양방향 두 개로…"):
- The interior floor is a pool one block deep: water at y = thickness-1, everywhere except two 5-wide paths (`path_width`).
- The paths cross at the centre. One runs along x, centred in each slice, so it follows the stagger. The other runs across the centre slice.
- A 1-block lip at the open ends (`pool_margin`) keeps the water in. A test checks that every water cell is contained.
- 80 ochre froglights under the water on a 16 grid (`pool_light_every`), symmetric about the paths (half a step off them).
- The old channel and joint lights are gone.

File: Builds/monolith/monolith.litematic.
- 136x136x186, 402744 blocks, 17 sub-regions (slice_1..17).
- Builds in ~12 s at 1.0 GB peak.

## cliff_house (round 6, commit 065f636)

- Free-standing glazed tower base on 2층, linked to the passage shaft. The fold is kept only at its front corner.
- 2층 west balcony pulled back 4. The 3층 west balcony carries the water channel from the mountain.
- Pavilion x 20..41 with a wedge room; spruces on the open roof.

Not verified: in-game loading of either file.

How to work:
- `cd ~/dev/mc-build-studio && .venv/bin/mcb build <name> [--set k=v] [--no-write]`
- Previews: builds/<name>/out/NNN.png and NNN+planting.png.
- Rotated or cropped views: scratch script with `Canvas().paste(res.full, turns=t)` + `iso_image`.
- Render auto-res: `render.BUDGET` caps the sub-voxel grid at 40M cells (4, then 2, then 1 per block).

Gotchas:
- Stairs `shape` clashes with `Palette.block(shape=)`.
- Tone blocks resolve to primary in `role_of`.
- Leaves need persistent=true.
- A paste never carves.
- Overlays are pasted with their names as tags: give an overlay a module's name to merge it into that sub-region.
- Water at an open edge flows out in game: keep a lip.
- The owner interrupts on silence: post short progress lines.
