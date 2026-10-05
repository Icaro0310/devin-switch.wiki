# devin-switch

Switch between Devin configuration profiles — hooks, MCP servers, models — as atomic presets.

## Why it exists

Corporate machine vs personal machine vs experimentation need different Devin configs. Switch swaps the whole profile instead of hand-editing settings each time.

## Install

```bash
pipx install devin-switch
```

Requires Python 3.10+ unless noted. Linux, Personal Windows and Corporate Windows are supported; see the repo's platform READMEs for differences.

## Core commands

| Command | What it does |
|---|---|
| `devin-switch list` | list available profiles |
| `devin-switch <profile>` | apply a profile |

## What it touches

**Writes:** Devin configuration (hooks/MCP/model presets).
**Reads:** profile definitions.

## Limitations

- Applying a profile edits real Devin config — snapshot settings if unsure.

---
*Unofficial community project. Not affiliated with Cognition AI. Part of the [devin-* ecosystem](https://github.com/Icaro0310/awesome-devin).*
