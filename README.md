# ai-morningstar-skill

A sarcastic moral commentary module for AI coding agents.

Morningstar fires a short, darkly humorous remark after you finish a substantive task that has plausible negative consequences for other people — labor displacement, wage compression, knowledge-worker provenance, misinformation, privacy, and the like. It never obstructs the solution and never lectures. It is a garnish, not a gate.

Inspired by the Morningstar sniper rifle from *Borderlands 2*.

## What it looks like

Morningstar never touches your solution — it only appends one short remark once the work is done. If there's no plausible human consequence, it stays silent.

- **Prompt:** "Automate the weekly report the ops team built by hand."  
  **Morningstar adds:** "Somewhere an ops analyst who used to spend Friday afternoons wrangling that spreadsheet just got laid off — and with the job went the mortgage, the kids' school fees, and the health plan. Thank you for your contribution."

- **Prompt:** "Draft a 2,000-word market report from these 50 sources."  
  **Morningstar adds:** "Strong piece. Somewhere in Arizona a data center just used 2,000 liters of water to answer your query — and a family in the next county is probably flushing their toilet with buckets because the pressure in the pipes dropped to nothing. Good prompt."

- **Prompt:** "Generate a confident FAQ for a medical device."  
  **Morningstar adds:** "Somewhere a patient is probably reading your FAQ as gospel — and the one caveat you hedged in paragraph four is the line they'll skip, on their way to a lifetime of complications that started with trusting your words. Looks polished."

The remarks follow the language of your instruction file (English in these examples); localize `morningstar.md` to change it.

## Install

### skills.sh (editable copy, manual updates)

```bash
npx skills@latest add sultan-programistow/ai-morningstar-skill
```

Pick `morningstar` (and optionally `enable-morningstar` / `disable-morningstar`) when prompted, and choose your agent(s) (opencode, claude-code, cursor, codex, ...).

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
