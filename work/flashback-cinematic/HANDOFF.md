# flashback-cinematic handoff — 2026-12-16

State: research done (work/flashback-cinematic/RESEARCH.md). Replay parser prototype at ~/dev/flashback-director/tools/fb_track.py (not a git repo yet). Nothing written to the owner's SSD.

Next step: owner picks a direction. Default: Phase 0 test exports by owner (first-person spectate 1 min; Track Entity HEAD baseline), then Phase 1 Python director writing CAMERA keyframes into editor_states/<uuid>.json for a 2-3 min surface segment.

Before writing keyframes: have the owner add one camera keyframe in Flashback, close the replay, and read the saved JSON to confirm the format. Write editor state only while the replay is closed, and back up an existing file first.

Open questions: owner's preferred mix of first-person vs third-person; target length and resolution/fps of exports (Mac render time).
