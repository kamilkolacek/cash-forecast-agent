# Human-in-the-Loop Policy: Cash Forecast Agent

## Purpose

This document says where a person must review or approve work in Cash Forecast Agent, and what the agent must never do on its own.

## Scope

The forecast engine, scenario runner, independent reviewer and CFO memo writer.

## Decision authority

| Decision | Agent alone? | Human required |
|---|---|---|
| Run the 13-week forecast and variance analysis | Yes | Finance reviews |
| Run scenarios from plain-English what-ifs | Yes | Finance reviews inputs |
| Write the CFO memo | Yes, hook-checked | CFO or treasurer reads before sharing |
| Change forecast assumptions | No | Treasurer / FP&A lead |
| Act on the forecast (draw on credit, move cash) | No | CFO |

## What the agent must never do autonomously

1. State a figure that does not match the engine output (the memo hook blocks this).
2. Move cash or draw on a facility based on a forecast.
3. Change assumptions or configuration silently.
4. Circulate the memo without human review.

## Human review checkpoints

- [ ] Before the memo leaves the repo
- [ ] Before scenario results are quoted
- [ ] After any assumption or config change

## Data note

All data in this repo is synthetic. Before pointing this agent at real data, review `SECURITY.md` or `PRIVACY.md` where present, and confirm who owns approval for each decision above.

## Review

Review this policy whenever the agent gains a new capability, connects to an external system, or is scheduled to run unattended.
