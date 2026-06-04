# PTRade Strategy API Skill for Codex

This repository contains a Codex skill for PTRade/PTrade quantitative strategy development.

The skill guides Codex to use the bundled PTRade API reference when writing, reviewing, debugging, or porting Python strategies. It covers lifecycle functions, `g` and `context` state, scheduled tasks, market data, orders, portfolio objects, status dictionaries, and backtest-vs-live API differences.

## Install

Prerequisites:

- Codex is already installed.
- Python 3 is available from your terminal.

### macOS / Linux

Run this command in Terminal:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo stepven8/ptrade-strategy-api-skill \
  --path skills/ptrade-strategy-api
```

### Windows

Run this command in PowerShell:

```powershell
python "$env:USERPROFILE\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo stepven8/ptrade-strategy-api-skill `
  --path skills/ptrade-strategy-api
```

If `python` is not recognized on Windows, try `py` instead:

```powershell
py "$env:USERPROFILE\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo stepven8/ptrade-strategy-api-skill `
  --path skills/ptrade-strategy-api
```

Restart Codex after installation so the new skill is loaded.

The installed skill should appear at:

- macOS / Linux: `~/.codex/skills/ptrade-strategy-api`
- Windows: `%USERPROFILE%\.codex\skills\ptrade-strategy-api`

## Use

After restarting Codex, invoke the skill by name:

```text
$ptrade-strategy-api
```

Example prompt:

```text
Use $ptrade-strategy-api to write a PTRade strategy that rebalances a stock pool every trading day at 09:35.
```

## Contents

- `skills/ptrade-strategy-api/SKILL.md`: Skill instructions and usage workflow.
- `skills/ptrade-strategy-api/references/ptrade_api_full.md`: Local PTRade API reference used by the skill.
- `skills/ptrade-strategy-api/agents/openai.yaml`: Codex display metadata.
