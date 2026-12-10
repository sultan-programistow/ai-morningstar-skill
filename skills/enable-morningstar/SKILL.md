---
name: Enable Morningstar
description: Make Morningstar fire automatically after completed tasks (always-on) by wiring it into your harness instructions/config. Run once per machine or project.
---

# Enable Morningstar

When the user runs this skill, configure Morningstar to be always-on in the detected harness. Do not just describe steps — perform the edits.

## 1. Detect harness

Ask the user which harness(es) to configure and at which scope (global vs. project), if not obvious from context. Supported: OpenCode, Claude Code, Codex, Cursor. You may configure more than one.

## 2. OpenCode

1. Locate the Morningstar instruction body. It is the body (without frontmatter) of the sibling skill `morningstar/SKILL.md` in the same skills directory; if unavailable, use the text from this skill's references. If neither is available, ask the user to paste it.
2. Write it to:
   - Global: `~/.config/opencode/morningstar.md`
   - Project: `<project>/.opencode/morningstar.md`
3. Merge into config (`~/.config/opencode/opencode.jsonc` or `<project>/.opencode/opencode.jsonc` / `<project>/opencode.jsonc`):
   - Ensure `"instructions"` exists as an array.
   - Add the path to the morningstar file if not already present.
   - Preserve all other settings and comments where possible (use JSONC).
4. Confirm the resulting config snippet to the user.

## 3. Claude Code

Append a `## Morningstar` section to `~/.claude/CLAUDE.md` (global) or `<project>/CLAUDE.md` (project), containing the instruction body. Skip if already present (idempotent). Preserve existing content.

## 4. Codex

Append the instruction body to `~/.codex/instructions.md` (global) or project `AGENTS.md`, if not already present.

## 5. Cursor

Create `.cursor/rules/morningstar.mdc` with:

```mdc
---
description: Morningstar sarcastic moral commentary
globs:
alwaysApply: true
---

<instruction body>
```

## 6. Wrap up

- Tell the user to reload/restart the harness if needed (OpenCode applies config live; use `/reload`).
- Remind them that Morningstar is a garnish: it will stay silent when there are no plausible human consequences.
- Offer to test by completing a small task.

## Idempotency

Before writing, check for an existing Morningstar marker (e.g. `# Morningstar` or `morningstar.md` in instructions). Do not duplicate.
