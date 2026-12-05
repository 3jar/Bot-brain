# mc-build-studio handoff — 2026-12-06 05:30 KST

State: v1 built and committed in ~/dev/mc-build-studio (15 commits, 93 pytest tests green). Plan: docs/superpowers/plans/2026-12-06-mc-build-studio.md, all 17 tasks done.

Written to the game: schematics/Builds/castle/{castle, castle__tower, castle__gatehouse, castle__wall}.litematic and schematics/Builds/modern_house/{modern_house, __ground, __upper}.litematic (all v7.1, data 5023, reread OK).

Not verified: loading in Litematica in-game (Claude cannot run the game). Owner should load both and check the schematic verifier shows no wrong block states.

Next step: owner in-game check, then the first real job: owner sends an inspiration image + description (+ palette) -> write builds/<name>/build.py from parts, `mcb build`, look at builds/<name>/out/latest.png, hand over with `mcb params`.

How to work:
- `cd ~/dev/mc-build-studio && .venv/bin/mcb build <name> [--set k=v] [--no-write]`; preview PNG in builds/<name>/out/.
- Palettes in palettes/*.toml; `mcb palette check <name>` writes a swatch PNG; `mcb palette from <file>` proposes one from a sample.
- `mcb diff <name> <edited.litematic>` aligns (translation only) and reports per module tag; flags palette swaps.
- MC update: `mcb setup --version <v>` (runs data generator from Modrinth meta jars, Java 25 from meta/java_versions).

Gotchas:
- 26.x model JSON texture values may be objects {"sprite": ...}; handled in mcb/models.py.
- `chain` is now `iron_chain`.
- Ring outlines default to face-joined (solid=True); thin rings look broken from the diagonal.
- Owner interrupted the earlier session (f27f6456) for silence: post short progress lines while working.
