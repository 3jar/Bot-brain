# mc-build-studio handoff — 2026-12-06

State: cliff_house v2 exported and committed in ~/dev/mc-build-studio (last commit 44d35bf, 117 pytest tests green).

Written to schematics/Builds/cliff_house/ (all v7.1, data 5023, re-read OK):
- cliff_house.litematic: building only, palette cliff_tuff; 87x100x29, 37512 blocks
- cliff_house+planting.litematic: building plus greenery
- cliff_house-stone / cliff_house-concrete: palette variants, full build only
- modules: __tower, __terraces, __pavilion, __planting
Castle and modern_house files from earlier are unchanged.

Owner decisions (round 2, 2026-12-06):
- Bigger scale; the photo-like reference is ref/2.jpg, the Minecraft idea model is ref/1.jpg.
- No green, wool, concrete powder or moss on the building. Greenery lives only in the planting overlay (palette cliff_sculpt).
- Brutalism = one base block; the other palette blocks only shade it. Owner likes tuff bricks or stone, and wants light gray concrete as a survival-friendly option.
- Tower: one square tower with four slightly thick lines running down from the centre of the top. Thin lines appear on the lower front face.

What exists now:
- Palette `tones` per role: stain, shadow, cap, patch. A missing tone falls back to the base block.
- Palette options: `include = [...]`, a `[shade]` table, and nested fallback chains.
- `mcb/shade.py` runs before the connect pass.
- `BuildResult.overlays` writes `<name>+<overlay>` and `<name>__<overlay>` files.
- `VARIANTS` in build.py plus `mcb build <name> --variant all`.
- `parts/brutal.py`: `square_tower`, `face_lines` (groove, fin, slit), `stair_flight`, `bay`.
- `terrace.deck`: slabs are 2 thick, with planter troughs and parapet gaps.
- Tower line style defaults to groove. fin looked like pipes in the render; slit is the lit option.

Not verified: loading in Litematica in game (Claude cannot run the game).

Next step: owner feedback on v2 (words, or an edited save -> `mcb diff cliff_house <file>`).

How to work:
- `cd ~/dev/mc-build-studio && .venv/bin/mcb build <name> [--set k=v] [--variant all] [--no-write]`
- Previews: builds/<name>/out/NNN.png and NNN+planting.png.
- `mcb params cliff_house` lists the variables and the variants.

Gotchas:
- 26.3 has concrete stairs and slabs (no walls). Trust the registry, not memory.
- A stairs block's own `shape` property clashes with `Palette.block(shape=...)`. The shading pass drops it; the connect pass recomputes it.
- Tests compare block ids or roles carefully: tone blocks (for example polished_tuff) resolve to the primary role in `role_of`.
- Owner interrupts on silence: post short progress lines while working.
