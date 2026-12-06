# mc-build-studio handoff (2026-12-07)

State: two active builds in ~/dev/mc-build-studio. Last commit 66cf781. 126 pytest tests green. Nothing pushed (never push).

Owner standing preferences (said "from now on" / decided):
- One main .litematic per build, with modules as sub-regions. No separate module files.
- Brutalism = one base block; the other blocks only shade it.
- No green, wool, concrete powder or moss on buildings. Greenery goes only in overlays.
- cliff_house: tuff family (cliff_tuff); every balcony/roof projection must match. Floor names: 2층 = below the platform, 3층 = deck C level.
- monolith: no tuff variant ("tuff 변형 버전은 앞으로 만들진 말고"). Concrete (monolith_concrete) only.

## monolith (round 5, commit 66cf781)

Round 5 ask: "조명을 바다랜턴으로 바꾸고, 뚫리는쪽 길은 사선인데 이거 직선으로… 벽면 광원을 수면 아래로 둬서 직접적으로 광원이 보이지 않게. 맨 아랫 부분만 조금 길이를 늘려서 아랫층에 5층 높이 정도를 비워줘. 비어있는 5층 중 2층부터 4층까지 유리판으로, 벽면으로부터 한 칸 들어간 상태에… 맨 아래에 딱 한 층으로 계단으로 둘러싸 덮어서 살짝 자연스럽게 끝나게… 아랫층은 윗층보다 위 아래 벽면을 더 얇게 해서 위 아래 두께감 차이를 최소화"

Interpretation used (told to the owner; may need correcting):

Lower storey under the tube:
- Floor slab `lower_base` 1, then `lower_height` 5 empty layers. The tube floor (the lower storey's ceiling) is `floor_thickness` 3; the roof stays 5.
- All round, including the open ends: layers 2-4 (`glass_from`/`glass_to`) are glass panes one block in from the face. Layers 1 and 5 are concrete, two deep (sill and lintel).
- The rings use the 8-neighbour footprint (`_foot`/`_ring`), so the band follows the stagger jogs and stays closed.
- The lower storey is enclosed (no entrance yet).

Skirt (`skirt`):
- Bottom-half stairs one block outside the footprint at y=0, facing the building.
- Inner corners face along z, outer corners along x, so connect resolves the inner/outer shapes.
- Placed via the per-slice overlays (with the tie holes), so shading leaves them as plain light_gray_concrete_stairs.

Pool:
- The x path is straight at z = D//2 + lean//2.
- The light lines are straight too.
- Lights are sea_lantern (no axis).

Wall lights:
- At the water row (y = yw) inside the slab under each inner wall foot, mid-slice. The wall covers them; they face only water.
- Skipped where the cross path meets the wall (slices 16, 17), so there are 64 of them.

Shell:
- Tube length 136, height 52, depth 168, 34 slices of 4, step 1.
- Total height 58. File 136x58x201, 271856 blocks, 34 sub-regions.

Shared code changes:
- `ShadeRules.grounded` (default False): no soffit shadow on the canvas's bottom layer. Only monolith sets it, so cliff_house output is unchanged.
- buildrun: preview number = highest existing + 1 (gaps no longer reuse numbers).
- buildrun: the overlay preview name falls back to `NNN+overlays.png` when the names are long.

## cliff_house (round 6, commit 065f636)

- Free-standing glazed tower base on 2층, linked to the passage shaft. The fold is kept only at its front corner.
- 2층 west balcony pulled back 4. The 3층 west balcony carries the water channel from the mountain.
- Pavilion x 20..41 with a wedge room; spruces on the open roof.

Not verified in game:
- loading of either file
- whether the monolith water stays put next to the trapdoors
- the look of the sea-lantern glow through the water

How to work:
- `cd ~/dev/mc-build-studio && .venv/bin/mcb build <name> [--set k=v] [--no-write]`
- Previews: builds/<name>/out/NNN.png and NNN+planting.png / NNN+overlays.png.
- Close-ups: scratch script that copies a box of `res.whole` into a new Canvas, then `render.iso_image`.
- Render auto-res: `render.BUDGET` caps the sub-voxel grid at 40M cells (4, then 2, then 1 per block).

Gotchas:
- Stairs `shape` clashes with `Palette.block(shape=)`.
- Tone blocks resolve to primary in `role_of`.
- The shade pass also re-tones stairs and slabs of a toned role. Put pieces that must stay plain into overlays.
- 26.3 has light_gray_concrete stairs and slabs.
- Leaves need persistent=true.
- A paste never carves.
- Overlays are pasted with their names as tags: give an overlay a module's name to merge it into that sub-region.
- Water at an open edge flows out in game: keep a lip. Flowing water does not enter trapdoor cells.
- The owner interrupts on silence: post short progress lines.
