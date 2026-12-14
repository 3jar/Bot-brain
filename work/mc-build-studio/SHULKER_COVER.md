# Shulker farm cover (brutalist), state 2026-12-14, round 8

The owner wants a brutalist stone cover around the nether-portal part of their shulker farm. The look comes from their reference photo: a concrete tower of right-angled boxes wrapped round a square column. Round 8 lays the photo itself onto the farm's ring. It is committed locally as b156bb1 on main and has not been pushed (push is never done).

## Files
- Build: `~/dev/mc-build-studio/builds/shulker_cover/build.py`. Run `.venv/bin/mcb build shulker_cover`; add `--no-write` for a dry run.
- Palette: `palettes/cover_stone.toml`. Pieces are stone. The overlays are stone_slab spawn caps and polished_blackstone_button tie holes.
- Output: `<Modrinth profile Fabulously Optimized (2)>/schematics/Builds/shulker_cover/shulker_cover.litematic`.
  - One region, 69x103x71.
  - Stone 75619, slab 5148, buttons 924.
  - Empty cells are air.
- Farm: `schematics/Farms/End Monster/Shulker/shulker_farm_gap8.litematic`.
- Previews in `builds/shulker_cover/out/`:
  - 050.png
  - 050+photo.png: photo next to the render
  - 050+below.png: worm's-eye front (SE) and back (NW)
  - 050+unrolled.png: all 4 faces unrolled, pieces coloured
  - 050+farm.png

## Geometry
- The size comes from the farm alone. The farm's portal block is 37x79x39 (farm x5-41, y0-78, z0-38). Add 9 air blocks of clearance (shulkers teleport ±8) and a 6-thick ring to get a 67x103x69 cover. The cover spans y -12..90 in farm coordinates.
- Placement: schematic origin = farm origin + (-11, -12, -16). The extra block in x and z comes from the buttons on the outer faces.
- The cover covers only the portals. The farm machinery at y 81-146 sticks out above the cover's top.

## Owner's rules (all still apply)
- One layer of even thickness.
- Constant 3-wide joints.
- Pieces are right-angled shapes (L/T/Z), not only rectangles, and very large.
- Corners always full, with no slivers.
- Flush top and bottom: the whole reads as a rectangular column.
- At most 2 pieces per face per height.
- Haphazard feel: no repeating pattern.
- Plain stone, with tie-hole buttons.
- Export as one single region.
- Round 8: reconstruct the photo; infer the hidden back from the front's pattern. The owner checked that the farm size is not ignored; it is not, see Geometry.

## Photo layout (default; the old random generator remains as layout="scatter")
- Each corner holds a stack of pieces (`STACKS`, rows 0..102). Each face is split per row band between the corners at its two ends (`ARMS`, counted in face cells: N/S faces 55, E/W faces 57).
- A share of 0 leaves a piece as just its end face at a corner, with the joint beside it: the photo's slot.
- Joints are cut from the earlier strip cell, so the face after a corner always keeps at least 3 cells of the corner's piece.
- Front = the SE corner. The S face is the photo's left face, the E face its right face.
  - F: base
  - D: Z-shaped bar ending at the corner
  - C: box wrapping the corner
  - A: top bar with a leg
  - The corner ends of F, D and A sit beside the slot. G, E and B then cross the E face.
  - J and H sit at the SW end.
- Back = the NW corner, with pieces K, L and M. Its joint heights differ from the front's.
- Checks (scratch `verify.py`):
  - max 2 pieces per face per height
  - gaps only 3
  - corners full
  - thinnest vertical run 13
  - clearance 10 (9 air)

## Open
- The photo's tower is about 3:1 (height:width) and the cover about 1.5:1, so the photo's pieces come out roughly twice as wide. Optional: raise the cover to hide the machinery (y up to about 146), which also brings it closer to the photo's proportions. The owner has not decided.
- Not answered yet: fill the empty interior with structure_void so Litematica ignores the farm blocks inside the single region.
- Scratch scripts in the session scratchpad may vanish:
  - pano.py: unrolled view
  - views.py: worm's-eye views
  - comp.py: farm composite
  - verify.py: rule checks
