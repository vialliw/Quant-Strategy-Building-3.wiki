# Version A — First End-to-End Sanity Run

## Why we ran it

Version A was a small test to check that the research tools could work together on real historical prices. It was not proof that a strategy is ready for trading.

## What we tested

- One idea: buying a stock after a recent fall, hoping for a bounce.
- Similar past situations were found using three measurements: five-day return, distance from the 20-day low, and short-term RSI.
- 30 large US stocks and 60 signal days at the start of 2023.
- An expanding history starting in 2017, rather than a fixed five-year training window.
- A simulated $100,000 account, with position and risk limits.
- A 3% profit target, a 5% stop-loss, and a maximum eight-trading-day holding period.

## Reported results

These are provisional diagnostic results, not validated investment performance.

| Measure | Reported result |
|---|---|
| Candidate signals | 100 |
| Filled trades | 57 |
| Final account value | $102,925 |
| Account return | +2.9% |
| Winning trades | 43.9% |
| Profit factor | 1.50 |
| Largest account fall from a previous peak | 14.3% |

## Did it pass?

**No.** Stage 1 recorded only one independent market event, below the required ten. Trades close together in time cannot all be treated as separate evidence.

Average trade return was reported as +0.66%, compared with +0.95% for buying without the matching rule. Beating that comparison is not a pass requirement. The comparison needs correction because the baseline covered more dates and rejected trade rows need to be removed from validation.

Matching, trade simulation, portfolio simulation, Stage 1 and ledger recording ran. Stages 2 and 3 were not run. No strategy was approved for live trading.

## Problems found

- Repeated searches and cache reads made the run slow. These were reduced, but more speed work is needed.
- Some opening gaps caused position-limit checks to stop the run. These trades are now rejected with a recorded reason.
- Missing cost columns caused a validation crash. The crash is fixed, but separate cost reporting still needs work: missing costs currently appear as zero cost impact.
- Portfolio ranking used the default blend instead of the strategy's EV-only setting.
- The account calendar continued beyond the signal window. Return, drawdown and Sharpe need checking before they can be relied on.

## What comes next

Correct the accounting and comparison inputs, check the results again, then freeze the training windows and parameters before more research. The final test period starting in October 2025 remains reserved. The other four strategy ideas have not been established by this run.

## Local result files

These files remain in the local project; they were not uploaded with the documentation.

- `reports/h1_sanity_candidates.parquet`: candidate signals
- `reports/h1_sanity_trades.parquet`: trade records
- `data/quant.duckdb`, `experiments` table: recorded verdict
- `src/h1_sanity.py`: sanity-run script
