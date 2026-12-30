# Overview and Instructions: Cash Forecast Agent

Dec 30, 2026 · Kamil Kolacek

*For the treasury team that runs the forecast each week. Every example uses the synthetic sample data for the fictional Northwind Cloud, Inc.*

## What it is

A Claude Code agent that produces a 13-week direct-method cash forecast every week, explains last week's variance, tests scenarios and drafts the CFO memo.

| Part | What it does | Who or what does it |
| --- | --- | --- |
| Data check | Ties receipts, vendor payments, payroll and commissions to the bank, checks the daily bank roll-forward, flags data-quality issues | Python, through the `data-validator` subagent |
| Forecast engine | Forecasts every receipt and payment from its source and rolls cash forward daily for 91 days | Python |
| Variance | Compares last week's forecast with actuals and splits the gap into timing and permanent | Python |
| Scenarios | Applies named shocks, or a plain-English what-if, and reports cash against the floor, covenant and revolver | Python; Claude translates the what-if |
| Independent review | Checks the run against history and its own assumptions before the memo is written | Claude Code, `forecast-reviewer` subagent |
| CFO memo | Writes the memo from the facts sheet; a hook blocks any figure not in the run | Claude Code |
| Dashboard | Eight pages, including drill-down to source lines and what-if sliders | Streamlit, local |

The agent only reads source extracts and writes to `outputs/`. It never moves cash, draws on the revolver or contacts a customer.

## Who does what each week

| Role | Task |
| --- | --- |
| Treasury analyst | Loads the week's extracts, runs `/forecast`, works the data warnings |
| Treasurer | Reads the review and memo, checks flags and the audit record, approves sending |
| FP&A lead | Approves any change to thresholds, scenarios or assumptions |
| Collections and AP | Follow up late invoices, customers outside their pattern and duplicate payments |
| CFO | Reads the memo and decides on financing |

## When to run it

Monday morning, once the prior week's bank activity has posted. The full cycle takes 3 to 6 minutes. During the week, use `/scenario` for what-ifs and `/variance` when cash lands off forecast. Once a month, run `/backtest` and review the thresholds and scenarios with the CFO.

## What to prepare

Seventeen tables, one file each, as at the forecast date. The sample generator shows the layout; `docs/data_dictionary.md` lists every column.

| Group | Tables | Source system |
| --- | --- | --- |
| Customers and revenue | customers, contracts, pipeline, monthly ARR | CRM and billing |
| Receivables | invoices, receipts | Billing and ERP |
| Payables | vendors, AP bills, AP payments | ERP |
| People | payroll, commissions | Payroll provider |
| Treasury | bank transactions, bank balances, debt schedule, FX rates | Bank portal, treasury records |
| Other | capex plan, tax calendar | FP&A, tax |

Before running, check three things: the opening bank balance matches the bank portal, the extracts cover the full prior week, and nothing in the raw folder was edited by hand.

## How to run it

```bash
# 1. Get the code and install (Python 3.11 or later)
git clone https://github.com/kamilkolacek/cash-forecast-agent.git
cd cash-forecast-agent
make setup        # virtual environment, dependencies, pre-commit
make test         # unit and integration tests

# 2. Data and the deterministic weekly cycle
make data                                         # synthetic dataset
make weekly                                       # forecast at the data's date
.venv/bin/python scripts/run_weekly.py --simulate-week 4   # the run 4 weeks later
make backtest                                     # accuracy report
make dashboard                                    # http://localhost:8501
```

Then open the folder in Claude Code for the full cycle:

| Command | Purpose |
| --- | --- |
| `/forecast` | Validate, run the engine, review, write the memo |
| `/variance` | Last week's forecast against actuals, timing and permanent |
| `/scenario <what-if>` | A named scenario or a plain-English question |
| `/cash-memo` | Rewrite the memo for the latest run |
| `/validate` | Tie-outs and data findings as action items |
| `/backtest` | Accuracy report |

## What comes out

Each run writes a folder under `outputs/runs/<run_id>/`.

| Output | For |
| --- | --- |
| `memo.md` | The CFO |
| `cash_forecast_<date>.xlsx` | Finance users: summary, 13 weeks, daily, variance, scenarios, assumptions; totals are live formulas |
| `facts.md` | The pre-formatted figures the memo may cite |
| `review.md` | The independent reviewer's findings and verdict |
| `summary.json`, `weekly.csv`, `daily_detail.csv`, `lines.parquet` | Headline figures, weekly and daily views, every forecast line with its source |
| `variance.json`, `scenarios.json`, `validation.json`, `assumptions.json` | Variance drivers, scenario results, data checks, learned assumptions |
| `audit.json` | Code commit, config and data fingerprints, artifact hashes |

## What it found in the sample

| Finding | Sample result |
| --- | --- |
| 13-week outlook | $56.0M at Nov 29, 2026 to $69.4M at Feb 27, 2027 |
| Low point | $55.6M on Dec 1, $20.6M above the $35.0M floor and $25.6M above the $30.0M covenant |
| Last week's variance | -$3.0M: -$4.9M timing, $1.9M permanent |
| Largest driver | C00001, a whale, $5,885K expected and not received; timing |
| Recovered whale payment | C00005 paid $4,037K, 101 days after due; half had been counted, so $2,019K is a permanent gain |
| Severe downside | Ends at $53.5M, low point $45.7M, still $10.7M above the floor; no revolver draw |
| Data warnings | One duplicate vendor payment; stale and out-of-pattern receivables; top 5 customers hold 67% of overdue receivables |
| Accuracy | Closing cash error 4.5% in weeks 1 to 4 and 6.0% in weeks 5 to 13 over 33 past forecasts |

## Thresholds

Thresholds live in `config/forecast.yaml` and `config/company.yaml`; scenarios in `config/scenarios.yaml`. Change them by pull request, with the FP&A lead's approval.

| Setting | Sample value | Used for |
| --- | --- | --- |
| Internal floor | $35.0M minimum daily cash | Week flags, scenario headroom, suggested draw |
| Covenant minimum liquidity | $30.0M | Week flags, scenario headroom |
| Revolver | $40.0M limit, undrawn | Liquidity at the low point |
| Behavior break | Over 2 standard deviations plus 7 days past a customer's normal timing | 50% collected at cutoff plus 30 days |
| Disputed invoice | Flagged in the invoice file | 80% collected at cutoff plus 45 days |
| Accuracy targets | Closing cash error 10% or less in weeks 1 to 4, 20% or less in weeks 5 to 13 | Backtest pass or fail |

## How to review

1. **Validation passed.** `/forecast` stops if any tie-out fails. Fix the extract at its source and rerun; never patch the raw files.
2. **Read the reviewer's verdict.** The last line of `review.md`. Every HIGH finding must be answered in the memo.
3. **Check the memo traces.** Run `python scripts/check_memo.py`; it should say every figure traces.
4. **Check flags.** Any floor flag goes to the CFO the same day; a covenant flag is escalated at once.
5. **Check the audit record.** If `uncommitted_code_or_config_changes` is true in `audit.json`, rerun from a clean `main` before sending.
6. **Challenge the big items.** Confirm the largest timing items with Collections; read the saved inputs of any what-if before quoting it.
7. **Sign it.** Record who reviewed the memo and when before it goes to the CFO.

## Setting it up for a new client

- Map the 17 tables to the client's billing, ERP, payroll and bank exports, and keep the files out of version control.
- Set the floor, covenant, revolver and debt terms in `config/` from the credit agreement and treasury policy.
- Replace the sample scenarios with the client's real risks: its largest customers, renewal calendar, planned hires and one-off payments.
- Run a blind backtest on the client's past 12 months before trusting a live forecast.
- Make the repository private and confirm the AI policy allows run data in the Claude steps.

## Limits

- **Sample accuracy is not client accuracy.** The backtest is on one synthetic company; the live Nov 1 window shows the naive baseline closer on closing cash in weeks 1 to 4.
- **Weekly receipts are lumpy.** A few large annual invoices dominate single weeks; weekly receipts error is about 36% even when cumulative receipts are within 6.6% by weeks 5 to 13.
- **The traceability check proves presence, not context.** A real number in the wrong sentence passes it; the reviewer and the Treasurer catch that.
- **One covenant and spot FX.** Only minimum liquidity is tested, and GBP and CAD flows use current rates.
- **Not a decision system.** It recommends no draw, payment or reserve on its own; every action goes to a person.
