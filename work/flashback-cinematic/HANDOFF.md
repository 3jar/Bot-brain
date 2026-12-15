# HANDOFF: flashback-cinematic (2026-12-16, M1 camera tuning with the owner)

## State
- Repo: ~/dev/flashback-director, branch `m1-diorama`, HEAD 55f5942. Not merged, not pushed. 101 tests pass with the SSD mounted.
- Task 12 is done (commit 02d5037).
  - The fixture is tests/fixtures/editor_state_sample.json, from the practice replay; usedByPaths is redacted.
  - Flashback re-saved our "[fbd] T01" scene unchanged: 242 camera keyframes, LINEAR/HOLD. The format is proven.
  - Keyframe formats: TIMELAPSE `{ticks, type:"timelapse"}`, which needs 2 keyframes (left = base time 0, right = timelapse length). TIME_OF_DAY `{time, type:"time", interpolation_type}`. Flashback's default interpolation is SMOOTH.
- The owner reordered the content to recording order (content/shulker-farm.yaml): sand duper, glass, breeder (11T22), obsidian farm (12T03 first part), shulkers (12T03 later part, plus 12T03_54 arriving at the breeder), materials (12T11), main build, nether part.
- Punchy! Moves animates the recorded player in Flashback (owner confirmed). Keep it on for renders.

## Owner camera feedback (after watching T01)
- Movement is smooth.
- They want the camera behind the player, looking where they go; closer; lower; pulling back less when fast.
- Applied in 55f5942: pitch 40 (was 50), distance 15/18/24/32 (was 20/25/35/50), a reward for being behind, and cuts of 0 or at least 90 degrees.
- When the view from behind is blocked, the planner picks another angle. Example: the 27:13 landing on a tall structure in the practice replay.
- The yellow lines the owner saw are Flashback's "Camera Path" overlay: replayVisuals.cameraPath = true. Bytecode suggests it is skipped while exporting; confirm in the first render.

## Practice replay 2026-12-16T02_52_56 (uuid 15d202ce...)
- Editor file has these scenes:
  - "[fbd] T01 디오라마 26:30-27:30": old camera. Its export range was changed in Flashback to 31139..37121.
  - "[fbd] T02 디오라마 26:30-27:30": new camera.
- Backups: .bak-20261216-081644 (before T01) and .bak-20261216-082640 (before T02).

## Next
1. Owner compares T01 and T02 in Flashback. Tune further if asked.
2. Task 14: render tests.
   - Tilt-shift strengths 64/256/1024.
   - Check that the camera path overlay is absent from the export.
   - Check Punchy! Moves in the export.
3. Write a real segment: End 12T03 1:14:30-1:17:30. That replay needs an editor file first: the owner opens it once and closes it.
4. Finish the branch with superpowers:finishing-a-development-branch.
