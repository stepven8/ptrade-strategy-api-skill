# PTRade Strategy API Skill for Codex

This repository contains a Codex skill for PTRade/PTrade quantitative strategy development.

The skill guides Codex to use the bundled PTRade API reference when writing, reviewing, debugging, or porting Python strategies. It covers lifecycle functions, `g` and `context` state, scheduled tasks, market data, orders, portfolio objects, status dictionaries, and backtest-vs-live API differences.

## Install

Run this command on a machine with Codex installed:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo stepven8/ptrade-strategy-api-skill \
  --path skills/ptrade-strategy-api
```

Restart Codex after installation so the new skill is loaded.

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

