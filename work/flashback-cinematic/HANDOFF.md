# flashback-cinematic: handoff (2026-12-18)

Repo: `~/dev/flashback-director` (local only, never push). Spec: `docs/superpowers/specs/2026-12-16-flashback-director-design.md` (section 12 = milestones, section 18 = M3 skeleton).

## State
- M1, M2, M3 skeleton all merged into local `main` (HEAD 81d3fa2, fast-forward, branch m3 deleted). 184 tests pass.
- M3 skeleton:
  - `timeline_cache.py`: `cache/<uuid>.npz` in the repo (gitignored), keyed by zip size+mtime. 25 s extract -> 0.03 s.
  - `fbd events --from A --to B --out events.md`: dimension changes, teleports, long flights, stays. 18 shulker replays -> 268 events in `events.md` (repo root, gitignored). Refuses to write on the replays drive.
  - `build.toml` chapters: `[[chapter]]` (title, target) + `[[chapter.part]]`; `shot` = auto | diorama | first | timelapse | fixed (camera = F3 XYZ, yaw/pitch = F3 Facing, optional timelapse_seconds, fov). Clips numbered per chapter (1D01, 2T01); kind S = fixed. Dry run prints chapter length vs target.
  - Fragments under 2 s (after the dimension-change delay) are dropped and logged.
- `builds/shulker/build.toml`: a draft scenario (8 chapters, 65 clips, 26:30 vs 30:00) built only from the event index; notes marked "추정". Owner said (2026-12-18) the scenario will be written properly later; do not polish it now.
- `builds/m2/renders` deleted (owner approved).

## Not verified yet
- A chaptered build has never been written to Flashback and rendered. `fixed` shot never rendered.
- `fbd assemble` never run on a full set of real renders.
- 12 of the 17 shulker replays have no editor file: owner must open and close each once in Flashback before `--write`.

## Next (proposed to owner 2026-12-18)
1. Done: merge m3.
2. Write one chapter to Flashback, render it, check chapter numbering and a `fixed` cut by eye (needs owner approval for the SSD write and an F3 camera position for the fixed cut).
3. M4 documentary cuts (base timelapse, arrival, mob POV, crisis).
- Deferred: chapter length fitting, more event kinds (arrival, base enter/exit, mob approach, death), M5 theme features.

## Rules (still in force)
Replay zips read-only; write under /Volumes/SangHun only for approved editor-state writes after backup and lsof check, only `[fbd] ` scenes. Delete checked test renders right away (local disk is small). No `--write` or `--save-sample` by subagents. Commits end with the Co-Authored-By line.
