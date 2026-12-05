# mc-build-studio handoff — 2026-12-06

State: cliff_house round 3 exported and committed in ~/dev/mc-build-studio (last commit da4232a, 118 pytest tests green).

Owner standing preferences (said "from now on" / decided):
- One main .litematic per build, with the modules as sub-regions. No separate module files. The owner moves or hides sub-regions in Litematica's placement settings.
- Tuff family for the building (palette cliff_tuff). Stone and concrete stay available only via `--variant`.
- No green, wool, concrete powder or moss on the building. Greenery goes only in the planting overlay (palette cliff_sculpt).
- Brutalism = one base block; the other blocks only shade it.

Game folder now holds only castle/castle.litematic, modern_house/modern_house.litematic and cliff_house/cliff_house.litematic. Old module and variant files were deleted; they were generated outputs.

cliff_house.litematic:
- 87x100x33, 37884 blocks; Version 7.1, data 5023; re-read OK.
- Sub-regions: terraces, pavilion, tower, passage, planting.
- Empty cells in sub-regions are minecraft:structure_void. Litematica 0.29.1's SchematicPlacingUtils skips them (checked in the jar bytecode with javap), so overlapping or moved sub-regions keep each other's blocks. The flip side: a paste does not clear existing terrain there.

Round-3 geometry (owner feedback on the photo, ref/2.jpg):
- The top platform (deck A: x -3..62, front z 25, y 23) carries the tower and the pavilion. The tower starts on it and does not continue below.
- The platform's west (tower-side) end folds down to deck B (2 thick). A 2-block downstand hangs under its front edge.
- Floor below the platform: tall interior (7). Deck B's parapet is 3 high, so the balcony opening is only 2 high.
- A covered walkway runs from the tower's west face into the mountain at platform + 2 stories, with an open west end. Below it a passage shaft with a lit glass slot is partly exposed.

Not verified: in-game loading of the sub-region file. Specifically, that the placement settings list the sub-regions and that structure void stays invisible.

Next step: owner feedback (words, or an edited save -> `mcb diff cliff_house <file>`). diff now compares against the whole build including planting.

How to work:
- `cd ~/dev/mc-build-studio && .venv/bin/mcb build <name> [--set k=v] [--variant name] [--no-write]`
- Previews: builds/<name>/out/NNN.png (building) and NNN+planting.png.
- zsh does not word-split `$v`: pass `--variant` arguments literally.

Gotchas:
- 26.3 has concrete stairs and slabs.
- Stairs `shape` clashes with `Palette.block(shape=)`.
- Tone blocks resolve to primary in `role_of`.
- Owner interrupts on silence: post short progress lines.
