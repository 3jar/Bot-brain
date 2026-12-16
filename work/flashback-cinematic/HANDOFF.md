# HANDOFF: flashback-cinematic (2026-12-17, M1 render tests with the owner)

## State
- Repo: ~/dev/flashback-director, branch `m1-diorama`, HEAD f202b95. Not merged, not pushed. 109 tests pass (1 slow deselected) with the SSD mounted.
- Camera defaults (owner chose T03):
  - Distance 12/14.5/19/26 by speed. Pitch 40. Camera behind the direction of travel.
  - Cuts keep the same yaw or turn at least 90 degrees.
  - Camera within 1 block above a column top counts as inside blocks; that yaw is rejected.
- Centering (c198005), needed because the tilt-shift focus reads the centre pixel:
  - lead 0, smoothing 0.25 s horizontal and 0.5 s vertical, vertical lag 1 block.
  - The tool prints the player's offset from the screen centre.
  - On the End segment: 0.11 (95%) and 0.15 (max), was 0.47 and 0.61.
- Safety:
  - While a replay is open, Flashback overwrites the editor file from memory. The tool refuses to write while lsof shows the zip open; this lost a T02 write once.
  - `--write --wait` waits for the replay to close, then writes.

## Written to the SSD (backed up first)
- End replay 2026-12-12T03_31_22 (uuid f32c4eb0...) holds scene "[fbd] D01 디오라마 1:14:30-1:17:30".
  - 6 shots, all OK: 1:14:30 yaw 0, 1:14:59 yaw 180, 1:15:33 yaw 315, 1:16:05 yaw 315, 1:16:32 yaw 45, 1:17:04 yaw 225.
  - Backups .bak-20261216-123422 and .bak-20261216-234310.
- Practice replay 2026-12-16T02_52_56 holds T01, T02 and T03.

## Render findings
- Export settings:
  - World Blur = Depth of Field, strength 1024. The owner judged that 1024 is where it starts to look like a miniature; 64 looks the same as off.
  - Focus Automatic, Tilt X 6.
  - Export with No GUI ticked and Render Nametags off; otherwise the Xaero minimap, MiniHUD text and nametag show up.
  - The Camera Path overlay does not appear in exports.
- Speed: 1080p60 renders at about 2x real time (10.25 s in 20 s). 1024 costs no extra time.
- With the player centred, the player is sharp and distant things are blurred.
- Still unchecked: the HOLD cut and focus lag right after a cut. Next test clip 1:15:28-1:15:38 covers the 1:15:33 cut.

## Owner rules
- Local disk is small. Delete each test-render mp4 (in the profile root) as soon as it has been checked; check lsof first.
- Reply in Korean, with technical terms in English.

## Next
1. Optional cut test (1:15:28-1:15:38), if the owner agrees.
2. Finish the branch with superpowers:finishing-a-development-branch: merge into main locally, never push without asking.
3. Then M2 onward: more segments, documentary cuts, rough-cut assembly.
4. Open question: what replay 11T03 contains.
