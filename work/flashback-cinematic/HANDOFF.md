# flashback-cinematic: handoff (2026-12-17)

Repo: `~/dev/flashback-director` (local only, never push). Spec: `docs/superpowers/specs/2026-12-16-flashback-director-design.md` (section 18 = M3 skeleton).

## State
- M1, M2 done and merged into local `main` (849c9e7).
- M3 skeleton on branch `m3` (HEAD 953ad7b, 182 tests pass), not merged yet:
  - `timeline_cache.py`: `cache/<uuid>.npz` in the repo (gitignored), keyed by zip size+mtime. 25 s extract -> 0.03 s. 18 shulker replays = 20 MB.
  - `fbd events --from A --to B --out events.md`: dimension changes, teleports, long flights, stays (>5 min within 16 blocks). Real run: 18 replays, 268 events, `events.md` in repo root (gitignored). Refuses to write on the replays drive.
  - `build.toml` chapters: `[[chapter]]` (title, target) + `[[chapter.part]]`; `shot` = auto | diorama | first | timelapse | fixed (camera = F3 XYZ, yaw/pitch = F3 Facing, optional timelapse_seconds, fov). Clips numbered per chapter (1D01, 2T01); kind S = fixed. Dry run prints chapter length vs target. Old top-level [[part]] files still work.
- Owner direction (2026-12-17): owner leads scenario and cut selection; build the skeleton fast, fix details while making the real video. Owner skipped the rough.mp4 assembly check ("I have my own idea").

## Next
- Owner and I write the real shulker-farm scenario (`builds/<id>/build.toml`) from `events.md`, chapter order in spec 17.1.
- Pending question to owner: delete `builds/m2/renders` (6 checked test renders, 444 MB)?
- Later: length fitting, place names in events, shulker POV (needs entity decoding), assemble on real renders.

## Rules (still in force)
Replay zips read-only; write under /Volumes/SangHun only for approved editor-state writes after backup and lsof check, only `[fbd] ` scenes. Delete checked test renders right away (local disk is small). No `--write` or `--save-sample` by subagents. Commits end with the Co-Authored-By line.
