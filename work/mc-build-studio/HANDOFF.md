# mc-build-studio handoff (2026-12-07)

State: two active builds in ~/dev/mc-build-studio. Last commit 8f720d9; 124 pytest tests green. Nothing pushed (never push).

Owner standing preferences (said "from now on" / decided):
- One main .litematic per build, with modules as sub-regions. No separate module files.
- Brutalism = one base block; the other blocks only shade it.
- No green, wool, concrete powder or moss on buildings. Greenery goes only in overlays.
- cliff_house: tuff family (cliff_tuff); every balcony/roof projection must match. Floor names: 2층 = below the platform, 3층 = deck C level.
- monolith: no tuff variant ("tuff 변형 버전은 앞으로 만들진 말고"). Concrete (monolith_concrete) only.

## monolith (round 4, commit 8f720d9)

Round 4 ask: "높이를 2/5 정도로 줄여줘. 그리고 전처럼 스탭 수 늘리고, 스탭 크기는 작게. 그리고 물에 광원 박지 말고 길 양 옆에 격자 없이 쭉 박고, 그 위에 iron trap door 로 다 덮기. 그리고 스탭 중간마다 내부 양쪽 끝에 광원 하나씩 설치해서 벽면으로 빛번짐 되게. 그리고 길 좀만 넓혀줘. 2배 정도로"

Shell:
- Length 136 (x, open axis), height 54 (was 136), depth 168 (z), thickness 5.
- 34 slices of 4 (was 17 of 8). Each steps 1 forward (+z) going east.
  - A 1-block step is the minimum, so the total lean doubled to 33. The owner was told this.
- Shading: ShadeRules streak_min 4, streak_max 18, patch_size 12.
- Tie-hole buttons on the outer front and back faces (overlays named after the slices).

Interior:
- Pool one block deep: water at y = T-1, everywhere except two crossing paths, `path_width` 10 (was 5), grates included.
- The x path is centred in each slice and follows the stagger. The cross path runs through the centre slice.
- A 1-block lip at the open ends (`pool_margin`) keeps the water in.
- No lights in the water. `pool_light_every` was removed.
- `path_lights`: every in-bounds path cell with any 8-neighbour pool cell gets an ochre froglight at y = T-2 and an iron_trapdoor (half=top, open=false, facing=north) at y = T-1, flush with the path.
  - The lines are unbroken, turn the corners and follow the stagger jogs.
  - Path cross-section: grate, 8 floor, grate.
- `wall_lights`: one froglight per slice at x = mid, y = T, set into each inner wall face (z = dz+T-1 and dz+D-T), for wall wash.
- Counts: 608 floor lights with grates, 68 wall lights, 18352 water.
- The palette detail gained `grate = "iron_trapdoor"`.

File: Builds/monolith/monolith.litematic.
- 136x54x201, 289442 blocks, 34 sub-regions (slice_1..34).
- Builds in ~8 s at 0.65 GB.

buildrun fix: the overlay preview name falls back to `NNN+overlays.png` when the joined overlay names would exceed 60 chars. 34 slice names made the name too long for the OS.

## cliff_house (round 6, commit 065f636)

- Free-standing glazed tower base on 2층, linked to the passage shaft. The fold is kept only at its front corner.
- 2층 west balcony pulled back 4. The 3층 west balcony carries the water channel from the mountain.
- Pavilion x 20..41 with a wedge room; spruces on the open roof.

Not verified in game:
- loading of either file
- monolith water staying put next to the trapdoors
- how the wall-wash light looks

How to work:
- `cd ~/dev/mc-build-studio && .venv/bin/mcb build <name> [--set k=v] [--no-write]`
- Previews: builds/<name>/out/NNN.png and NNN+planting.png / NNN+overlays.png.
- Render auto-res: `render.BUDGET` caps the sub-voxel grid at 40M cells (4, then 2, then 1 per block).

Gotchas:
- Stairs `shape` clashes with `Palette.block(shape=)`.
- Tone blocks resolve to primary in `role_of`.
- Leaves need persistent=true.
- A paste never carves.
- Overlays are pasted with their names as tags: give an overlay a module's name to merge it into that sub-region.
- Water at an open edge flows out in game: keep a lip. Flowing water does not enter trapdoor cells.
- The owner interrupts on silence: post short progress lines.
