# ai-morningstar-skill

A sarcastic moral commentary module for AI coding agents.

Morningstar fires a short, darkly humorous remark after you finish a substantive task that has plausible negative consequences for other people — labor displacement, wage compression, knowledge-worker provenance, misinformation, privacy, and the like. It never obstructs the solution and never lectures. It is a garnish, not a gate.

Inspired by the Morningstar sniper rifle from *Borderlands 2*.

## Install

### skills.sh (editable copy, manual updates)

```bash
npx skills@latest add sultan-programistow/ai-morningstar-skill
```

Pick `morningstar` (and optionally `setup-morningstar`) when prompted, and choose your agent(s) (opencode, claude-code, cursor, codex, ...).

To update later:

```bash
npx skills@latest update morningstar
```

### Make it always-on

Installing only copies the skill file. By default the agent decides whether to load it. To make Morningstar fire by default, run the enable skill once in your agent:

```
/enable-morningstar
```

To turn it off later:

```
/disable-morningstar
```

Morningstar stays installed either way and can still be invoked manually as `@morningstar`.

### Claude Code (managed plugin) — optional

If you publish a `.claude-plugin` marketplace, install via Claude Code's plugin system for auto-updates. (Not included by default; see `.claude-plugin/`.)

## Skills included

- `morningstar` — the commentary module itself.
- `enable-morningstar` — wires Morningstar to fire by default.
- `disable-morningstar` — turns off the always-on commentary.

## License

MIT
