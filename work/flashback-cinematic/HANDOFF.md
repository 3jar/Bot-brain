# HANDOFF: flashback-cinematic (2026-12-16)

## State
- Repo: ~/dev/flashback-director, commit 6b846cd.
  - Spec: docs/superpowers/specs/2026-12-16-flashback-director-design.md. Section 17 is the first content.
  - Plan 1 (M0+M1, diorama only, 14 tasks, full code): docs/superpowers/plans/2026-12-16-flashback-director-m0-m1.md. Includes a roadmap for plans 2-4.
  - Content draft: content/shulker-farm.yaml.
- Plan code check: all code blocks were extracted into /private/tmp/claude-501/s/199911937111/scratchpad/plancheck and run there: 55 passed, 3 skipped (the sample fixture does not exist yet). That scratch copy is disposable; it is not the implementation.
- Nothing has been implemented in the repo yet. tools/ (prototypes) is still untracked; Task 1 commits it.

## First content: shulker farm build video
- Replays 2026-12-08T23_25_36 .. 2026-12-14T05_36_06: 18 files, 26 h 30 min.
- Owner's order of events:
  1. Sand duper
  2. Glass smelting
  3. Obsidian farm
  4. Gathering materials
  5. Breeder
  6. Bringing shulkers from the End to the overworld breeder
  7. Main farm build
  8. Nether part
- Places, estimated from movement data:
  - Base: overworld (-324, -1020).
  - Stronghold / sand duper: (636, 2028), y about 36.
  - End spawn platform: around (100, 0).
  - End outer island: (1044, 84).
  - Farm site: overworld (0, -816), y 139-264.
  - Nether part: on the nether roof at (-12, -108), y 212-252.
- Recording order may differ from the owner's order: the breeder session (11T22) comes before the obsidian session (12T03). Ask the owner to confirm.
- Implications of this content:
  - Length fitting becomes mandatory.
  - New `fbd timelapse` (fixed-camera site timelapse) goes into plan 2.
  - Shulker POV goes into plan 3.
  - The nether roof is allowed as diorama.
  - Indoor stronghold shots use a manual fixed angle.

## Next
1. Owner picks Subagent-Driven or Inline execution of plan 1.
2. Owner gives the TOPIC (not given yet) and the target video length.
3. Owner corrects content/shulker-farm.yaml.
4. Task 12 needs the owner, using practice replay 2026-12-16T02_52_56: add a camera keyframe, a FOV keyframe and, if available, Speed/Timelapse and Time of Day keyframes; add a second scene; close the replay.
