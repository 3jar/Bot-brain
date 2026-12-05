# mc-build-studio handoff — 2026-12-06

State: cliff_house round 6 exported and committed in ~/dev/mc-build-studio (last commit 065f636, 121 pytest tests green).

Owner standing preferences (said "from now on" / decided):
- One main .litematic per build, with the modules as sub-regions. No separate module files.
- Tuff family for the building (palette cliff_tuff). Stone and concrete stay available only via `--variant`.
- No green, wool, concrete powder or moss on the building. Greenery (vines, moss, trees) goes only in the planting overlay (palette cliff_sculpt).
- Brutalism = one base block; the other blocks only shade it.
- Every balcony and roof projection must match. The roof downstand equals the balcony bumper.
- Floor names the owner uses: 2층 = the floor below the platform/pavilion (deck B level, y 15..21); 3층 = deck C level.

cliff_house.litematic (round 6):
- 76x100x41, 37610 blocks with planting; Version 7.1, data 5023.
- Sub-regions: terraces, lower_floor, tower, pavilion, passage, planting.

Geometry now (build.py; helpers `_tz0`, `_grid`, `_shaft`, `_mullions`):
- Tower x 0..19, z 2..21: its front is on the glass line z 21. The platform (deck A) spans x -3..62 with its front at z 25.
- 2층 (`lower_floor()`):
  - Tower base x 0..19 is a free-standing block, built along the tower's lines (corners, centre).
    - Front: clear glass.
    - West and east faces: polished_tuff_wall mullions + glass in symmetric runs.
    - North: it runs back into the mountain to the shaft's south wall (z -8), with its own slabs for z<0 and a door into the shaft. The old B-level corridor is gone; the C-level corridor stays.
  - A 2-wide open gap at x 20..21.
  - `concrete_hall` x 22..62: grooves on the grid, one entrance (bay 1), lit lines at 2/3 height.
- Platform fold: kept only at the front corner (x -3..-2, z 22..25).
- Deck B no longer has a west parapet.
- West balconies (`side_ext=6`, x -9..-4):
  - Deck B's: front pulled back `side_pullback=4`, to z 21.
  - Deck C's: front at 25. It carries the water channel (x -8..-4) from z -`waterway_back` (-6) inside the mountain to the front, where 3 spouts pour over. The old channel at x 0..4 is gone.
- Pavilion: x 20..41. Wedge room on the roof's east end. 3 spruces on the open roof. See git log bc0be1c.

Not verified: in-game loading, and in-game water behaviour (sources fill the channel; the spouts should fall).

How to work:
- `cd ~/dev/mc-build-studio && .venv/bin/mcb build <name> [--set k=v] [--variant name] [--no-write]`
- Previews: builds/<name>/out/NNN.png and NNN+planting.png.
- For cropped or rotated views, use a scratch script: `Canvas().paste(res.full, turns=t)` + `iso_image`. Print character strips of facades for exact checks.
- zsh does not word-split `$v`.

Gotchas:
- Stairs `shape` clashes with `Palette.block(shape=)`.
- Tone blocks resolve to primary in `role_of`.
- Leaves must be persistent=true.
- A paste never carves: carve doors in the canvas that owns the wall.
- The owner interrupts on silence: post short progress lines.
