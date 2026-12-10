---
name: Disable Morningstar
description: Turn off Morningstar's always-on commentary by removing it from your harness instructions/config. The skill files stay installed; you can re-enable with /enable-morningstar.
---

# Disable Morningstar

When the user runs this skill, remove Morningstar from the always-on configuration of the detected harness. Do not delete the installed skill files unless the user explicitly asks. Perform the edits; do not just describe them.

## 1. Detect harness and scope

Ask which harness(es) and scope (global vs. project) if not obvious. Supported: OpenCode, Claude Code, Codex, Cursor.

## 2. OpenCode

1. Config file: `~/.config/opencode/opencode.jsonc` (global) or project config.
2. Remove the morningstar path from the `"instructions"` array. If the array becomes empty, you may remove the key.
3. Optionally delete the instruction file (`~/.config/opencode/morningstar.md` or project `.opencode/morningstar.md`) — ask the user first; default to keeping it.
4. Preserve all other settings.

## 3. Claude Code

Remove the `## Morningstar` section (from that heading up to the next `## ` heading or EOF) from `~/.claude/CLAUDE.md` (global) or `<project>/CLAUDE.md` (project). Preserve everything else.

## 4. Codex

Remove the Morningstar instruction block from `~/.codex/instructions.md` or project `AGENTS.md`. If a marker comment was used, remove between markers.

## 5. Cursor

Delete `.cursor/rules/morningstar.mdc` (ask first if it contains user edits).

## 6. Wrap up

- Tell the user to reload (OpenCode: `/reload`).
- Confirm Morningstar is now silent by default; it can still be invoked manually as `@morningstar` if the skill is installed.
- Offer `/enable-morningstar` to turn it back on.

## Idempotency

If Morningstar is not configured, say so and do nothing.
