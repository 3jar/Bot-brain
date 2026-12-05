# mc-build-studio handoff — 2026-12-06

State: v1 plus role-based palettes, gravity guard and a first real job (cliff_house), all committed in ~/dev/mc-build-studio (102 pytest tests green; last commit d47741f).

Written to the game (all v7.1, data 5023, re-read OK):
- schematics/Builds/castle/{castle, castle__tower, castle__gatehouse, castle__wall}.litematic
- schematics/Builds/modern_house/{modern_house, __ground, __upper}.litematic
- schematics/Builds/cliff_house/{cliff_house, __tower, __terraces, __pavilion}.litematic (53x59x20, 11241 blocks)

cliff_house (owner request: cliff house in the feel of builds/cliff_house/ref/*, only the protruding parts, rest rough; owner adds the terrain):
- Cliff face is the plane z=0; everything protrudes south (+z). Back faces are plain secondary.
- Parts: mcb/parts/terrace.py (deck, overgrow, hanging_vines, lanterns, glass_room with floor_lights, waterfall_channel, wedge).
- Palette palettes/cliff_brutalist.toml from the owner's two palette images; glass, ochre_froglight lights, vines and water were added.
- Gravity guard swaps 427 unsupported concrete powder blocks for wool/stone of the same role.
- Water source blocks in the channel at deck C's left end flow off the open front edge in game (the waterfall forms after placing).

Not verified: loading in Litematica in game (Claude cannot run the game). The owner should check the schematic verifier for every build.

Next step: owner feedback on cliff_house (words or an edited save -> `mcb diff cliff_house <file>`). Variables: `.venv/bin/mcb params cliff_house`.

How to work:
- `cd ~/dev/mc-build-studio && .venv/bin/mcb build <name> [--set k=v] [--no-write]`; preview PNG in builds/<name>/out/.
- Palettes in palettes/*.toml; `mcb palette check <name>` writes a swatch PNG; `mcb palette from <file>` proposes one from a sample.
- `mcb diff <name> <edited.litematic>` aligns (translation only) and reports per module tag; flags palette swaps.
- MC update: `mcb setup --version <v>`.

Gotchas:
- 26.x model JSON texture values may be objects {"sprite": ...}; handled in mcb/models.py.
- `chain` is now `iron_chain`.
- Ring outlines default to face-joined (solid=True).
- Accent/primary roles are mixes: tests compare roles (pal.role_of), not block names.
- Owner interrupts on silence: post short progress lines while working.
