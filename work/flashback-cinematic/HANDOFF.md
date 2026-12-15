# HANDOFF: flashback-cinematic (2026-12-16, after M1 implementation)

## State
- Repo: ~/dev/flashback-director, branch `m1-diorama`, HEAD 17efbec. Not merged, not pushed.
  - Spec: docs/superpowers/specs/2026-12-16-flashback-director-design.md. Section 17 is the first content.
  - Plan 1: docs/superpowers/plans/2026-12-16-flashback-director-m0-m1.md.
- Plan 1 progress:
  - Tasks 1-11 are implemented through subagent-driven development, with spec and quality reviews per batch.
  - A final opus review found issues; all of its Important items are fixed in 17efbec.
- Tests: 95 pass, with the SSD mounted (91 unit tests + 4 tests on real replays). There is also 1 slow test over all 44 replays, which passed earlier.
- CLI: `.venv/bin/fbd info | check-state | diorama <zip> --start T --end T [--name D01] [--write]`.
  - Without `--write` it is a dry run.
  - `--write` backs up the editor file to `<uuid>.json.bak-*` first.
  - It replaces only scenes whose name starts with "[fbd] <name> ".
- Owner's video goal:
  - Topic: making a giant shulker farm. Side farms are built first, and shulkers are brought over from the End.
  - Length: about 30 minutes.

## Facts verified this session
- Replay file names are the time the recording ENDED.
- Flashback 0.50 editor files (from bytecode):
  - Flashback autosaves the open replay's editor file every 30 s and on close.
  - If the file fails to load, Flashback DELETES `<uuid>.json`. Restore it from `.bak-*`.
- Camera keyframe `position` is the feet position (eye - 1.62).
- LINEAR and HOLD are the real enum names.
- Scene keys are exactly: name, keyframeTracks, exportStartTicks, exportEndTicks, history.
- Heightmap offset: on a real replay, feet - (column top + 1) is most often 0.

## M1 candidate segments
All are dry-run clean after the fixes: sky exposure 100%, every shot OK, no 180-degree flips.

| Content | Replay | Range | Note |
|---|---|---|---|
| End | 2026-12-12T03_31_22 | 1:14:30-1:17:30 | Recommended first, because farm-site heightmaps miss structures built later. |
| Breeder | 2026-12-11T22_20_35 | 51:30-54:30 | |
| Farm build | 2026-12-13T03_19_08 | 2:48:00-2:51:00 | |

## Waiting on the owner
1. Task 12, using practice replay 2026-12-16T02_52_56:
   - Add 1 camera keyframe and 1 FOV keyframe; if available, also Speed/Timelapse and Time of Day keyframes.
   - Add a second scene.
   - Close the replay.
   - Then run `fbd check-state <zip> --save-sample tests/fixtures/editor_state_sample.json` and write test_sample_format.py (Task 12 Step 3).
2. Punchy! Moves check: does the recorded player get the animations in Flashback?
   - punchy-moves-1.1-fabric-26.3.jar and the Fluid & Foolish pack are installed.
3. Corrections to content/shulker-farm.yaml: the order of events, and what replay 11T03 is.

## Next after Task 12
1. Task 13/14: run `--write` on the chosen segment, only after the owner confirms the replay is closed.
2. Render tests: tilt-shift strengths 64/256/1024, plus the optional Punchy! Moves check.
3. Finish the branch with superpowers:finishing-a-development-branch.
