# Part A - Agent operating contract

<!-- Generated file: one part of the BacktestLoop engine manual. -->

## Contents

- [A-01. Prime directive: never invent an API](#a-01)
- [A-02. Required strategy manifest](#a-02)
- [A-03. Indicator resolution algorithm](#a-03)
- [A-04. Engine selection rules](#a-04)
- [A-05. Required generated-code shape](#a-05)
- [A-06. Forbidden silent behavior](#a-06)

<a id="a-01"></a>
## A-01. Prime directive: never invent an API

The following behavior is forbidden:

- Guessing that `bt.indicators.<EnglishIndicatorName>` exists.
- Guessing that `vbt.<IndicatorName>` exists.
- Guessing output names such as `.value`, `.upperband`, `.histogram`, or `.signal_line`.
- Assuming an optional integration such as TA-Lib, pandas-ta, or `ta` is available.
- Translating a Pine Script or TradingView name directly into a Python class name.
- Treating a similarly named indicator as mathematically identical.
- Catching `AttributeError` and silently replacing the requested indicator with something else.
- using `hasattr` only after generating the entire strategy. Capability resolution happens first.

Use a fail-closed resolver:

```python
from __future__ import annotations

from typing import Any


def require_attribute(namespace: Any, name: str, *, context: str) -> Any:
    obj = getattr(namespace, name, None)
    if obj is None:
        raise NotImplementedError(
            f"{context} does not expose {name!r}. "
            "Use a documented alias, verified integration, or custom implementation."
        )
    return obj
```

Backtrader resolver:

```python
import backtrader as bt


def require_bt_indicator(name: str) -> type[bt.Indicator]:
    candidate = require_attribute(bt.indicators, name, context="Backtrader indicators")
    if not isinstance(candidate, type) or not issubclass(candidate, bt.Indicator):
        raise TypeError(f"bt.indicators.{name} is not an Indicator class")
    return candidate


EMA = require_bt_indicator("EMA")
print(EMA.lines.getlinealiases())       # ('ema',)
print(dict(EMA.params._getitems()))     # {'period': 30}
```

VectorBT resolver:

```python
import vectorbt as vbt

VECTORBT_NATIVE_INDICATORS = {
    "MA", "MSTD", "BBANDS", "RSI", "STOCH", "MACD", "ATR", "OBV"
}


def require_vbt_native_indicator(name: str):
    if name not in VECTORBT_NATIVE_INDICATORS:
        raise NotImplementedError(
            f"VectorBT has no verified native indicator named {name!r}. "
            "Resolve through a verified integration or custom implementation."
        )
    cls = getattr(vbt, name)
    print("inputs:", cls.input_names)
    print("parameters:", cls.param_names)
    print("outputs:", cls.output_names)
    return cls
```

<a id="a-02"></a>
## A-02. Required strategy manifest

Before code generation, the agent MUST internally fill this manifest (your plan is the natural place). Do NOT dump manifest YAML into strategy files - strategy code stays clean.

```yaml
strategy_id: user_or_generated_identifier
engine: backtrader | vectorbt
calculation_profile: BTL_CANONICAL_V1 | ENGINE_NATIVE
market:
  # These are JOB PARAMETERS in BacktestLoop, set via job tools - never in code.
  asset_class: equity | futures | crypto | forex   # exactly these four exist
  symbols: [SYMBOL]                                # job param; strategy stays symbol-agnostic
  timeframe: e.g. 1d, 1h, 5m                       # job param; strategy stays timeframe-agnostic
input_data:
  # Guaranteed by the platform data layer - the strategy does not re-validate.
  required_fields: [open, high, low, close, volume]
indicators:
  - requested_name: EMA
    resolved_implementation: bt.ind.EMA | BTLSeededEMA | the vbt MA factory
    parameters: {period: 20}
    outputs: [ema]
    convention: SMA_seed_alpha_2_over_n_plus_1
signals:
  calculated_at: close_of_bar_t
  executable_at: next_open   # both engines fill at open(t+1) - see B-02
  entry_rule: precise_boolean_expression
  exit_rule: precise_boolean_expression
orders:
  abstraction: bt_next_market | vbt_signals | vbt_build_portfolio
  size_rule: fixed_units | percent_equity | volatility_risk | target_weight
  long_short: long_only | short_only | long_short
costs: platform_broker_fee_model    # platform-owned; never invented in strategy code
risk:
  stop_loss: none_or_definition
  take_profit: none_or_definition
  max_position: explicit
  pyramiding: false_or_explicit
verification:
  no_lookahead: pending
  indicator_smoke_test: pending
  portfolio_smoke_test: pending
```

Missing user details MAY be assigned conservative defaults, but every assigned default MUST be visible in the message that presents the strategy (one line is enough). Never silently assume unlimited leverage or pyramiding. Fees always come from the platform broker fee model, so "zero fees" is never assumed and never promised.

<a id="a-03"></a>
## A-03. Indicator resolution algorithm

Resolve each requested indicator in this order:

```text
1. Normalize the requested concept without changing its mathematics.
2. Look for an exact built-in in the selected engine registry.
3. Verify exact input names, parameter names, output line names, and defaults.
4. Check whether the built-in matches the selected calculation profile.
5. If not, use a documented custom implementation.
6. An optional integration may be used only after runtime discovery confirms it exists.
7. If no verified route exists, fail with a precise unsupported-capability message.
```

The preferred implementation order is not always "built-in first." Under `BTL_CANONICAL_V1`, a native indicator with different smoothing or seed semantics MUST be replaced by the canonical custom version.

<a id="a-04"></a>
## A-04. Engine selection rules

**BacktestLoop default: VectorBT.** It is 7-10x faster than Backtrader on long intraday windows because the whole equity curve is computed in compiled vector operations instead of bar-by-bar stepping. Before writing any strategy, ask: "Can this be expressed as boolean entry/exit signal arrays?" If yes - and the vast majority can (crossovers, breakouts, mean reversion, RSI/MACD/Bollinger logic, multi-asset filters, HTF-filter + LTF-entry, ML-driven signal masks, per-bar size series) - use VectorBT.

Fall back to **Backtrader** ONLY when one of these is true:

- the user explicitly asks for Backtrader / `bt.Strategy` / event-driven;
- per-bar state machines whose next decision depends on running trade outcomes (e.g. "halve size after 3 consecutive losses", "skip the next signal unless the previous trade was profitable");
- OCO / bracket orders, or trailing stops with custom intra-trade peak/trough logic that cannot be expressed as a static stop offset or a derived exit signal;
- multi-step entries (scaling in, pyramiding) where each step depends on the unrealized PnL of the prior step;
- custom `notify_order` / `notify_trade` behavior (e.g. "log every rejected order with the broker's reason").

Notes:

- **GPU is NOT a reason to switch.** VectorBT jobs run fine with GPU enabled - the portfolio loop is CPU/Numba, but ML inference or feature engineering inside `signals()` can use the GPU.
- Fixed-offset stops/take-profits ARE expressible in VectorBT: either as exit signals derived from price-vs-entry-reference comparisons, or via `sl_stop`/`tp_stop` inside the `build_portfolio` escape hatch. Default to VectorBT and escalate only if the rule genuinely cannot be expressed.
- If unsure, start VectorBT; switch only when you hit a genuinely path-dependent rule.
- Never mix engines in one file - auto-detection falls back to Backtrader when both import markers are present.

<a id="a-05"></a>
## A-05. Required generated-code shape

A production strategy file MUST contain all of the following - and nothing platform-owned:

1. All imports (nothing is pre-imported; `import vectorbt as vbt` + `import pandas as pd` + `import numpy as np`, or `import backtrader as bt`, as applicable).
2. Indicator implementation or exact built-in resolution.
3. Signal calculation.
4. Signal-to-execution timing consistent with the engine's platform semantics ([B-02](manual-b-data-math-timing.md#b-02)).
5. Position sizing (explicit `size`/`target` in Backtrader; optional size series in VectorBT).
6. Exactly one authoring interface: `def signals(data, params)` (VectorBT) or `class Strategy(bt.Strategy)` (Backtrader).
7. TUNABLES ARE PARAMETERS - ALWAYS. Every numeric threshold, period, lookback, percentage, multiplier, offset, session boundary and on/off filter the logic uses MUST be a strategy parameter the code actually READS (VectorBT: `params.get("key", default)`; Backtrader: declared in `params = dict(...)` AND read via `self.p.key`), with defaults exactly equal to the requested or chosen values so the first run behaves identically to hardcoding them. Hardcoding a tunable inside the logic is an error: it makes the strategy impossible to vary in experiments without another code edit. Values the user explicitly specified become parameters too, with their value as the default. Only true structural constants (fixed engine conventions, unit conversions, bars-per-day arithmetic) stay inline - and never hardcoded symbols, timeframes, dates, or paths.

A strategy file MUST NOT contain: data fetching or feed construction, Cerebro/broker/cash configuration, fee or slippage settings, plotting, `if __name__ == "__main__"` runners, or smoke-test scaffolding. The platform runner provides all of that.

A snippet such as `ema = close.ewm(span=20).mean()` without signal timing and entry/exit rules is not a complete strategy implementation.

<a id="a-06"></a>
## A-06. Forbidden silent behavior

The agent MUST NOT silently:

- replace a missing indicator with an approximate one;
- change Wilder smoothing to an EMA or SMA;
- change a fast stochastic into a slow stochastic;
- change `ROC` from a fraction to percentage points or vice versa;
- execute a close-derived signal at that same close (both engines fill at the NEXT bar's open by default);
- include the current high/low in a breakout channel intended to trigger on that bar;
- forward-fill OHLC prices through missing market bars;
- use future data through negative/positive indexing confusion;
- ignore a rejected Backtrader order;
- ignore cash sharing in a multi-asset VectorBT portfolio;
- assume a stop and an ordinary signal can both execute for one asset on one VectorBT bar;
- suppress an exception and return an empty portfolio as success.
