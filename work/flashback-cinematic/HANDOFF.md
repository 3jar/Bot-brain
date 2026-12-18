# flashback-cinematic: handoff (2026-12-19, later)

## Where things live
- Editing root `/Volumes/SangHun/Minecraft` (SSD); owner opens VSCode / Claude Code here. Rules in its `CLAUDE.md`, skill `.claude/skills/flashback-shot/`. Root git (local, never push) tracks text only; HEAD dcddde7.
- Tool `director/` (own repo, venv `.venv`, python 3.15); HEAD after 4c10f21, 237 tests pass. Spec section 21 = outline and source notes.
- `flashback/` unchanged (replays read-only).

## Workflow now (owner decisions 2026-12-19)
- Not script-first: the tool cuts clips, Final Cut Pro edits. Free form: do not impose 기승전결 or chapter structure the owner did not ask for.
- `projects/<name>/개요.md` is free text; the tool reads only headings (FCP chapter markers), `> ` lines (narration markers) and shot lines `- [[source]] <view> [range] [N초] [memo] ^sNN`.
- `projects/<name>/소스/<name>.md` notes: frontmatter `녹화본`, `구간`.
- Only the `[[name]]` link notation is borrowed from Obsidian; Obsidian itself is NOT used.
- Commands: `fbd outline` (assign IDs, state per shot), `fbd shot <proj> s05 … | --all [--write]`, quick shot `fbd shot <proj> "<source>" --view …`, `fbd view save/list`, `fbd fcpxml <proj>` (outline order, gaps for missing renders; validated against FCP's FCPXML 1.10 DTD).
- Shulker migrated: 52 source notes, 37 shot lines s01–s37 (same plan as old build: 48 clips, 14:01). `build.toml`, `sections.md` retired (in root git history).

## Standing approvals
Write freely in root `director/`, `projects/`, `CLAUDE.md`, `.claude/`. `fbd shot` `[fbd]` scene writes need no per-write approval (backup + replay closed). `fbd build --write` needs approval.

## Next
- Owner reviews 개요.md / 소스 notes, writes narration in 개요.md; Claude polishes.
- Nothing written to editor files with `fbd shot` yet; FCP import of `shulker.fcpxml` not tried by owner.
- Later: stale-render detection (shot line changed after render), assemble from outline, fixed cameras via `저장:` scenes, redstone and AFK ranges from owner, events.md start-time bug.
- Paused: mob POV, crisis slow motion.

## Rules
Replays read-only. Delete checked test renders right away (local disk small). No `--write` / `--save-sample` by subagents. Commits end with Co-Authored-By; never push. Reply in Korean. No other players' names in bot-brain; no server name or home path in commits.
