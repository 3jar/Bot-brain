# mc-build-studio handoff — 2026-12-06

State: cliff_house round 5 is exported and committed in ~/dev/mc-build-studio. The last commit is bc0be1c, and all 121 pytest tests pass.

Owner standing preferences (said "from now on" / decided):
- One main .litematic per build, with the modules as sub-regions. No separate module files.
- Tuff family for the building (palette cliff_tuff). Stone and concrete stay available only via `--variant`.
- No green, wool, concrete powder or moss on the building. Greenery (vines, moss, trees) goes only in the planting overlay (palette cliff_sculpt).
- Brutalism = one base block; the other blocks only shade it.
- Every balcony and roof projection must match. The roof downstand equals the balcony bumper.

cliff_house.litematic (round 5):
- 76x100x41, 37292 blocks with planting; Version 7.1, data 5023.
- Sub-regions: terraces, lower_floor, tower, pavilion, passage, planting.
- Empty cells are structure_void. Litematica skips them, so a paste does not clear terrain there.

Round-5 changes (owner: "파빌리온 아랫층을 탑 유리 골격에 맞게…"):
- Tower moved forward so that its front lies on the glass line (z 21). The tower now spans z 2..21. The helper `_tz0(p)` gives the tower's back face. The walkway now runs up to z 1.
- Tower grid `_grid(p)`: 9-wide bodies and 2-wide slots. The slot starts are at x 9, 20, 31, 42, 53, …
- Floor below the platform (`lower_floor()`, sub-region lower_floor):
  - Under the tower: concrete at the tower's corner and centre lines, glass between them.
  - A lit glazed slot at x 20..21.
  - `concrete_hall` from x 22 to the platform end (x 62). Its grooves sit at the grid slots. It has one entrance (bay `entrance_bay=1`, 3 wide) and lit lines at `line_height` (y 19) in the other bays.
  - The old glass room and wall mass are gone.
- Pavilion shortened to x 20..41 (`pavilion_x1`). The rest of the platform is an open roof with 3 spruces at its back (z 1..4), where their canopies reach into the mountain. The sculpt role `tree` = spruce_log + persistent spruce_leaves.
- Wedge (`wedge_room`):
  - Sits `wedge_margin=4` in from the roof's east edge; its vertical face (with a glass slot) looks east, and its slope rises from the tower side.
  - Size: length 16, rise 16, depth 12 (z 2..13).
  - Hollow and usable. A stair inside the pavilion (x 38..39) climbs north through the roof into it.
- New parts in mcb/parts/brutal.py: `wedge_room`, `concrete_hall`. New part in terrace.py: `spruce`. All have tests.

Interpretation to confirm with the owner: "통유리" was read as the part under the tower (glass between the tower's lines). The concrete wrap was read as the part under and beyond the pavilion.

Not verified: in-game loading.

How to work:
- `cd ~/dev/mc-build-studio && .venv/bin/mcb build <name> [--set k=v] [--variant name] [--no-write]`
- Previews: builds/<name>/out/NNN.png and NNN+planting.png.
- For back/side or cropped views, render `Canvas().paste(res.full, turns=t)` with `iso_image` (scratch script).
- zsh does not word-split `$v`.

Gotchas:
- Stairs `shape` clashes with `Palette.block(shape=)`.
- Tone blocks resolve to primary in `role_of`.
- Leaves must be persistent=true or they decay in game.
- The owner interrupts on silence: post short progress lines.
