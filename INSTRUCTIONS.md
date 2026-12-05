# Instructions: Cash Forecast Agent

## Prerequisites

- Python 3.11+
- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- `make`
- Git

All data in this repo is synthetic. No real company or personal data is needed.

## Setup and run

```bash
git clone https://github.com/kamilkolacek/cash-forecast-agent.git
cd cash-forecast-agent
make setup   # virtual env, dependencies, pre-commit
make demo    # data, forecast, later run, backtest, dashboard
```

The dashboard opens at http://localhost:8501. Then open the folder in Claude Code and run `/forecast`. Other targets: `make data`, `make forecast`, `make weekly`, `make backtest`, `make eval`, `make test`.


## Troubleshooting

- Read `README.md` for the architecture and sample outputs, and `CLAUDE.md` for the rules Claude Code follows in this repo.
- Read `HUMAN_IN_THE_LOOP.md` before connecting this agent to real data or external systems.

## License

MIT. See `LICENSE`.
