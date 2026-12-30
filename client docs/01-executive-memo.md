# Executive Memo: Cash Outlook at Nov 29, 2026

Dec 30, 2026 · Kamil Kolacek

**To:** Chief Financial Officer, Northwind Cloud, Inc.
**From:** Kamil Kolacek
**Re:** Cash outlook to Feb 27, 2027, last week's shortfall against forecast, and decisions needed

*Illustrative memo. Northwind Cloud, Inc., its customers, vendors and every figure below come from the synthetic sample data in this repository. It is written as of the Nov 29, 2026 forecast. Nothing here is investment, lending or treasury advice.*

Northwind starts the 13 weeks with $56.0M of cash and is forecast to end them on Feb 27, 2027 with $69.4M, up $13.4M. The low point is $55.6M on Dec 1, two days in, which leaves $20.6M above the $35.0M internal floor and $25.6M above the $30.0M liquidity covenant. No week is flagged, and none of the six scenarios needs a draw on the $40.0M revolver. Last week cash closed $3.0M below forecast, almost all of it one whale customer's payment that has not arrived yet. The forecast does not call for financing; it calls for collections work on a handful of large invoices.

## The 13 weeks

| Week ending | Receipts | Disbursements | Net flow | Closing cash |
| --- | --- | --- | --- | --- |
| Dec 5, 2026 | $8.1M | -$2.8M | $5.3M | $61.3M |
| Dec 12 | $9.5M | -$3.3M | $6.2M | $67.5M |
| Dec 19 | $3.2M | -$5.9M | -$2.7M | $64.8M |
| Dec 26 | $4.4M | -$5.0M | -$0.6M | $64.2M |
| Jan 2, 2027 | $5.0M | -$7.0M | -$2.0M | $62.2M |
| Jan 9 | $4.5M | -$4.3M | $0.3M | $62.4M |
| Jan 16 | $4.5M | -$3.2M | $1.2M | $63.7M |
| Jan 23 | $3.5M | -$3.5M | -$0.0M | $63.6M |
| Jan 30 | $5.0M | -$4.4M | $0.6M | $64.2M |
| Feb 6 | $3.8M | -$5.5M | -$1.7M | $62.6M |
| Feb 13 | $6.6M | -$3.6M | $3.0M | $65.5M |
| Feb 20 | $7.0M | -$5.5M | $1.5M | $67.1M |
| Feb 27 | $8.0M | -$5.7M | $2.4M | $69.4M |
| **13 weeks** | **$73.1M** | **-$59.7M** | **$13.4M** | |

- **December front-loads the cash.** Receipts of $17.6M in the first two weeks, $16.9M of them on invoices already issued, lift cash to $67.5M by Dec 12.
- **Year-end is the heaviest stretch.** The week to Jan 2 pays the quarterly term-loan principal of $1.5M and interest of $0.9M on top of payroll, and is the largest outflow week at $7.0M.
- **January holds flat.** Cash stays between $62.2M and $64.2M. Cloud hosting is billed at 2.98 times its usual monthly rate in January, following last year's pattern, and those bills are paid in February at $1.5M to $1.8M a week.
- **February renewals rebuild cash.** Renewal and installment billing lifts receipts to $6.6M to $8.0M a week in the last three weeks.

## Where the cash comes from and goes

| Receipts | 13 weeks | Disbursements | 13 weeks |
| --- | --- | --- | --- |
| Open invoices (existing AR) | $39.6M | Payroll, net | -$18.6M |
| Renewals | $18.4M | Cloud hosting | -$11.9M |
| Contracted installments | $14.2M | Payroll taxes and benefits | -$11.2M |
| New bookings (weighted pipeline) | $0.5M | Marketing programs | -$3.6M |
| Interest income | $0.5M | Software vendors | -$3.0M |
| | | Other vendors | -$2.5M |
| | | Rent and facilities | -$1.7M |
| | | Capex, commissions, income taxes, debt, bank fees | -$7.1M |

Customer collections are 99% of receipts, more than half of them on invoices already issued. Payroll with its taxes and benefits is half of all disbursements, and cloud hosting a fifth.

## Last week: forecast against actual, Nov 22 to 28

Cash closed at $56.0M against the $59.0M forecast a week earlier: a -$3.0M variance, of which -$4.9M is timing (late but still coming) and $1.9M is permanent and favorable. Collections were -$2.9M short; disbursements were within $0.1M.

| Driver | Forecast | Actual | Variance | Class | What it means |
| --- | --- | --- | --- | --- | --- |
| C00001 (whale) | $5,885K | $0K | -$5,885K | Timing | Largest single item; still expected |
| C00005 (whale) | $0K | $4,037K | $4,037K | Permanent | Invoice 101 days past due paid in full; the forecast had counted only half of it |
| C01020 | $478K | $0K | -$478K | Timing | Still expected |
| C00027 | $279K | $0K | -$279K | Timing | Still expected |
| Payroll, net | -$3,393K | -$3,442K | -$49K | Permanent | Run rate about $0.3M higher over the coming months, now in the forecast |

"Permanent" means cash no longer expected at all when both forecasts run to May 29, 2027: the revised forecast holds $77.0M at that date against $75.1M before.

## Scenarios

| Scenario | Ending cash | Low point | Above floor at low point |
| --- | --- | --- | --- |
| Base | $69.4M | $55.6M, Dec 1 | $20.6M |
| Downside: renewals slip, largest whale 60 days late | $67.8M | $52.3M, Jan 1 | $17.3M |
| Severe: all whales 60 days late, 15% churn, collections 10 days slower | $53.5M | $45.7M, Jan 8 | $10.7M |
| Churn shock on upcoming renewals | $66.6M | $55.6M, Dec 1 | $20.6M |
| Upside: top 5 deals close 30 days early, collections 5 days faster | $71.5M | $56.0M, Nov 29 | $21.0M |
| Hiring freeze from week 3 | $70.2M | $55.6M, Dec 1 | $20.6M |

No case needs a revolver draw. The severe case is the one to watch: it costs $15.9M of ending cash and its low point falls in early January, when outflows peak.

## Data findings to act on

The data check on the Nov 1 dataset passed every tie-out (receipts, vendor payments, payroll and commissions each tie to the bank to the cent) and raised three warnings.

- **Duplicate vendor payment.** One bill was paid twice in October. *AP: recover it by refund or offset.*
- **Stale receivables.** At Nov 1, 4 undisputed invoices worth $4,566,000 were more than 60 days past due, and 10 customers held $4,724,026 well outside their usual payment timing. C00005's $4,037,049 invoice was in both figures and has since been paid in full, so the remainder is mostly smaller customers, including one that has stopped paying. *Collections: rerun the check on current data and escalate what is left.*
- **Concentration.** At Nov 1 the top 5 customers held 67% of overdue receivables. *Treasury: keep whale payment dates on the weekly agenda.*

## Decisions needed

1. **C00001.** Have Collections confirm a committed payment date for the $5,885K this week. It is timing today; if it slips 60 days, the downside case applies.
2. **Financing.** Confirm that no revolver draw is needed this quarter. The base low point is $20.6M above the floor and the severe case $10.7M above it.
3. **The duplicate payment.** Have AP recover it and confirm how it got through the payment run.
4. **Receivables reserve.** Ask the Controller to assess a reserve for the customer that has stopped paying and for any invoice still outside its pattern after the data check is rerun.
5. **Cadence.** Approve a weekly run, with the Treasurer reading the memo and the review before it reaches you.

## How this was produced

The open-source cash forecast agent rebuilt the 13 weeks from invoices, contracts, renewals, pipeline, payroll calendars, vendor bills and the debt, tax and capex schedules. Python did every calculation. Every figure here comes from the agent's run as of Nov 29, 2026 (`summary.json`, `weekly.csv`, `variance.json`, `scenarios.json`, `validation.json`), which matches the saved sample in `docs/examples/sample_run/`. Nothing was sent to a bank, a customer or a lender.
