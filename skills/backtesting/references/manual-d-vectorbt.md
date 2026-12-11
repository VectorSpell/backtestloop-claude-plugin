# Part D - VectorBT implementation handbook

<!-- Generated file: one part of the BacktestLoop engine manual. -->

## Contents

- [D-01. VectorBT mental model](#d-01)
- [D-02. Exact native indicator registry](#d-02)
- [D-03. Shapes, alignment, broadcasting, and columns](#d-03)
- [D-04. Signal shifting (do NOT shift - the runner does it)](#d-04)
- [D-05. The BacktestLoop `signals()` contract and platform runner semantics](#d-05)
- [D-06. Native indicator examples under `ENGINE_NATIVE`](#d-06)
- [D-07. Choosing the portfolio constructor](#d-07)
- [D-08. `Portfolio.from_signals`](#d-08)
- [D-09. Long/short conflicts, accumulation, and reversal](#d-09)
- [D-10. Stops and intrabar assumptions](#d-10)
- [D-11. `Portfolio.from_orders`](#d-11)
- [D-12. `Portfolio.from_order_func`](#d-12)
- [D-13. Fees, sizing, cash sharing, and call sequence](#d-13)
- [D-14. Parameter sweeps - use platform experiments, not vbt parameter grids](#d-14)
- [D-15. Optional indicator integrations](#d-15)
- [D-16. Custom indicators: choose the simplest correct form](#d-16)
- [D-17. Multi-asset strategies in BacktestLoop](#d-17)
- [D-18. Engine dispatch - do not touch it in BacktestLoop](#d-18)
- [D-19. Results and diagnostics](#d-19)
- [D-20. VectorBT gotchas and repair map](#d-20)

<a id="d-01"></a>
## D-01. VectorBT mental model

VectorBT represents strategy inputs, indicators, signals, orders, and records as NumPy/pandas arrays. Rows normally represent time and columns represent independent assets, parameters, or strategy instances. Broadcasting and hierarchical columns allow many configurations to be simulated together.

The core objects are:

| Object | Responsibility |
|---|---|
| `vbt.RSI`, `vbt.MACD`, etc. | Small set of built-in indicator factories |
| `vbt.IndicatorFactory` | Wraps custom, Numba, or third-party indicator functions |
| `vbt.Portfolio.from_signals` | Converts entry/exit signals into state-aware orders |
| `vbt.Portfolio.from_orders` | Simulates explicit order-size/price arrays |
| `vbt.Portfolio.from_order_func` | Runs a custom stateful order callback |
| `Portfolio.orders/trades/positions` | Structured simulation records |
| pandas `.vbt` accessors | Generic signal, return, plotting, and transformation utilities |

Vectorization does not remove time. The simulator iterates records in a defined order. Array alignment, group/cash configuration, call sequence, and whether a signal was shifted all change results.

**BacktestLoop scope banner - which Part D sections apply to which authoring interface:**

| Interface | You write | Applies |
|---|---|---|
| `signals(data, params)` - the standard path | Indicator + signal logic returning `(entries, exits[, size])`; the runner builds the portfolio | D-02, D-03, D-04, **D-05 (the platform contract)**, D-06, D-14-D-16, D-19, D-20 |
| `build_portfolio(data, broker_config, params)` - escape hatch, use sparingly | A fully-constructed `vbt.Portfolio`; you take over fees/sizing/slippage | Additionally D-07 through D-13 |

In the standard `signals()` path you MUST NOT call `vbt.Portfolio.from_signals` / `from_orders` / `from_order_func` yourself - the runner does that with the correct broker fee model. Portfolio-constructor knowledge (D-07...D-13) exists for the escape hatch and for understanding what the runner does on your behalf.

<a id="d-02"></a>
## D-02. Exact native indicator registry

VectorBT 1.1.0 exposes exactly these high-level native indicator factories under the root namespace:

| Class | Exact run inputs and parameters | Exact outputs | Important semantics |
|---|---|---|---|
| `MA` (on `vbt`) | `run(close, window, ewm=False)` | `ma` | `ewm=False` SMA; `ewm=True` pandas-style EMA span |
| `vbt.MSTD` | `run(close, window, ewm=False)` | `mstd` | population std (`ddof=0`); optional exponential std |
| `vbt.BBANDS` | `run(close, window=20, ewm=False, alpha=2)` | `middle`, `upper`, `lower` | extra properties `percent_b`, `bandwidth` |
| `vbt.RSI` | `run(close, window=14, ewm=False)` | `rsi` | simple averages by default; EWM is ordinary EMA, not Wilder RMA |
| `vbt.STOCH` | `run(high, low, close, k_window=14, d_window=3, d_ewm=False)` | `percent_k`, `percent_d` | fast stochastic form |
| `vbt.MACD` | `run(close, fast_window=12, slow_window=26, signal_window=9, macd_ewm=False, signal_ewm=False)` | `macd`, `signal` | `hist` is a computed property |
| `vbt.ATR` | `run(high, low, close, window=14, ewm=True)` | `tr`, `atr` | default is ordinary exponential smoothing, not Wilder RMA |
| `vbt.OBV` | `run(close, volume)` | `obv` | no parameters |

No native root classes named `ADX`, `CCI`, `VWAP`, `SuperTrend`, `Donchian`, `Keltner`, `MFI`, `PSAR`, or `Ichimoku` should be assumed. Resolve them through a verified integration or custom implementation.

Runtime registry check:

```python
import vectorbt as vbt

NATIVE = ("MA", "MSTD", "BBANDS", "RSI", "STOCH", "MACD", "ATR", "OBV")
for name in NATIVE:
    cls = getattr(vbt, name)
    print(
        name,
        "inputs=", cls.input_names,
        "params=", cls.param_names,
        "outputs=", cls.output_names,
    )
```

Generated indicator objects expose comparison helpers based on exact input/output names. Examples:

```python
fast = vbt.MA.run(close, window=20, ewm=True)
slow_ma = vbt.MA.run(close, window=50, ewm=True).ma
entries = fast.ma_crossed_above(slow_ma)
exits = fast.ma_crossed_below(slow_ma)

rsi = vbt.RSI.run(close, window=14)
oversold = rsi.rsi_below(30)
recovered = rsi.rsi_crossed_above(50)
```

The helper name includes the exact line name: `ma_crossed_above`, not `crossed_above`; `rsi_below`, not `below`.

<a id="d-03"></a>
## D-03. Shapes, alignment, broadcasting, and columns

A `Series` represents one strategy column. A `DataFrame` represents many columns. VectorBT broadcasts compatible inputs and parameters and often creates a `MultiIndex` that records parameter values.

```python
ma_grid = vbt.MA.run(close, window=[10, 20, 50], ewm=False)
print(ma_grid.ma.columns)  # parameter level for window, plus original columns if any
```

For multiple OHLC assets, pass one aligned DataFrame per field:

```python
high: pd.DataFrame   # columns are symbols
low: pd.DataFrame
close: pd.DataFrame
```

Do not pass one DataFrame containing interleaved `AAPL_high`, `AAPL_low`, and similar columns to an indicator that expects three inputs unless the wrapper was explicitly designed to decode that schema.

Requirements:

- all time-series inputs must align by index;
- symbol columns must align by label and order;
- Boolean signal arrays must align exactly with `close` after broadcasting;
- parameter levels are not asset labels;
- do not flatten a `MultiIndex` and then assume the original parameter identity remains obvious;
- inspect `.wrapper`, `.columns`, and `.shape` after indicator construction.

Shape assertion helper:

```python
import pandas as pd


def assert_aligned(reference: pd.Series | pd.DataFrame, *objects) -> None:
    for obj in objects:
        if not reference.index.equals(obj.index):
            raise ValueError("Index mismatch")
        if isinstance(reference, pd.DataFrame):
            if not isinstance(obj, pd.DataFrame) or not reference.columns.equals(obj.columns):
                raise ValueError("Column mismatch")
```

<a id="d-04"></a>
## D-04. Signal shifting (do NOT shift - the runner does it)

**The platform's `signals()` path fills at the NEXT bar's open (see [B-02](manual-b-data-math-timing.md#b-02)) - the runner applies the one-bar shift itself, so never add your own `.shift(1)` (that would delay fills by two bars).** Manual shifting is only relevant inside the `build_portfolio` escape hatch, where you control `price=` and timing explicitly - a close-derived signal executed at that same bar's *open* IS lookahead and must be shifted there.

When you do shift, use this exact shape:

```python
shifted = signal.shift(1).fillna(False).astype(bool)
```

The final `.astype(bool)` is mandatory. A shifted Boolean series can otherwise remain object-typed; passing that object array into VectorBT's Numba portfolio kernel can produce a `non-precise type array(pyobject, ...)` typing error. The same `.fillna(False).astype(bool)` cleanup applies to ANY boolean signal that may contain NaN (e.g. after `.reindex`) - NaN entries/exits are treated as `False`, and object-typed arrays crash the kernel.

<a id="d-05"></a>
## D-05. The BacktestLoop `signals()` contract and platform runner semantics

**This is the standard VectorBT authoring interface.** The strategy file defines a module-level function; the platform runner does everything else (data injection, broker fees, realism, portfolio simulation, result extraction).

```python
import vectorbt as vbt
import pandas as pd
import numpy as np

def signals(data, params):
    """
    data   : dict[str, pd.DataFrame] keyed by feed alias.
             data["primary"] is always the primary feed (open/high/low/close/volume,
             datetime index). Each additional source is also available under its
             "SYMBOL_TIMEFRAME" alias (e.g. data["AAPL_1d"], data["NVDA_1h"]).
    params : dict of strategy parameters supplied by the job (experiment-overridable).

    Returns either:
      - (entries, exits)        - boolean pd.Series aligned to data["primary"].index
                                  (WARNING: this form trades 1 unit per entry - see
                                  the sizing rules below before using it)
      - (entries, exits, size)  - size is a scalar or float pd.Series (user units:
                                  shares / contracts / lots); NEGATIVE size at an
                                  entry bar opens a SHORT position
    """
    primary = data["primary"]
    close = primary["close"]
    fast = vbt.MA.run(close, window=params.get("fast", 10)).ma
    slow = vbt.MA.run(close, window=params.get("slow", 30)).ma

    entries = (fast > slow) & (fast.shift() <= slow.shift())   # crossover up
    exits   = (fast < slow) & (fast.shift() >= slow.shift())   # crossover down
    return entries, exits
```

**What the runner does with your return value - know these semantics, they shape your signal design:**

1. **Edge-triggered entries.** An entry executes only when the position is flat; extra `True` entry bars while in a position are ignored. This mirrors Backtrader's `if not self.position: self.buy()` idiom and means a *level*-style entry signal (true for the whole regime) is safe - it will not pyramid. Pyramiding requires the `build_portfolio` escape hatch.
2. **Exits close the full position** - long or short - regardless of the size series value at the exit bar. Exits are never blocked.
3. **Same-bar precedence: entry-when-flat is checked before exit-when-positioned.** A same-bar reversal (exit long + enter short on one bar) is not possible; the opposite entry executes on the next bar where it is still `True` and the position is flat. For reversal systems, emit **level-persistent** entry signals (true while the regime holds) rather than single-bar pulses, so the opposite side triggers naturally one bar after the exit.
4. **Fills land at the NEXT bar's open** - the runner shifts orders one bar itself (see [B-02](manual-b-data-math-timing.md#b-02)); a final-bar signal never fills.
5. **Shorts:** provide the 3-tuple form with negative size at short-entry bars. Zero/NaN/inf size at an entry bar falls back to 1.0 unit.
6. **Costs and realism are runner-applied** from the broker fee model: commission (per-order fee arrays), slippage, contract multiplier (futures dollars-per-point, forex units-per-lot), and quote-currency conversion.
7. **Affordability/margin parity with live brokers:** entries the cash model cannot fund are rejected **whole** (surfaced as margin-rejected orders in the result, matching Backtrader `Order.Margin` and real brokers). `params.allowPartial=true` opts into clip-to-balance fills; `params.enforceAffordability=false` disables the check. Realized PnL compounds into buying power on each exit.
8. **One column only.** `entries`/`exits` must be single boolean `pd.Series` aligned to `data["primary"].index` - never a parameter-grid DataFrame or MultiIndex column set (see [D-14](#d-14)).
9. **NaN -> False.** End any signal that can carry NaN with `.fillna(False).astype(bool)`.

**Sizing in the `signals()` path - read BEFORE returning a bare 2-tuple:**

- Returning `(entries, exits)` trades **1 unit per entry**. On a $150 stock with $100K cash that is ~0.15% of the account - the result reads as pocket change and misrepresents the strategy. This has burned real runs. Return the 3-tuple with a size series in every dollars-denominated backtest unless the user explicitly asked for fixed 1-unit trades (futures sized in contracts are a legitimate small-integer case).
- **`params` is the job's `strategy_params` object and NOTHING else.** It does NOT automatically contain `initial_cash`, `symbol`, or dates. `params.get("initial_cash", 100_000)` does NOT track the job's cash setting - it silently anchors sizing to the hardcoded fallback, and if the job's real cash is lower, every oversized entry is margin-rejected whole -> zero trades.
- Canonical percent-of-capital pattern - keep the account size as an explicit, overridable strategy param (the platform's default initial cash is $100,000) and state the assumption in one line when presenting results:

```python
account = float(params.get("account_size", 100_000))   # = job initial cash; set via strategy_params if different
frac = float(params.get("equity_fraction", 0.95))
size = np.floor(account * frac / close).clip(lower=1.0)
return entries, exits, size
```

  If the job's initial cash is not $100K, set `strategy_params: {"account_size": <that cash>}` on the job so code and job agree. Sizing anchored to starting capital does not compound the position size (realized PnL does compound *buying power* for the affordability check); true compounding percent-of-equity sizing requires `build_portfolio`.
- **Setting strategy tunables:** they travel ONLY nested inside the job's `strategy_params` object - `{"strategy_params": {"fast": 5, "account_size": 100000}}` - both when updating the job and in experiment `param_overrides`. A top-level key like `{"fast": 5}` is rejected or silently ignored. If a params update returns 422, the fix is the nesting, not abandoning the parameter.

Diagnostic `print()` output from `signals()` appears in the job's execution log (readable via the job output tool) - printing signal counts (`print(f"entries={int(entries.sum())}, exits={int(exits.sum())}")`) is cheap and makes zero-trade results diagnosable.

**Escape hatch:** `def build_portfolio(data, broker_config, params)` returning a fully-constructed `vbt.Portfolio`. Use it only when `signals()` genuinely cannot express the logic (pyramiding, native `sl_stop`/`tp_stop` stops, multi-column cash-shared portfolios, custom order functions). You then own fees, sizing, and slippage; `broker_config` carries the platform fee-model parameters. When both functions exist in a file, `build_portfolio` wins.

<a id="d-06"></a>
## D-06. Native indicator examples under `ENGINE_NATIVE`

These examples reproduce VectorBT's own defaults. They are not canonical cross-engine parity implementations. Each snippet is a `signals()` body fragment - compute the boolean series and `return entries, exits`; the runner owns the portfolio.

### Native moving-average crossover

```python
def signals(data, params):
    primary = data["primary"]
    close = primary["close"]
    fast = vbt.MA.run(close, window=params.get("fast", 20), ewm=True)
    slow_ma = vbt.MA.run(close, window=params.get("slow", 50), ewm=True).ma
    entries = fast.ma_crossed_above(slow_ma)
    exits = fast.ma_crossed_below(slow_ma)
    return entries, exits
```

### Native RSI mean reversion

```python
rsi = vbt.RSI.run(close, window=14, ewm=False)
raw_entries = rsi.rsi_crossed_below(30.0)
raw_exits = rsi.rsi_crossed_above(50.0)
```

This is simple-average RSI, not Wilder RSI.

### Native Bollinger mean reversion

```python
bb = vbt.BBANDS.run(close, window=20, ewm=False, alpha=2.0)
raw_entries = (close < bb.lower) & (close.shift(1) >= bb.lower.shift(1))
raw_exits = (close > bb.middle) & (close.shift(1) <= bb.middle.shift(1))
```

Exact outputs are `.middle`, `.upper`, and `.lower`. Extra computed properties are `.percent_b` and `.bandwidth`.

### Native MACD

```python
macd = vbt.MACD.run(
    close,
    fast_window=12,
    slow_window=26,
    signal_window=9,
    macd_ewm=True,
    signal_ewm=True,
)
raw_entries = macd.macd_crossed_above(macd.signal)
raw_exits = macd.macd_crossed_below(macd.signal)
histogram = macd.hist
```

Even with both EWM flags enabled, the initialization differs from Backtrader's seeded EMA. Use [E-03](manual-e-parity-implementations.md#e-03) for parity.

### Native stochastic

```python
stoch = vbt.STOCH.run(
    high,
    low,
    close,
    k_window=14,
    d_window=3,
    d_ewm=False,
)
raw_entries = stoch.percent_k_crossed_above(stoch.percent_d) & (stoch.percent_k < 20)
raw_exits = stoch.percent_k_crossed_below(stoch.percent_d) & (stoch.percent_k > 80)
```

### Native ATR and OBV

```python
atr_native = vbt.ATR.run(high, low, close, window=14, ewm=True)
atr = atr_native.atr          # the result's other output, named tr, is the true range

obv = vbt.OBV.run(close, volume).obv
```

<a id="d-07"></a>
## D-07. Choosing the portfolio constructor

> **ESCAPE HATCH ONLY (D-07 -> D-13).** In the standard `signals()` path the runner constructs the portfolio - you never call these APIs. This material applies **inside `def build_portfolio(data, broker_config, params)`** and as background for understanding runner behavior. Going the escape-hatch route transfers fee/sizing/slippage responsibility to you; prefer `signals()` whenever it can express the logic.

| Constructor | Choose it when | Avoid it when |
|---|---|---|
| `Portfolio.from_signals` | entries/exits describe desired state transitions; stops/conflicts are supported by its model | exact custom order queue or multiple orders per asset/bar are essential |
| `Portfolio.from_orders` | an order size/target matrix is already known; rebalancing or explicit order arrays | order logic needs callbacks depending on prior fills beyond available array construction |
| `Portfolio.from_order_func` | order creation is path-dependent and needs simulation context | a simple signal/target matrix is sufficient; callback complexity would add risk |

Start with the simplest constructor that accurately expresses the rules. "Advanced" code is not better code.

<a id="d-08"></a>
## D-08. `Portfolio.from_signals`

Core long-only form:

```python
portfolio = vbt.Portfolio.from_signals(
    close=close,
    entries=entries,
    exits=exits,
    price=open_,
    open=open_,
    high=high,
    low=low,
    init_cash=100_000.0,
    fees=0.001,
    slippage=0.0005,
    freq="1D",
)
```

Long/short form:

```python
portfolio = vbt.Portfolio.from_signals(
    close=close,
    entries=long_entries,
    exits=long_exits,
    short_entries=short_entries,
    short_exits=short_exits,
    price=open_,
    open=open_,
    high=high,
    low=low,
    init_cash=100_000.0,
    fees=0.001,
    slippage=0.0005,
    upon_opposite_entry="close",
    freq="1D",
)
```

Signals are state-aware. An entry while already long does not automatically pyramid unless `accumulate` and sizing semantics permit it. Conflicting signals require an explicit policy for production work.

<a id="d-09"></a>
## D-09. Long/short conflicts, accumulation, and reversal

Use enums when behavior must be unambiguous:

```python
from vectorbt.portfolio.enums import (
    AccumulationMode,
    ConflictMode,
    DirectionConflictMode,
    OppositeEntryMode,
)

portfolio = vbt.Portfolio.from_signals(
    close,
    entries=long_entries,
    exits=long_exits,
    short_entries=short_entries,
    short_exits=short_exits,
    upon_long_conflict=ConflictMode.Exit,
    upon_short_conflict=ConflictMode.Exit,
    upon_dir_conflict=DirectionConflictMode.Ignore,
    upon_opposite_entry=OppositeEntryMode.Close,
    accumulate=AccumulationMode.Disabled,
)
```

If the runtime's exact enum lacks an expected attribute because of version drift, introspect it rather than replacing it with a guessed integer:

```python
from vectorbt.portfolio import enums
print(enums.ConflictMode)
print(enums.DirectionConflictMode)
print(enums.OppositeEntryMode)
```

Common choices:

- **Ignore:** discard the conflict.
- **Entry/Exit:** prefer that side of a same-direction conflict.
- **Long/Short:** prefer that directional entry.
- **Close:** close an opposite position before considering a new one.
- **Reverse:** reverse in the same modeled operation when size semantics allow it.

`SizeType.Percent` does not support every reversal case because percentage sizing depends on current cash and a reversal combines closing with opening. Use explicit amount/value/target arrays or separate close/open events when necessary.

<a id="d-10"></a>
## D-10. Stops and intrabar assumptions

**In the standard `signals()` path**, fixed-offset stops and take-profits are usually expressed as *exit signals*: track the entry reference vectorized (e.g. `entry_price = close.where(entries).ffill()`) and derive `exits |= close <= entry_price * (1 - sl_pct)`. This keeps you out of the escape hatch. Native `sl_stop`/`sl_trail`/`tp_stop` parameters (below) require `build_portfolio`.

`from_signals` supports stop-loss, trailing stop, and take-profit parameters such as `sl_stop`, `sl_trail`, and `tp_stop`.

```python
portfolio = vbt.Portfolio.from_signals(
    close,
    entries=entries,
    exits=exits,
    price=open_,
    open=open_,
    high=high,
    low=low,
    sl_stop=0.05,   # 5% from the configured stop entry reference
    tp_stop=0.10,   # 10%
    sl_trail=False,
    stop_entry_price="fillprice",
    stop_exit_price="stopmarket",
    init_cash=100_000,
    fees=0.001,
    slippage=0.0005,
    freq="1D",
)
```

Required cautions:

1. Stop values are relative fractions under the ordinary percentage-stop mode, not price points.
2. Pass `open`, `high`, and `low` when intrabar stop detection needs them.
3. Only one order can execute per asset and bar in this signal model.
4. A stop signal takes priority over ordinary user signals for the bar.
5. The exact path inside an OHLC bar is unknown. If both stop and target are reachable, results depend on the simulator's assumptions; bar data cannot prove which happened first.
6. A stop cannot be processed on the same asset/bar as its entry under this one-order-per-bar model.
7. Ordinary signals combined with stops should normally execute at close or on a shifted later bar so the stop is not compared with future information.

For an ATR stop, calculate the relative distance from the chosen entry reference:

```python
sl_stop = (atr_multiple * atr / close).replace([np.inf, -np.inf], np.nan)
```

This is an approximation if the eventual fill price differs materially from `close`. Exact fill-dependent state may require `from_order_func` or a different event model.

<a id="d-11"></a>
## D-11. `Portfolio.from_orders`

`from_orders` is appropriate when the desired order size or target is already represented as an array.

### Explicit amount orders

```python
size = pd.Series(0.0, index=close.index)
size.loc[entry_dates] = 100.0
size.loc[exit_dates] = -100.0

portfolio = vbt.Portfolio.from_orders(
    close=close,
    size=size,
    size_type="amount",
    price=open_,
    fees=0.001,
    slippage=0.0005,
    init_cash=100_000,
    freq="1D",
)
```

### Target-percent rebalancing

```python
weights = pd.DataFrame(
    {
        "AAPL": [0.50, 0.40, 0.00],
        "MSFT": [0.50, 0.60, 0.00],
    },
    index=rebalance_dates,
).reindex(close.index)

portfolio = vbt.Portfolio.from_orders(
    close=close,
    size=weights,
    size_type="targetpercent",
    price=open_prices,
    init_cash=100_000,
    fees=0.001,
    slippage=0.0005,
    cash_sharing=True,
    group_by=True,
    call_seq="auto",
    freq="1D",
)
```

Do not forward-fill target weights unless that means "submit the same target every bar." Usually weights should be non-NaN only on rebalance bars, with `NaN` meaning no order.

<a id="d-12"></a>
## D-12. `Portfolio.from_order_func`

Use a custom order function only when signals/orders cannot represent the required state. The function normally receives a Numba-compatible context and returns `order_nb(...)`.

```python
import numpy as np
from numba import njit
import vectorbt as vbt
from vectorbt.portfolio.enums import Direction, SizeType
from vectorbt.portfolio.nb import order_nb


@njit
def order_func_nb(context, target_amount):
    desired = target_amount[context.i, context.col]
    if np.isnan(desired):
        return order_nb(size=np.nan)
    current = context.position_now
    delta = desired - current
    return order_nb(
        size=delta,
        price=context.close[context.i, context.col],
        size_type=SizeType.Amount,
        direction=Direction.Both,
        fees=0.001,
        slippage=0.0005,
    )


portfolio = vbt.Portfolio.from_order_func(
    close,
    order_func_nb,
    target_amount.to_numpy(),
    init_cash=100_000,
    freq="1D",
)
```

Before using a context attribute, inspect the exact version's `OrderContext` definition. Do not invent attributes such as `cash`, `position`, or `current_price`; names are exact and versioned. Callback arrays must be broadcast and passed explicitly. Python objects, dictionaries, and pandas operations do not belong inside a Numba callback.

The full callback pipeline can include pre/post simulation, group, row, segment, and order functions. Add only callbacks required by the algorithm; each extra callback increases the state space for errors.

<a id="d-13"></a>
## D-13. Fees, sizing, cash sharing, and call sequence

VectorBT accepts scalar or broadcastable arrays for many order fields:

```python
fees = 0.001
fixed_fees = 0.50
slippage = 0.0005
```

These may also vary by time/asset if the arrays align.

Common size types:

| Name | Meaning |
|---|---|
| `amount` | Units/contracts |
| `value` | Currency value to transact |
| `percent` | Fraction of available resources for the order |
| `targetamount` | Desired final units/contracts |
| `targetvalue` | Desired final currency value |
| `targetpercent` | Desired final portfolio fraction |

For one independent portfolio per column, use the default separate cash pools. For one portfolio shared across assets:

```python
portfolio = vbt.Portfolio.from_signals(
    close=close_df,
    entries=entries_df,
    exits=exits_df,
    cash_sharing=True,
    group_by=True,
    call_seq="auto",
    init_cash=100_000,
)
```

With shared cash, order sequence can change which asset receives scarce cash. Record `call_seq`, grouping, and whether the value is updated after each order. Do not compare shared-cash and independent-column results as if they represented the same portfolio.

Rounding and granularity matter for small prices and many micro-orders:

```python
size_granularity = 1.0       # whole shares/contracts
min_size = 1.0
max_size = 10_000.0
```

<a id="d-14"></a>
## D-14. Parameter sweeps - use platform experiments, not vbt parameter grids

**In BacktestLoop, parameter sweeps run through the platform's experiments feature (`run_experiments`)**, which executes N variations of the job with different `params` overrides and compares them side by side. This is the correct sweep mechanism because:

- `signals()` MUST return **one column** - a single boolean `pd.Series` aligned to `data["primary"].index`. Passing `window=[10, 20, 50]` to `vbt.MA.run` produces a MultiIndex parameter grid whose crossover output is a DataFrame; returning that breaks the runner.
- Experiments give each variation the platform's full fee/realism treatment and a comparable result row; an in-code grid would bypass all of it.

Therefore: write `signals()` to read every tunable value from `params` (`params.get("fast", 10)`), and sweep by proposing experiment variations over those params. Filter logically invalid combinations (e.g. `fast >= slow`) before proposing them - a combination being simulatable does not make it meaningful.

Grid APIs (`vbt.MA.run([...])`, `run_combs`, `param_product=True`, `run_unique=True`) remain legitimate **inside `build_portfolio`** for research-style multi-column portfolios, or internally within `signals()` provided you select exactly one column before returning.

<a id="d-15"></a>
## D-15. Optional indicator integrations

VectorBT can dynamically wrap TA-Lib, pandas-ta, and the `ta` package. These libraries are optional and have independent APIs and conventions.

**BacktestLoop availability:** none of these are guaranteed in the runtime. Pure-Python packages (`pandas-ta`, `ta`) can only come from the job's `requirements.txt`, which works only where the server allows extra packages (the packages rule in the skill's main instructions). **Avoid TA-Lib** - it needs a native C library that `requirements.txt` cannot provide, so `import talib` fails at runtime. In practice the safest route is the one that needs no extra dependency at all: plain pandas/NumPy formulas ([D-16](#d-16), [F-02](manual-f-indicator-recipes.md#f-02)) or the canonical Numba kernels ([E-02](manual-e-parity-implementations.md#e-02)). Reach for an integration only when the user explicitly wants that library's exact values.

### TA-Lib

```python
import vectorbt as vbt

available = vbt.IndicatorFactory.get_talib_indicators()
if "ADX" not in available:
    raise RuntimeError("TA-Lib ADX is unavailable")

ADX = vbt.talib("ADX")
print(ADX.input_names, ADX.param_names, ADX.output_names)
adx = ADX.run(high, low, close, timeperiod=14)
```

TA-Lib often calls a single output `real`. Inspect `output_names`; never assume `.adx`.

### pandas-ta

```python
available = vbt.IndicatorFactory.get_pandas_ta_indicators()
requested = "SUPERTREND"
if requested not in available:
    raise RuntimeError(f"pandas-ta indicator unavailable: {requested}")

SupertrendTA = vbt.pandas_ta(requested)
print(SupertrendTA.input_names, SupertrendTA.param_names, SupertrendTA.output_names)
```

The discoverable name and dynamic outputs depend on the pandas-ta implementation/version in the runtime. Do not hard-code output names until inspected.

### `ta`

```python
available = vbt.IndicatorFactory.get_ta_indicators()
if "SMAIndicator" not in available:
    raise RuntimeError("ta.SMAIndicator is unavailable")

SMAIndicator = vbt.ta("SMAIndicator")
print(SMAIndicator.input_names, SMAIndicator.param_names, SMAIndicator.output_names)
```

Integration resolution policy:

```text
confirm dependency import
query available indicator set
construct wrapper by exact discovered name
inspect inputs/params/outputs
run a small fixture
compare convention to requested profile
only then use in strategy
```

<a id="d-16"></a>
## D-16. Custom indicators: choose the simplest correct form

A custom indicator does not always require `IndicatorFactory`. For one strategy and one parameter set, ordinary pandas/NumPy is usually clearer.

### Plain pandas prior-bar Donchian channel

```python
window = 20
upper = high.shift(1).rolling(window, min_periods=window).max()
lower = low.shift(1).rolling(window, min_periods=window).min()
raw_long_entries = close > upper
raw_long_exits = close < lower
```

### Plain rolling VWAP

```python
typical = (high + low + close) / 3.0
rolling_vwap = (
    (typical * volume).rolling(20, min_periods=20).sum()
    / volume.rolling(20, min_periods=20).sum()
)
```

### Session VWAP with an explicit session key

```python
session_key = close.index.tz_convert("America/New_York").date
typical = (high + low + close) / 3.0
cum_pv = (typical * volume).groupby(session_key).cumsum()
cum_volume = volume.groupby(session_key).cumsum()
session_vwap = cum_pv / cum_volume.replace(0, np.nan)
```

For sessions not equal to a calendar date, build `session_key` from the exchange calendar and session open, not `.date`.

### IndicatorFactory contract

Use `IndicatorFactory` when parameter broadcasting, named outputs, caching, or integration with VectorBT's indicator accessors is valuable.

```python
from numba import njit
import numpy as np
import vectorbt as vbt


@njit
def range_position_2d_nb(high, low, close, window):
    out = np.full(close.shape, np.nan, dtype=np.float64)
    rows, columns = close.shape
    for column in range(columns):
        for i in range(window - 1, rows):
            highest = high[i - window + 1, column]
            lowest = low[i - window + 1, column]
            valid = True
            for j in range(i - window + 2, i + 1):
                if np.isnan(high[j, column]) or np.isnan(low[j, column]):
                    valid = False
                    break
                highest = max(highest, high[j, column])
                lowest = min(lowest, low[j, column])
            if valid and highest != lowest:
                out[i, column] = (close[i, column] - lowest) / (highest - lowest)
    return out


RangePosition = vbt.IndicatorFactory(
    class_name="RangePosition",
    short_name="range_pos",
    input_names=["high", "low", "close"],
    param_names=["window"],
    output_names=["position"],
).from_apply_func(range_position_2d_nb)

result = RangePosition.run(high, low, close, window=[14, 20])
```

Rules for `from_apply_func`:

- inputs are normally two-dimensional NumPy arrays;
- one parameter selection is passed per invocation;
- each returned output must match input shape;
- multiple outputs must be returned in declared order;
- a Numba function cannot accept arbitrary Python objects or keyword-only pandas operations;
- a Python function MAY be used, but returning NumPy arrays is the most version-robust route;
- implement all columns, not only `array[:, 0]`;
- preserve `NaN` warm-up rather than replacing with zero.

`keep_pd=True` is useful for some third-party wrappers, but engine compatibility and `NUMBA_DISABLE_JIT` settings can affect function classification in VectorBT 1.1. Prefer explicit NumPy outputs for BacktestLoop-generated native custom indicators.

<a id="d-17"></a>
## D-17. Multi-asset strategies in BacktestLoop

The platform's `signals()` path trades **one instrument - the primary feed**. The standard multi-asset pattern is therefore **cross-asset filtering**: analyze other feeds, trade the primary.

```python
import vectorbt as vbt
import pandas as pd

def signals(data, params):
    # Trade the primary symbol only when NVDA is in an uptrend (50-bar SMA).
    primary = data["primary"]
    nvda = data["NVDA_1d"]                      # additional source from the job

    nvda_sma = nvda["close"].rolling(50).mean()
    trend_up = (nvda["close"] > nvda_sma).reindex(primary.index).ffill().fillna(False)

    fast = primary["close"].rolling(params.get("fast", 10)).mean()
    slow = primary["close"].rolling(params.get("slow", 30)).mean()
    cross_up = (fast > slow) & (fast.shift() <= slow.shift())
    cross_down = (fast < slow) & (fast.shift() >= slow.shift())

    entries = (cross_up & trend_up).fillna(False).astype(bool)
    exits = (cross_down | ~trend_up).fillna(False).astype(bool)
    return entries, exits
```

Alignment rules for multi-feed `signals()`:

- `entries`/`exits` are ALWAYS aligned to `data["primary"].index`. Signals derived from another feed must be reindexed: `.reindex(primary.index).ffill()` for state (the vbt equivalent of "update HTF state only when the HTF bar advances"), `.fillna(False)` for booleans.
- For mixed timeframes (1m primary + 1d filter), `.reindex(..., method="ffill")` propagates each completed daily value across the minute bars *from that day's bar onward* - never backward.

A genuinely multi-asset **portfolio** (simultaneous positions in several symbols, shared cash, `cash_sharing=True`/`group_by=True`/`call_seq="auto"`) cannot be expressed through single-column `signals()` - that is a `build_portfolio` escape-hatch case, or a Backtrader multi-feed strategy ([C-12](manual-c-backtrader.md#c-12)), which is usually the better fit because per-feed orders and positions are first-class there. With shared cash, define allocation explicitly - simultaneous entries competing for cash under `size=np.inf` is not a strategy, it's an accident.

<a id="d-18"></a>
## D-18. Engine dispatch - do not touch it in BacktestLoop

The platform runtime ships open-source vectorbt with the standard CPU/Numba kernels. Do **not** pass `engine=` arguments or attempt Rust acceleration - `vectorbt-rust` is not available, and dispatch flags add failure modes without benefit at platform job sizes. First-run Numba compilation latency is a platform concern (the runtime prewarms common kernels); it is not a reason to restructure strategy code.

Performance policy for strategy code:

1. make the logic correct on one column first;
2. prefer vectorized pandas/NumPy over Python loops;
3. reach for a custom `@njit` kernel only when the computation genuinely needs prior-output state ([D-16](#d-16));
4. never trade correctness for micro-optimizations - the runner's simulation dominates wall-clock anyway.

<a id="d-19"></a>
## D-19. Results and diagnostics

**In BacktestLoop the runner extracts results** (equity curve, trades, orders, statistics) into the shared cross-engine format - the strategy never reports its own metrics. Inspect outcomes through the platform tools: the job result, the equity/drawdown curve tool, and the execution log. The `vbt.Portfolio` accessors below matter inside `build_portfolio` and for reasoning about what the runner computes.

Common result access:

```python
stats = portfolio.stats()
value = portfolio.value()
returns = portfolio.returns()
orders = portfolio.orders.records_readable
trades = portfolio.trades.records_readable
positions = portfolio.positions.records_readable
```

For multi-column portfolios, `.stats()` may aggregate or require a column/group selection. Always state whether a metric is per asset, per strategy parameter, per group, or aggregated.

Smoke checks that work for both one-column and multi-column portfolios:

```python
portfolio_value = portfolio.value()
order_count = np.asarray(portfolio.orders.count())
final_value = np.asarray(portfolio.final_value(), dtype=float)

assert len(portfolio_value) == len(close)
assert np.isfinite(portfolio_value.to_numpy(dtype=float)).all()
assert np.all(order_count >= 0)
assert np.isfinite(final_value).all()
```

A strategy with zero orders can be valid, but it must be explained. Common accidental causes are all-NaN indicators, misaligned indices, wrong crossover direction, warm-up longer than the dataset, or signals shifted out of range.

<a id="d-20"></a>
## D-20. VectorBT gotchas and repair map

| Symptom | Likely cause | Correct repair |
|---|---|---|
| `AttributeError: vectorbt has no attribute X` | Invented non-native indicator | Use eight-class registry, verified integration, or custom implementation |
| `TypeError: unexpected keyword 'wtype'` (or the `PF` portfolio alias, `sim_*` fails) | vectorbt-**pro** API used on the platform's open-source vectorbt | EMA is `vbt.MA.run(close, window=n, ewm=True)`; when unsure of an OSS signature use plain pandas |
| `.upperband` / `.histogram` fails | Wrong output/property name | BBANDS `.upper`; MACD `.hist`; inspect `output_names` |
| Results differ from Backtrader | EMA/RSI/ATR/MACD conventions differ (fill timing now matches: both open(t+1)) | Select profile; use canonical implementations - see B-02 |
| Exceptional performance that vanishes out-of-sample | Future leakage in signal construction (negative shift, centered window, full-sample normalization, HTF bar used early) | Audit signal inputs for information time; fills are next-open so fill timing cannot leak, future *data* still can |
| `ValueError` about broadcasting | Index/column/shape mismatch | Align inputs; inspect shapes and MultiIndex levels |
| One parameter unexpectedly repeated | Parameter broadcasting mode misunderstood | Inspect generated columns; set/avoid `param_product` intentionally |
| Stops behave strangely | Missing OHLC, wrong fraction units, or intrabar ambiguity | Pass OHLC; verify stop reference/exit mode; document bar assumptions |
| Long and short fire together | Direction conflict unresolved | Set conflict and opposite-entry modes explicitly |
| Shared portfolio buys only first assets | Cash contention and call order | Define sizing, `cash_sharing`, grouping, and `call_seq` |
| Custom factory only handles one symbol | Function assumes one-dimensional data | Loop across second dimension or set/document one-column restriction |
| Numba typing error | pandas/Python object passed to compiled function | Convert to arrays and primitive arguments outside callback |
| `array(pyobject, ...)` in portfolio kernel | Shifted Boolean signals remained object-typed | End signal preparation with `.fillna(False).astype(bool)` |
| `keep_pd=True` rejected in special test environment | Function classified engine-compatible, often with JIT disabled | Use NumPy-output wrapper; test without global JIT-disable side effects |
| Very slow first run | Numba compilation/import/caching | Distinguish one-time compilation from strategy complexity; warm/cache in service |
| Dependency import failure | Optional/environment package mismatch | Repair environment pin; do not rewrite valid strategy API |
| Percent sizing reversal fails | Unsupported one-order percent reversal | Separate close/open or use amount/target sizing |
| Zero trades | signal logic, warm-up, or shift issue | Count raw and shifted signals; inspect first/last true timestamps |
