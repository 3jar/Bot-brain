# flashback-cinematic SPEC (condensed; full Korean spec in repo)

Full spec: ~/dev/flashback-director/docs/superpowers/specs/2026-12-16-flashback-director-design.md (git commit 7e2fb6b). Status: awaiting owner review.

## Goal
Third-person-first documentary-style survival video from 44 Flashback replays (48.7 h) rendered offline on a MacBook Air M2 16 GB (fanless).

## Decisions (owner-approved)
- Main shot: diorama tracking cam (45-60 deg down, fixed yaw per shot, parallel follow, player centred) + tilt-shift via Euphoria shader (WORLD_BLUR=2, WB_DOF_FOCUS=0 autofocus, TILT_SHIFT ~±6, WB_DOF_I via test renders) + shaders.
- Principle: each shot type has a purpose; where it fails, drop it and use a fitting method. Underground/indoor/nether/open GUI -> first-person (spectate; owner verified perfect with action bar + hotbar) + documentary cuts.
- Automation: tool scores candidate segments across all replays; owner picks; tool generates cameras only for picked segments.
- Implementation: Python external tool `fbdirector` (venv + numpy) at ~/dev/flashback-director. Modules: replay, extract, world (heightmaps, 2.5D visibility), classify, score, camera, editor_state, assemble, cli (`fbd scan|build|assemble`).
- Assembly: ffmpeg rough cut mp4; owner adds captions/narration/music in CapCut (owner is an editing beginner).

## Key rules
- Modes per tick: DIORAMA (overworld/end, sky-exposed, visible from >=1 of 8 yaws, no GUI open), FIRST_PERSON otherwise, CUT on >30 blocks/tick or dimension change. 3 s hysteresis; switch points snap to lowest-speed tick within ±1 s.
- Camera: pitch 50, distance 20/25/35-50 by speed, FOV 50, Gaussian sigma 0.75 s horizontal, 1.5 s vertical, 3-block lead room, re-angle cut every ~30 s, keyframes every 5 ticks SMOOTH.
- Render batches because replayVisuals is global per replay: diorama batch (tilt on, HUD/nametags off), first-person batch (tilt off, hotbar/action bar on, spectate).
- Scenes written as `[fbd] D01 ...`, `[fbd] F01 ...`; only `[fbd]` scenes are replaced; editor state backed up first; write only while replay is closed.

## Milestones
M0 spikes (heightmap from 26.3 chunk packets, editor-state format incl. scenes, POV decode, entity types, spectate export) -> M1 diorama-only 2-3 min segment render -> M2 modes + scenes + assemble -> M3 scan all 44 -> M4 doc cuts (base timelapse, arrival crane-up, mob POV, crisis slow-mo).
