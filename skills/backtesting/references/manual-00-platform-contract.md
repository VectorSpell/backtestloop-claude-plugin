# BacktestLoop Backtrader & VectorBT Strategy Implementation Manual

<!-- Generated file: one part of the BacktestLoop engine manual. -->

## Document info

- Document `BTL-BT-VBT-AGENT-MANUAL`, version 1.1.0-btl (adapted for the BacktestLoop platform runner), researched 2026-07-10.
- Audience: The BacktestLoop strategy agent (writes strategy files executed by the platform runner).
- Engine backtrader, 1.9.78 build 123, the cloudQuant fork that the platform ships.
- Engine vectorbt, open-source vectorbt as shipped in the platform runtime (NEVER vectorbt-pro).
- Normative profile: `BTL_CANONICAL_V1`.

> **Purpose:** This is a normative implementation manual for the BacktestLoop AI agent that writes Python strategy files for Backtrader and VectorBT. It is not a general trading tutorial and it is not permission to guess APIs. The agent MUST resolve every indicator, output, order behavior, and timing assumption through this manual or runtime evidence before generating code.

The words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are requirements. A generated strategy is not complete merely because it imports. It must also respect the requested indicator convention, use realizable information, and model execution consistently.

## The BacktestLoop platform contract (READ FIRST - overrides anything below)

This manual was adapted from a standalone-script edition. In BacktestLoop the agent does **not** write standalone scripts - it writes **one strategy file** that the platform runner loads and executes. Wherever a later section of this manual shows data loading, engine wiring, cost configuration, or a "runner", that work is **platform-owned** and MUST NOT appear in strategy code. The division of responsibility:

**The platform (never the strategy) owns:**

- **Market data.** BacktestLoop's external market-data system loads all bars (equity, futures, crypto, forex) and passes them into the engine. The strategy NEVER fetches, reads from disk, or constructs data feeds - no `yfinance`, no CSV/zip readers, no `bt.feeds.PandasData(...)`, no vendor APIs, no network access. Data arrives already validated (sorted unique DatetimeIndex; lowercase `open/high/low/close/volume`).
- **Symbols, timeframes, and date ranges.** These are **job parameters**, set outside the code. The strategy operates generically on the injected feeds and MUST NOT hardcode tickers, timeframes, file paths, or dates.
- **Engine wiring.** Cerebro construction, feed attachment, `cerebro.run()`, and (in the VectorBT path) portfolio construction are done by the runner.
- **Costs and realism.** Commission, slippage, contract multipliers, margin, and affordability checks come from the platform's per-asset-class **broker fee models**. The strategy MUST NOT call `setcommission`/`set_slippage` or pass `fees=`/`slippage=` (except inside the VectorBT `build_portfolio` escape hatch, where the author explicitly takes over).
- **Starting cash, analyzers, metrics, and result extraction.** Sharpe/CAGR/drawdown/trade lists are computed by the platform with canonical formulas shared across both engines.

**The strategy file owns:**

- All **imports** (nothing is pre-imported - `import vectorbt as vbt`, `import pandas as pd`, `import numpy as np`, `import backtrader as bt` as needed; a missing import passes the syntax check and kills the paid run at runtime).
- Indicator computation, signal logic, position sizing, and order logic - expressed through one of the two authoring interfaces below.

**The two authoring interfaces (pick exactly one per file; never mix engines in one file):**

1. **VectorBT - preferred default.** A module-level `def signals(data, params)` returning `(entries, exits)` or `(entries, exits, size)`. `data` is a `dict[str, pd.DataFrame]`: `data["primary"]` is the primary feed; every additional source is available under its `SYMBOL_TIMEFRAME` alias (e.g. `data["NVDA_1h"]`, `data["SPY_1d"]`). The runner wraps the returned signals with broker fees, realism rules, and portfolio simulation. The advanced escape hatch `def build_portfolio(data, broker_config, params)` returns a fully-constructed `vbt.Portfolio` and transfers fee/sizing/slippage responsibility to the author - use sparingly. See [D-05](manual-d-vectorbt.md#d-05) for the full contract and runner semantics.
2. **Backtrader - fallback for genuinely event-driven logic.** A class **named exactly `Strategy`** inheriting `bt.Strategy`, implementing `__init__`/`next` (plus `notify_order` etc. as needed). Feeds are injected by the platform and accessed via `self.data`/`self.datas` or by name via `self.getdatabyname("SYMBOL_TIMEFRAME")`. See [C-03](manual-c-backtrader.md#c-03).

**Engine auto-detection markers.** The platform routes the file by substring: Backtrader needs one of `import backtrader` / `from backtrader` / `class Strategy(bt.Strategy)`; VectorBT needs one of `import vectorbt` / `from vectorbt` / `vbt.` / `def signals(`. A file containing both `import backtrader` and `import vectorbt` falls back to Backtrader - never mix.

**Version reality.** Backtrader is the cloudQuant fork that the platform ships, version 1.9.78 build 123 (its version string joins the two with a dot) - the exact-symbol tables in this manual (Appendix A) were introspected against that version and are authoritative. VectorBT is the **open-source** package; vectorbt-**pro** APIs (the `PF` portfolio alias, `wtype=`, `sim_*` arguments) do not exist here and have failed real paid runs. The OSS EMA spelling is `vbt.MA.run(close, window=n, ewm=True)` - `wtype="exponential"` raises `TypeError`. When unsure of an OSS indicator signature, plain pandas (`close.rolling(n).mean()`, `close.ewm(span=n, adjust=False).mean()`) always works and is just as fast under the hood.

## How the coding agent must use this manual

1. Parse the strategy request into the manifest in [A-02](manual-a-operating-contract.md#a-02) (internally, as your plan - do not dump YAML into strategy files).
2. Select exactly one engine - VectorBT by default, Backtrader only for genuinely path-dependent order logic (see [A-04](manual-a-operating-contract.md#a-04)).
3. Resolve every indicator using the indicator support tables. Never construct a class name from English.
4. Select a calculation profile: `BTL_CANONICAL_V1` or `ENGINE_NATIVE`.
5. Define the signal timestamp and execution timestamp before writing entry logic ([B-02](manual-b-data-math-timing.md#b-02)).
6. Write the strategy file in the platform authoring shape - no data loading, no engine wiring, no cost configuration.
7. Verify with the platform tools: syntax check, then run, then read the execution output ([G-01](manual-g-verification-repair.md#g-01)).
8. Repair only the failing layer. Do not randomly rewrite a valid strategy when the failure is environmental.
