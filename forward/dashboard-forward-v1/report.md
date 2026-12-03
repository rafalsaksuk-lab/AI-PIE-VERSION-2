# USD dashboard forward paper comparison

Simulation only. Session 2026-12-03; observed 2026-12-03T23:09:50Z. Completed sessions: 20/20. Status: paused_after_review.

| Strategy | Value USD | Profit USD | Max drawdown | Trades | Costs USD |
|---|---:|---:|---:|---:|---:|
| original_sma50 | 986.48 | -13.52 | 1.78% | 10 | 1.23 |
| buy_and_hold | 1058.74 | 58.74 | 22.63% | 8 | 1.00 |

Fills: strategy bought 0.4722962363 COHR at $264.40 and 0.6796849905 PLTR at $183.725, from targets committed December 2 before today's open. Each buy cost $0.124875. No benchmark fills. No pending actions: experiment paused at checkpoint, without liquidation.

## 20-session review

Strategy return -1.35%; benchmark +5.87%; strategy lagged by 7.23 percentage points while maximum drawdown was 1.78% versus 22.63%. Initial USD1000 included in drawdown. The strategy's cash exposure reduced participation in market moves. This short portfolio-specific sample, including one missed signal session (December 1), does not establish an edge. No rule tuning. GBP experiment continues.

Closing SMA calculations are retained for audit only. COHR above SMA50; PLTR below SMA50. No December 4 execution is queued because the experiment is paused.

All eight symbols: 74 calendar-matching SIP daily bars, latest 50 complete closes used. Prior OHLC unchanged; no reported corporate actions over lookback; raw adjustment basis retained. No new data failures. December 1 signal was not backfilled.
