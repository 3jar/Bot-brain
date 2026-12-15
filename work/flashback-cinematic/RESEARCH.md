# flashback-cinematic — research (2026-12-16)

Goal (owner): turn Flashback replays (external SSD /Volumes/SangHun/minecraft/flashback, symlinked from profile `flashback/`) into a survival video that looks like real gameplay, rendered offline because the Mac cannot screen-record while playing. Owner's idea: post-processed smart third-person follow camera.

## Environment facts
- Flashback 0.50.0 for MC 26.3, Fabric. 44 replays, 3.3 GB. Largest ~1 h (72130 ticks).
- Recording config: `recordFirstPerson: true`, `localPlayerUpdatesPerSecond: 60` -> accurate_player_position action carries 4 samples/tick (x,y,z,yaw,pitch).
- Replays contain `pov_changes_optional` actions (Flashback 0.50 POV state: open screen chat/container/death, mouse x/y, container items, carried item, selected slot, xp, health, food, saturation). So first-person playback can show GUI + cursor + HUD.
- Editor state per replay: `flashback/editor_states/<replay metadata uuid>.json`. Flashback saves on close, so write it only while the replay is closed.

## Replay format (verified by parser)
- `cN.flashback`: int magic 0xD780E884, varint n + n action identifiers, int snapshotSize + snapshot, then repeated [varint actionId, int size, payload].
- next_tick: empty. accurate_player_position: varint entityId, varint n, n x (f64 x,y,z, f32 yaw,pitch). move_entities: varint levelCount, per level: resourceKey string, varint count, per entity: varint id, f64 x,y,z, f32 yaw,pitch,headYaw, bool onGround.
- Parser: ~/dev/flashback-director/tools/fb_track.py (CSV out), fb_count.py (action histogram). 1 h replay parses in 5.5 s. Tick counts match metadata exactly.
- Gotcha: `r.p += r.i32()` in Python evaluates r.p before the read advances it; split into two statements.

## Keyframe JSON (from bytecode/source)
- keyframeTracks[]: {keyframeType: "CAMERA" | "TRACK_ENTITY" | ..., keyframesByTick: {"<tick>": keyframe}, enabled, customName, customColour}.
- camera keyframe: {position: [x,y,z], yaw, pitch, roll, type: "camera", interpolation_type: SMOOTH|LINEAR|EASE_IN|EASE_OUT|EASE_IN_OUT|HOLD|HERMITE}.
- Verify by adding one keyframe in Flashback and reading the saved JSON before generating.

## Native Track Entity keyframe (0.32+)
- target UUID, body part HEAD/BODY/ROOT, yaw/pitch offset, positionOffset, viewOffset, roll. HEAD rotates the offset with head yaw/pitch = rigid F5. No damping, no collision. ROOT = fixed world offset, no rotation.

## Measured on 2026-12-16T02_52_56 (1 h)
- Head yaw speed: p99 420 deg/s, max 1470 deg/s (rigid F5 would whip the camera). Gaussian non-causal smoothing of yaw: sigma 10 ticks -> p99 116, max 170; sigma 20 -> p99 70, max 112.
- Y histogram: ~35% of tracked ticks in y 48-79, ~25% at y 176-207 -> camera collision is required (caves/mountains/interiors).
- Teleport-like jumps (max 152 m/s) -> need hard-cut detection.

## Existing tools
- CineWolf AutoDirector (Modrinth, MPL-2.0, Fabric/NeoForge, MC 26.3 listed, needs Flashback 0.41.1 per page): 14 shot generators incl. Follow/Chase, montage presets, writes native camera/FOV keyframes. Montage-oriented, not long-form follow. Worth a quick test.
- FlashPlus: tracking export to Blender. Flashback Turbo: faster export (NVENC/QSV; Mac relevance unclear). Replay FPS: Replay Mod only, old.

## Proposed design
1. First-person is native: spectate the recorded player; test export 1 min to confirm hand/HUD/GUI.
2. Director (non-causal, knows the future): smoothed yaw from blend of look yaw and travel heading, dead zone, look-ahead 0.5-1 s, distance by speed/context, hard cuts on teleports/dimension changes, switch to first-person when inventory open or space is tight.
3. Collision options: (a) breadcrumb camera on the player's own past path (space the player occupied was air) — no world data needed; (b) Fabric addon raycasting in the loaded replay world (exact); (c) parse chunk caches externally (hard: needs 26.3 block-state registry).
4. Output: CAMERA keyframes every 2-5 ticks into editor_states JSON (Python), or an addon that writes keyframes via Flashback editor API.

## Plan
- Phase 0 test exports (first-person, Track Entity HEAD baseline, CineWolf). Phase 1 Python director without collision on a 2-3 min surface segment. Phase 2 collision (breadcrumb then addon). Phase 3 auto shot selection from events/markers.
