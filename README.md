# 💸 cost-guard

> Budget enforcement and real-time cost alerts for [OpenClaw](https://github.com/openclaw/openclaw).

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![OpenClaw](https://img.shields.io/badge/openclaw-%E2%89%A52026.1.26-orange)](https://github.com/openclaw/openclaw)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

Plug it in and OpenClaw stops surprising you with the bill. Cost Guard listens to model usage events, tracks daily and monthly spend in real time, and blocks responses once the budget is reached.

## What it does

- **Tracks spend per model and per provider** — listens to `model.usage` diagnostic events.
- **Two budget envelopes** — daily and monthly limits in USD.
- **Soft warning** — at a configurable threshold, a budget warning is injected into the agent context so the model can self-throttle.
- **Hard stop** — when budget is exceeded, agent responses are cancelled before they go out.
- **Per-provider overrides** — override daily/monthly limits for individual providers.
- **`/cost` command** — show current spend and budget status from any channel.

## Install

```bash
# In your OpenClaw plugins directory
npm install miloudbelarebia/openclaw-cost-guard
```

Then enable it in your OpenClaw config:

```jsonc
{
  "plugins": {
    "cost-guard": {
      "dailyBudgetUsd": 5,
      "monthlyBudgetUsd": 50,
      "warningThreshold": 0.8,
      "hardStop": true
    }
  }
}
```

## Configuration

| Key | Type | Default | Description |
|---|---|---|---|
| `dailyBudgetUsd` | number | — | Maximum daily API spend in USD. |
| `monthlyBudgetUsd` | number | — | Maximum monthly API spend in USD. |
| `warningThreshold` | number (0–1) | `0.8` | Fraction of budget at which a warning is injected. |
| `hardStop` | boolean | `true` | Block responses once the budget is exceeded. |
| `providerLimits` | object | — | Per-provider `{ dailyUsd, monthlyUsd }` overrides. |

## Commands

```
/cost          → show current spend, today and this month
/cost reset    → prune old tracker entries
```

## How it works

```
        model.usage event
                │
                ▼
       ┌─────────────────┐
       │  Cost Tracker   │  accumulates daily & monthly spend
       └────────┬────────┘
                │
                ▼
   ┌────────────────────────────┐
   │  before_agent_start hook   │  injects warning when ≥ threshold
   │  message_sending hook      │  cancels responses when exceeded
   │  /cost command             │  reports current status
   └────────────────────────────┘
```

## License

MIT — see [LICENSE](LICENSE).

Built by [Miloud Belarebia](https://2pidata.fr) · part of the [2PiData](https://2pidata.fr) toolkit.
