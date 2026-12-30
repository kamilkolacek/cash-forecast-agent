# Controls and Risk Memo: Cash Forecast Agent

Dec 30, 2026 · Kamil Kolacek

**To:** [Client Name] Treasurer, Controller and Internal Audit
**From:** Kamil Kolacek
**Re:** Control design of the 13-week cash forecast agent ahead of a pilot

*This memo assesses control design only, on synthetic sample data for the fictional Northwind Cloud, Inc. It is not an audit opinion, a model validation or treasury advice.*

The cash forecast agent is a preparer's tool for treasury. It rebuilds a 13-week direct-method forecast from source records, splits last week's variance into timing and permanent, runs scenarios and drafts a CFO memo. It reads files and writes files; it cannot move cash, draw on a facility, contact a customer or change its own assumptions. Python does every calculation, the forecast does not run on data that fails a tie-out, and a hook blocks any memo figure that is not in the run's output. The main residual risks are a memo figure that exists in the run but is used in the wrong context, assumption changes that are logged but not approved inside the tool, no recorded sign-off on the memo, an accuracy record that rests on one synthetic company, and run data that is sent to an AI model in the steps Claude performs.

## Where the agent sits in the weekly cycle

| Step | Who | What happens | Stops the cycle if |
| --- | --- | --- | --- |
| 1. Data check | Python, run by the `data-validator` subagent | 17 schema checks; customer receipts, vendor payments, payroll and commissions tied to the bank; daily bank roll-forward; receivables arithmetic; data-quality warnings | Any ERROR check fails. No forecast is written |
| 2. Forecast | Python | Every receipt and payment forecast from its source, rolled forward daily for 91 days; weeks 1 and 2 shown daily | Not a stop |
| 3. Variance | Python | Last week's forecast against actuals by customer and category, split into timing and permanent through 13 weeks past the horizon | Not a stop; the split identities are tested |
| 4. Scenarios | Python | Six named scenarios from `config/scenarios.yaml`, plus any plain-English what-if Claude translates into a shock | Not a stop |
| 5. Independent review | Claude Code, `forecast-reviewer` subagent | Checks integrity, history, concentration, assumptions and warnings; writes `review.md` with HIGH, MEDIUM and LOW findings and a verdict | Not a stop; the verdict goes to the Treasurer |
| 6. Memo | Claude Code | Writes `memo.md` from `facts.md`, addressing every HIGH finding | The hook finds a `$` or `%` figure not in the run |
| 7. Review and send | Treasurer, then CFO | Reads the memo and review, checks flags and the audit record, decides on any action | Outside the agent |

## Control matrix

| Objective | Risk | Control in the agent | Control the client adds | Evidence |
| --- | --- | --- | --- | --- |
| Complete and accurate inputs | The forecast runs on an extract that does not tie to the bank | Receipts, vendor payments, payroll and commissions tie to bank transactions; the bank roll-forward must close every day; any ERROR stops the run | Treasury confirms the extracts are the period's final ones | `validation.json` |
| Source data unchanged | Someone edits a raw file to make a tie-out pass | Claude Code is denied writes to `data/raw/`; the rules say regenerate, never patch; each run fingerprints the data | Raw extracts land in a folder only the data owner can write | `.claude/settings.json`, `audit.json` |
| Correct arithmetic | A formula or method error | All figures from tested Python; tests cover roll-forward, receipts, disbursements, scenarios, the variance identities and the workbook formulas | Run the tests on every code change before it reaches `main` | `make test`, CI |
| No invented figures | Claude writes a number that is not in the run | A hook checks every `$` and `%` in `memo.md` on each write and blocks untraceable ones; `check_memo.py` repeats the check | None needed | Hook output, `check_memo.py` |
| Figures used in context | A real number is quoted for the wrong line | Independent reviewer subagent; agent evals check the right drivers and classifications | Treasurer reads the memo against `facts.md` | `review.md`, eval results |
| Assumptions current and approved | A churn rate, run rate or threshold changes silently | Learned assumptions saved with every run; config hashes and an uncommitted-change flag in the audit record; the rules forbid silent changes | Treasurer or FP&A lead approves changes to `config/` through a reviewed pull request | `assumptions.json`, `audit.json` |
| Liquidity risk surfaced | A week below the floor or covenant goes unnoticed | Every week's minimum daily balance tested against the $35.0M floor and the $30.0M covenant; each scenario reports headroom and a suggested revolver draw | A floor flag goes to the CFO the same day; a covenant flag is escalated at once | `summary.json` flags, `scenarios.json` |
| Variance explained honestly | A late payment is called a loss, or the reverse | Timing and permanent computed, not judged; timing plus permanent equals the variance for every driver | Collections confirms the large timing items | `variance.json`, `variance_drivers.csv` |
| Model still accurate | The forecast drifts and nobody measures it | Walk-forward backtest over 33 past cutoffs against a naive baseline, with targets in config | Monthly backtest review; investigate the worst component if a target is missed | Backtest `summary.json` |
| No unauthorized action | A forecast triggers a draw or a payment | Files only: no bank, lender, ERP or email connection; the human-in-the-loop policy bars moving cash or drawing a facility | Financing decisions stay with the CFO | `HUMAN_IN_THE_LOOP.md` |
| Reproducible runs | A figure cannot be traced back to the code and data that made it | Each run records the code commit, config and data fingerprints, timings and artifact hashes | Keep each distributed run's folder with the memo | `audit.json` |

## Segregation of duties

| Role | Does | Must not |
| --- | --- | --- |
| Treasury analyst (preparer) | Loads the extracts, runs `/forecast`, works the data warnings, drafts the memo with the agent | Change `config/` in the same cycle, or send the memo unreviewed |
| Treasurer (reviewer) | Reads `review.md` and the memo, checks flags and the audit record, approves distribution | Prepare the same cycle's run |
| FP&A lead or Treasurer | Approves changes to thresholds, scenarios and assumptions | Approve a change they wrote |
| Collections and AP | Act on late invoices, behavior breaks and duplicate payments the run raises | Edit the raw extracts to clear a warning |
| CFO | Decides on financing, revolver draws and cash moves | Delegate a financing decision to the agent |
| Code owner | Merges code and config changes after tests and review | Run the weekly cycle on unmerged code |

## Data handling

| Step | Where it runs | What leaves the machine |
| --- | --- | --- |
| Data generation, checks, forecast, variance, scenarios, backtest, workbook, facts sheet | Locally in Python; no network calls | Nothing |
| Dashboard | Streamlit on the same machine, `localhost:8501` | Nothing |
| Validator, reviewer, scenario translation, memo (Claude Code) | Claude Code session on the same machine | The run artifacts Claude reads: customer IDs and amounts, vendor categories, balances, assumptions and the facts sheet. Sent to Anthropic's model under the client's Claude account terms |
| Agent evals | GitHub Actions, nightly or on demand, with an API key | Synthetic data only; on client data, run evals only on a sanitized copy |

Claude Code is denied reading `.env` and running `curl` or `wget`. Bank balances, customer receivables and payroll totals are confidential. Before real extracts go through the Claude steps, the client should confirm its AI policy allows it, keep the repository private, and keep client data out of version control.

## Audit trail

| Recorded today | File |
| --- | --- |
| Every data check, pass or fail, with the tie-out amounts | `validation.json` |
| Headline cash, low point, floor, covenant and flags | `summary.json` |
| Every forecast cash item with its date, category, source type, source ID and basis | `lines.parquet` |
| Weekly and daily views, the Excel workbook, and the learned assumptions | `weekly.csv`, `cash_forecast_<date>.xlsx`, `assumptions.json` |
| Variance by driver with timing, permanent, class and forecast basis | `variance.json`, `variance_drivers.csv` |
| Each scenario's shocks, ending and low-point cash, headroom and suggested draw | `scenarios.json`, `scenarios_weekly.csv` |
| The reviewer's findings and verdict, and the memo | `review.md`, `memo.md` |
| Code, config, data and artifact fingerprints | `audit.json` |

## Model risk and accuracy

| Measure | Engine | Naive baseline | Target |
| --- | --- | --- | --- |
| Closing cash error (WAPE), weeks 1 to 4, 33 past cutoffs | 4.5% | 8.8% | 10% or less |
| Closing cash error (WAPE), weeks 5 to 13, 33 past cutoffs | 6.0% | 20.2% | 20% or less |
| Cumulative customer receipts, weeks 5 to 13 | 6.6% | 87.4% | Reported only |
| Weekly customer receipts, weeks 1 to 4 | 35.7% | 99.7% | Reported only |
| Live Nov 1 forecast against 13 weeks of held-back actuals, closing cash, weeks 1 to 4 | 5.8% | 2.2% | Reported only |
| The same, weeks 5 to 13 | 2.9% | 14.1% | Reported only |

The backtest passes both targets. Two cautions. On the one live window the naive baseline beat the engine on closing cash in weeks 1 to 4, though the engine was far better in weeks 5 to 13; one window proves little, which is why the pilot scores the client's own weeks. And the backtest rebuilds past pipeline from deals that actually closed, which slightly flatters new bookings, only $0.5M of the current 13 weeks.

## Notes on the sample

The Nov 29 run's data warnings come from the check on the Nov 1 dataset. C00005's $4,037,049 invoice is in both the $4,566,000 of stale invoices and the $4,724,026 outside normal pattern, yet it was paid in full in the week to Nov 28, so the saved sample memo overstates what is still open. The folder README lists this and three smaller differences between the repository's text and the run.

## AI-specific risks

| Risk | How it could happen | Mitigation in the design | Residual risk |
| --- | --- | --- | --- |
| Invented or misquoted figure | Claude writes a number from memory or rounds it | The hook blocks any `$` or `%` not in the run, at the precision written | A real number in the wrong context; the reviewer and the Treasurer catch it |
| Wrong what-if | A plain-English question becomes the wrong shock | The shock is saved as a named scenario with its inputs, and the HITL policy has Finance review the inputs | Low, if the Treasurer reads the saved inputs before quoting the result |
| Misleading narrative | The memo tells a smoother story than the numbers | Classification of timing and permanent comes from the engine; the reviewer must reflect every warning | Tone and emphasis still need a human read |
| Instructions hidden in data | A customer name or memo field carries text meant to steer Claude | Claude cannot change data or code, send anything or act on cash; its only writes are under `outputs/` | Low |

## Gaps and remediation

| Gap | Status | Control now | Next step | Needed by |
| --- | --- | --- | --- | --- |
| No recorded sign-off on the memo | Open | A checklist in the human-in-the-loop policy | Add a reviewer name and date to the memo and audit record, and refuse distribution without them | Pilot |
| The sample run has no saved review | Open | `review.md` is produced only when Claude runs `/forecast` | Keep `review.md` with every distributed run and in the sample folder | Pilot |
| Assumption changes are logged, not approved, inside the tool | Open | Config hashes and an uncommitted-change flag in `audit.json` | Protect `config/` with a required reviewer on pull requests | Pilot |
| Data warnings are dated to the dataset, not the run | Open | Checks run on the extract as loaded | Show the check date on the facts sheet; on live data, load fresh extracts each week | Pilot |
| One covenant modeled | Open | Minimum liquidity only | Add the client's other covenants, such as leverage or fixed-charge cover, if they bind in 13 weeks | Pilot |
| Spot FX for GBP and CAD flows | Open | Current rates applied | Add an FX scenario if non-USD flows are material | Production |
| `SECURITY.md` referenced but absent | Open | The human-in-the-loop policy and repository rules | Write a security note covering data location, access and retention | Pilot |
| Files only, no bank or ERP connection | By design for the pilot | Exports loaded by Treasury | Read-only connectors once the method is trusted | Production |
| Accuracy shown only on synthetic data | Open | Backtest on the sample company | Blind backtest on the client's last 12 months of bank data | Pilot |
