# Appendix D - Fast agent checklist

<!-- Generated file: one part of the BacktestLoop engine manual. -->

Before running any generated strategy, answer all of these internally:

1. Which engine am I targeting - and is VectorBT genuinely unable to express this if I chose Backtrader?
2. Is the file in the platform authoring shape (`def signals(data, params)` / `class Strategy(bt.Strategy)` named `Strategy`), with complete imports, correct auto-detection markers, and ZERO platform-owned code (no data loading, no Cerebro/feeds, no fees, no `vbt.Portfolio.*` in the signals path, no hardcoded symbols/timeframes/dates)?
3. Which calculation profile applies: engine-native or BacktestLoop parity?
4. Does every referenced class/function/enum exist in the pinned-version registries (Appendix A/B) - and nothing from vectorbt-pro?
5. Are all input and output names exact?
6. Are the formula, smoothing, seed, warm-up, and NaN rules explicit?
7. What information is available when each signal is formed?
8. At what price and on what bar does each order fill - open(t+1) in both engines (next-open convention)?
9. Are current-bar extrema accidentally used in a breakout threshold?
10. Are long, short, exit, and reversal rules explicit - with the runner's edge-trigger/exit-precedence semantics ([D-05](manual-d-vectorbt.md#d-05)) accounted for in vbt?
11. Are size units and direction explicit (negative size for vbt shorts), is the vbt return the 3-tuple with a size series (a bare 2-tuple = 1 unit per trade), and is the account size an explicit `strategy_params` value rather than an assumed `params["initial_cash"]`? (Fees/slippage/margin are platform-owned.)
12. Do multi-asset and multi-timeframe inputs have aligned indexes and known availability (reindex/ffill in vbt; `len(htf)` gate in Backtrader)?
13. Does the strategy survive no-signal, all-NaN, insufficient-history, and margin-rejected-order cases?
14. Have the platform gates run: syntax check, code review against the user's rules, test run, execution output read, equity/drawdown curves inspected, plausibility check?
15. Is every repair based on the execution-output evidence rather than guessing, touching only the failing layer?

If any answer is "unknown," the strategy is not ready for execution.
