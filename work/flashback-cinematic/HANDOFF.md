# flashback-cinematic: handoff (2026-12-18)

Repo: `~/dev/flashback-director` (local only, never push), branch `main`, HEAD e9de136, 198 tests pass. Spec: `docs/superpowers/specs/2026-12-16-flashback-director-design.md` (12 = milestones, 18 = M3, 19 = M4).

## State
- M1, M2, M3 skeleton done. Fixed camera (`shot = "fixed"`, F3 XYZ straight into the keyframe) checked by owner in Flashback preview (`builds/m3check`).
- M4 arrival scenes done (spec 19.1): `fbd events` finds arrivals (new place within 96 blocks, reached from far, 30 s stop; history from all replays before `--from`) and suggests a crane range; `shot = "crane"` (kind C) is a crane up. Owner checked both cranes in `builds/m4check` in Flashback preview. Nether-roof arrivals say first person instead.
- Shulker range: 4 arrivals (2 crane, 2 nether roof). `events.md` in repo root regenerated (272 events). Cache 33 MB (40 replays).
- `builds/shulker/build.toml` is only a draft; owner will write the scenario properly later.
- Test scenes left in editor files: `[fbd] m3check` (12T11_19_11), `[fbd] m4check` (12T03_31_22, 14T04_21_47). Harmless.

## Paused (owner 2026-12-18: "later")
- M4 mob POV: findings in spec 19.2 (TRACK_ENTITY keyframe JSON keys, tickrate keyframe, game packet id 1 looks like AddEntity, move_entities has every entity). Next: decode id/UUID/type from packet 1, map type ids to names from the 26.3 jar.
- M4 crisis (slow motion via tickrate keyframe, needs health decoding).

## Not verified
- `fbd assemble` on a full set of real renders. 12 of 17 shulker replays have no editor file yet.

## Rules (still in force)
Replay zips read-only; write under /Volumes/SangHun only for approved editor-state writes after backup and lsof check, only `[fbd] ` scenes. Delete checked test renders right away (local disk is small). No `--write` or `--save-sample` by subagents. Commits end with the Co-Authored-By line. Reply to owner in Korean.
