# Client docs

Six pieces for taking the cash forecast agent to a client, a CFO or a board. Each comes as a PDF to send; the memos and the guide also have a Markdown copy that reads on GitHub, and the two decks come as editable PowerPoint in Arial.

| # | Document | For | Files |
| --- | --- | --- | --- |
| 1 | Executive memo | A CFO: the 13-week cash outlook from Nov 29, 2026, last week's variance, scenarios, data findings and the decisions needed | [Markdown](01-executive-memo.md) · [PDF](01-executive-memo.pdf) |
| 2 | Controls and risk memo | The Treasurer, Controller and internal audit: where the agent sits, control matrix, segregation of duties, data handling, model risk, AI risks, gaps to close before a pilot | [Markdown](02-controls-and-risk-memo.md) · [PDF](02-controls-and-risk-memo.pdf) |
| 3 | Board presentation, 9 slides | A board: summary, outlook, sources and uses, variance, scenarios, data checks, accuracy and decisions | [PowerPoint](03-board-presentation.pptx) · [PDF](03-board-presentation.pdf) |
| 4 | Cash forecast dashboard, 2 pages | A one-glance view: headline figures, daily cash against floor and covenant, weekly flows, sources and uses, variance drivers, scenarios, data checks and accuracy | [PDF](04-cash-forecast-dashboard.pdf) |
| 5 | Client pitch deck, 11 slides | A first meeting with a prospective client: problem, what the agent does, sample results, accuracy, controls, gaps fixed first, a 4-week pilot and pass marks | [PowerPoint](05-client-pitch-deck.pptx) · [PDF](05-client-pitch-deck.pdf) |
| 6 | Overview and instructions | The treasury team that runs it each week: inputs, commands, outputs, thresholds, how to review and limits | [Markdown](06-overview-and-instructions.md) · [PDF](06-overview-and-instructions.pdf) |

Documents 1, 3 and 4 are written as if for the fictional Northwind Cloud, Inc., as of the Nov 29, 2026 forecast. Every figure comes from a fresh run of the agent's own code on its own synthetic data: `make data`, then `scripts/run_weekly.py --simulate-week 4` for the Nov 29 run and `scripts/run_backtest.py` for accuracy. That run matches the saved sample in [`docs/examples/sample_run/`](../docs/examples/sample_run/) file for file, apart from the run ID. The sample memo, facts sheet and workbook there remain the agent's own outputs; the [narrated video](../media/) walks through the same run.

## Differences worked around

- **Data warnings are dated Nov 1.** The Nov 29 run reports the data check on the Nov 1 dataset. C00005's $4,037,049 invoice is counted in both the 4 stale invoices ($4,566,000) and the 10 customers outside their pattern ($4,724,026), yet the same run's variance shows it paid in full in the week to Nov 28. These documents give both figures as at Nov 1 and say the invoice has since been paid. The saved sample memo's risk section does not.
- **Cloud hosting variance class.** The saved sample memo calls the payroll and cloud hosting run-rate changes permanent. The engine classes payroll as permanent and cloud hosting as timing (-$285K permanent and +$285K timing, no variance in the week). These documents follow the engine.
- **Whale lateness.** The main README says the planted whale pays 75 days late. In the sample, C00005's invoice was due Aug 14, 2026 and paid Nov 23, 2026, 101 days after due; 75 days is the generator's minimum. These documents use 101.
- **Backtest rounding.** The backtest's printed tables show weeks 1 to 4 closing cash error as 4.6% and the live weeks 5 to 13 figure as 2.8%; its target line and saved summary give 0.0455 and 0.0285. These documents round the saved summary the way the target line does: 4.5% and 2.9%.

## Checks run

- Tests: 54 of the 58 non-eval tests pass. The other 4 could not run in the build environment: three need Streamlit and one needs pyarrow in a subprocess, neither of which was installed. pyarrow was also missing for the run itself, so DataFrames were stored through a pickle shim under the same `.parquet` names; the numbers are unaffected. The agent evals need an API key and were not run.
- The saved sample memo passes `scripts/check_memo.py` against the fresh run.
- The independent reviewer and the memo-writing steps are Claude Code steps and were not run; the sample run has no saved `review.md`.
- The decks were checked as rendered by LibreOffice, not in PowerPoint.

Names, dates and targets in [brackets] in the controls memo, the board deck's decision dates and the pitch deck are placeholders to fill in per client.

Nothing here is investment, lending or treasury advice. The company, its customers, vendors and figures are made up, and no firm has reviewed or endorsed these documents.
