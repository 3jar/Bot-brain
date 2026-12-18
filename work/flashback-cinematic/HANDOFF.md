# flashback-cinematic: handoff (2026-12-19)

## Where things live now (moved 2026-12-19, owner approved)
- Editing root: `/Volumes/SangHun/Minecraft` (external SSD). Owner opens VSCode / Claude Code here from now on. Its `CLAUDE.md` holds the rules; skill `.claude/skills/flashback-shot/`.
- Root git repo (local only, never push): tracks text only (CLAUDE.md, skills, `projects/*/{build.toml,sections.md,views.toml,script*.md}`). HEAD 61d6692.
- Tool: `director/` (own git repo, moved from `~/dev/flashback-director`, which is deleted). venv `director/.venv` (python 3.15). HEAD 20a5e82, 227 tests pass. Spec: `director/docs/superpowers/specs/2026-12-16-flashback-director-design.md` (section 20 = root, shot, views, fcpxml).
- Projects: `projects/shulker/` (build.toml: 8 chapters, 48 clips, 14:01 preview; sections.md: 기/승/전/결 sections with uniform HH:MM:SS ranges). Renders and rough cut land here, on the SSD.
- `flashback/` unchanged (replays read-only, editor_states).

## New this session
- `fbd shot <project> <section ID> --view <view> [--start --end --seconds --tag] [--write [--wait]]`: one section (or `--replay` + times) as one view; scenes named `[fbd] <ID>.<view> ...`, same name replaced, other views kept. Built-in views 자동/디오라마/1인칭/크레인/타임랩스 (English names too).
- `fbd view save <project> <replay>`: reads scenes named `저장: <name>` (or `save: <name>`) from the editor file (read only) into `views.toml` as fixed cameras (earliest camera keyframe; FOV default 90 = owner's game FOV). `fbd view list`.
- `fbd fcpxml <build dir>`: order.json + renders -> `<build>.fcpxml` (FCPXML 1.10, chapter markers, notes as markers, gaps for missing renders). Validated against the DTD in the installed Final Cut Pro (Creator Studio). order.json now has `notes`.

## Standing approvals (owner "ㄱㄱ", 2026-12-19)
- Write freely in the root's `director/`, `projects/`, `CLAUDE.md`, `.claude/`.
- `fbd shot` `[fbd]` scene writes need no per-write approval (backup + replay closed). `fbd build --write` still needs approval naming the replays.

## Next
- Owner tries `fbd shot` via the skill; nothing written to editor files yet with it.
- Owner writes the narration script by section; Claude polishes the draft.
- Later: fixed cameras for the stronghold portal room and a farm-wide view (via `저장:` scenes), redstone scene (base, first person) and AFK/results ranges from owner, events.md start-time bug, delete scratchpad npy dumps.
- Paused: mob POV, crisis slow motion.

## Rules
Replays read-only. Delete checked test renders right away (local disk ~6.6 GB free). No `--write` / `--save-sample` by subagents. Commits end with the Co-Authored-By line; never push. Reply to owner in Korean. No other players' names in bot-brain; no server name or home path in commits.
