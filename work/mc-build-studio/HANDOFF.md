# mc-build-studio handoff — 2026-12-06

State: cliff_house round 4 exported and committed in ~/dev/mc-build-studio (last commit 023e1b0, 118 pytest tests green).

Owner standing preferences (said "from now on" / decided):
- One main .litematic per build, with the modules as sub-regions. No separate module files. The owner moves or hides sub-regions in Litematica's placement settings.
- Tuff family for the building (palette cliff_tuff). Stone and concrete stay available only via `--variant`.
- No green, wool, concrete powder or moss on the building. Greenery goes only in the planting overlay (palette cliff_sculpt).
- Brutalism = one base block; the other blocks only shade it.
- All balcony and roof projections must match ("다르면 이상함"). The roof downstand equals the balcony bumper.

Game folder holds only castle/castle.litematic, modern_house/modern_house.litematic and cliff_house/cliff_house.litematic.

cliff_house.litematic (round 4):
- 76x100x41, 35703 building blocks (36785 with planting); Version 7.1, data 5023.
- Sub-regions: terraces, pavilion, tower, passage, planting.
- Empty cells in sub-regions are minecraft:structure_void. Litematica 0.29.1 skips them (checked with javap), so overlapping sub-regions keep each other's blocks; a paste does not clear terrain there.

Round-4 geometry (builds/cliff_house/build.py):
- Shared variables:
  - `front=25` is every deck front and the pavilion roof front.
  - `overhang=4`: glass sits at z 21 on every floor, including the lower box and the core front.
  - `downstand=2` is used under the platform front and under the pavilion roof edges (south and east). It equals the deck parapet (2).
- Deck is now `Deck(x0, x1, y, parapet)`, with no per-deck z.
  - C: -3..44 @7
  - B: -3..66 @14, parapet 3
  - A (platform): -3..62 @23
  - D: 20..66 @0
- Deck B (interpreted as the "2층" balcony = the floor below the platform) ends at the tower line (x -3, the platform fold). `side_ext=6` continues it to x -9, with a south parapet only and an open west end where the mountain meets it.
- Pavilion:
  - Attached to the tower's east face: x 20..54, glass south/east, interior `pavilion_height=8` (raised from 7 so the glass shows 4 high).
  - The roof runs `roof_into_tower=2` onto the tower (x 18..19). That part is visible in front of the tower's face at z 20..25.
- Passage (back, mountain side), `Passage` dataclass:
  - Walkway x 6..13, z -1..-14, floor at platform + 2 stories (y 37). It is glazed for its first 6 blocks, then solid.
  - The door is the tower's north slot.
  - A shaft at z -14..-8 goes down to deck C level, with a lit slot on its east face.
  - Corridors at the C and B floors run into the back walls (z 0). The door cells are carved in `full`.
- The waterfall moved to x 0..4 on deck C, under the tower.
- The old west walkway and west shaft were removed.

Not verified: in-game loading of the sub-region file.

Next step: owner feedback (words, or an edited save -> `mcb diff cliff_house <file>`).

How to work:
- `cd ~/dev/mc-build-studio && .venv/bin/mcb build <name> [--set k=v] [--variant name] [--no-write]`
- Previews: builds/<name>/out/NNN.png and NNN+planting.png.
- Back/side views: render `Canvas().paste(res.full, turns=t)` with `iso_image` (a scratch script, not in the repo).
- zsh does not word-split `$v`: pass `--variant` arguments literally.

Gotchas:
- 26.3 has concrete stairs and slabs.
- Stairs `shape` clashes with `Palette.block(shape=)`.
- Tone blocks resolve to primary in `role_of`.
- The owner interrupts on silence: post short progress lines.
