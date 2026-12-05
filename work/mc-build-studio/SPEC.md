# mc-build-studio — spec summary (2026-12-06)

Full spec: ~/dev/mc-build-studio/docs/superpowers/specs/2026-12-06-mc-build-studio-design.md (git repo, local).

Goal: inspiration image + owner description -> parametric Python build script -> Litematica .litematic draft (full build + per-module files) + PNG preview; owner combines in creative, gives feedback or an edited save; `mcb diff` turns edits into parameter/code changes. Not exact reproduction.

Environment: Modrinth profile "Fabulously Optimized (2)", MC 26.3 (data version 5023), Fabric 0.20.1, Litematica 0.29.1. Output dir: profile/schematics/Builds/<name>/.

Key decisions:
- Python library `mcb` + one builds/<name>/build.py per build (Params dataclass at top; `--set a.b=c` one-off overrides).
- Owner-requested palette layer: parts ask pal.block(role, shape, **state); roles primary/secondary/accent/wood/roof/glass/floor/metal/detail; mixes with weights; families (stairs/slab/wall/fence/door/trapdoor/pane) derived from blocks.json; missing shape needs `fallback` (nearest-colour suggestions); blocks outside the palette fail the build.
- Export header forced to Version 7 / SubVersion 1 / data 5023 (litemapy defaults 6 / 2975 would trigger DataFixer); reread after save.
- Block states validated against 26.3 data-generator blocks.json; connect pass computes stairs shapes and fence/wall/pane/bars connections (Litematica pastes states verbatim).
- Preview: model-element rasterisation at 4x4x4 sub-voxels; iso + elevations + plans; 140x140 thumbnail in PreviewImageData.
- v1 scope: towers/castles + modern; templates `castle`, `modern_house`. Out: spiral stairs, interiors, terrain, organic shapes, block-entity contents.
