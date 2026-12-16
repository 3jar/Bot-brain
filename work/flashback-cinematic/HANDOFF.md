# HANDOFF: flashback-cinematic (2026-12-17, M1 done and merged)

## State
- Repo: ~/dev/flashback-director, branch `main`, HEAD e53e862.
  - `m1-diorama` was fast-forwarded into main and deleted.
  - No remote; nothing has been pushed.
  - 109 tests pass, plus 1 slow test deselected, with the SSD mounted.
- M1 (diorama camera) is complete and verified in real renders.
- Camera defaults (owner chose T03):
  - distance 12/14.5/19/26 by speed, pitch 40;
  - camera behind the direction of travel;
  - cuts keep the same yaw or turn at least 90 degrees;
  - yaws whose camera ends up inside blocks are rejected.
- Centring: lead 0, smoothing 0.25 s horizontal and 0.5 s vertical, vertical lag 1 block. The player stays within 0.11 of the screen centre 95% of the time (max 0.15). The tilt-shift focus needs this, because it reads the centre pixel.
- Safety:
  - The tool refuses `--write` while lsof shows the replay zip open, because Flashback overwrites the editor file from memory.
  - `--write --wait` waits for the replay to close.

## Written to the SSD (backed up first)
- End replay 2026-12-12T03_31_22 (uuid f32c4eb0...): scene "[fbd] D01 디오라마 1:14:30-1:17:30", 6 shots.
  - Backups: .bak-20261216-123422 and .bak-20261216-234310.
- Practice replay 2026-12-16T02_52_56: scenes T01, T02 and T03.

## Render settings and findings (spec section 9)
- Settings:
  - World Blur = Depth of Field, strength 1024, focus Automatic, Tilt X 6.
  - Export with No GUI ticked and Render Nametags off.
  - The Camera Path overlay never shows in exports.
- 1080p60 renders at about 2x real time. Blur strength does not change render time.
- Cuts:
  - A cut takes one frame, with no in-between frames.
  - Auto focus is sharp from the first frame after a cut.
  - The HOLD tick (about 2 frames of stillness before a cut) cannot be seen.
  - A same-yaw cut is seamless: 0.07 blocks against a normal 0.2 blocks per tick.

## Owner rules
- Local disk is small. Delete each test-render mp4 from the profile root as soon as it is checked (check lsof first). Keep the scratchpad small as well.
- Reply in Korean, with technical terms in English.

## Next
- M2 (spec section 13): mode decision, scene splitting, first-person scenes, `assemble`, fixed-place timelapse `timelapse`.
- M2 is done when one segment with first-person mixed in and one build timelapse come out as `rough.mp4`.
- M2 needs its own plan; use superpowers:writing-plans.
- Open question: what replay 11T03 contains.
