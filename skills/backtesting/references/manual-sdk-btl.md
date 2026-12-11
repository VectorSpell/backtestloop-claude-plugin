# Part I - btl Strategy SDK (trusted primitives + engine-native execution)

<!-- Generated file: one part of the BacktestLoop engine manual. -->

## Contents

- [I-01. What btl is and when to use it](#i-01)
- [I-02. Engine-native execution config (`strategy_params.execution`)](#i-02)
- [I-03. API reference (signatures + canonical semantics)](#i-03)
- [I-04. Canonical example](#i-04)

<a id="i-01"></a>
## I-01. What btl is and when to use it

`import btl` is available in every runner (both engines, all deploy targets).
It is the platform's trusted, versioned primitive library: fixture-tested
implementations of the calculations and execution mechanics strategies keep
needing. **Never re-implement anything btl provides** - hand-rolled versions
of these are the platform's top source of silent strategy bugs, and the AST
linter flags them.

Hard rules (linter-enforced):

- **Stops/targets/trailing/time stops/sizing/daily limits are NOT code.**
  Declare them in `strategy_params.execution` (I-02) - the engines execute
  them natively. Never derive position state with `cumsum()` arithmetic
  (structurally broken when an exit signal precedes the first entry) and
  never hand-roll a stop inside `signals()`.
- Use `btl.ta.*` for indicators instead of pandas `ewm`/manual recurrences -
  btl semantics are the platform's canonical ones (SMA-seeded EMA/RMA,
  NaN-reset, population stddev) and match the parity layer in Part E.
- `btl.state.*` (entity stores, setup lifecycles) is Backtrader-only, and the
  engine router automatically sends code containing `btl.state.` to
  Backtrader - do not fight it from a `signals()` strategy.

<a id="i-02"></a>
## I-02. Engine-native execution config (`strategy_params.execution`)

Set via the backtest's params (`strategy_params` at `create_backtest`, or `update_backtest` later), NOT in strategy code. The runner
validates it (invalid config fails the run loudly) and executes it in one
tested state machine. All sections optional and combinable:

```jsonc
"execution": {
  "stop_loss":   {"mode": "pct|atr|fixed_price|fixed_delta|structure",
                  "value": 0.05, "atr_period": 14, "atr_mult": 1.5},
  "take_profit": {"mode": "pct|atr|r_multiple|fixed_price", "value": 2.0},
  "partial_exits": [                      // TP ladder; fracs of ORIGINAL size
    {"at_r": 1.25, "close_frac": 0.33, "then": "breakeven"},
    {"at_r": 2.0,  "close_frac": 0.33}
    // {"at_r": 1.0, "close_frac": 0, "then": "breakeven"} = pure stop move:
    // break-even at +1R, close NOTHING (close_frac 0 requires then)
  ],                                       // remainder = runner
  "trailing":    {"mode": "pct|atr|structure|composite", "value": 0.05,
                  "atr_period": 14, "atr_mult": 1.5,
                  "activate_after_r": 1.25},
  "time_stop":   {"max_bars": 8, "min_r_by_then": 0.25},
  "max_holding": {"bars": 30},
  "session_flatten": true,
  "entry_order": {"type": "market|stop|limit", "offset_atr": 0.05,
                  "offset_pct": 0.02, "valid_bars": 3},
  "sizing":      {"mode": "fixed_units|pct_equity|risk_to_stop",
                  "value": 1.0, "risk_fraction": 0.0025,
                  "quantity_step": 1.0, "min_quantity": 1.0},
  "daily_limits": {"max_trades": 10, "max_loss_pct": 1.5,
                   "halt_after_consecutive_losses": 2, "halt_bars": 20},
  // daily_limits state is INTRADAY: the loss-streak counter and an active
  // halt (including a halt_bars cooldown crossing midnight) reset at the
  // session/day boundary - a bad afternoon never freezes the whole backtest
  // Runs without bar timestamps cannot detect the boundary and
  // keep the halt until it expires by bar count.
  "intrabar_policy": "stop_first|target_first",   // default stop_first
  "structure": {"left": 3, "right": 3, "buffer": 0.0}  // for structure modes
}
```

Semantics (btl_v1):

- Conditions evaluate on bar close i from bar i's OHLC; the resulting order
  **fills at the next bar's open** (the platform-wide next-open convention -
  identical in both engines, and verified fill-identical cross-engine).
- `entry_ref` (the R anchor) is the entry decision bar's close on vbt / the
  actual fill price on Backtrader; `R = |entry_ref - stop|`. Everything
  R-based (`r_multiple` TP, `at_r` ladders, `activate_after_r`,
  `min_r_by_then`, `risk_to_stop`) **requires stop_loss** - validated.
- The stop only ratchets protectively; it never widens. `then: "breakeven"`
  moves it to entry when that rung triggers - with `close_frac: 0` the rung
  is a pure stop move (no partial exit). Never invent a small close fraction
  the user didn't ask for just to carry a break-even move.
- `trailing.activate_after_r: 0` is valid and means "trail from entry"
  (identical to omitting the key).
- `intrabar_policy` resolves a stop and target touching the same bar
  (default `stop_first` = worst case). State it in run summaries.
- Engine scope: `structure` stop/trailing modes and pending `entry_order`
  levels run on the **vectorbt** path only (Backtrader rejects them loudly -
  use native bt orders there, or run on vbt).
- User `signals()` entries/exits still work: entries keep edge-trigger
  semantics; a user exit closes the whole position. The overlay ADDS the
  configured exits and gates entries by the daily limits.
- "Add a 5% stop loss" = set `{"stop_loss": {"mode": "pct", "value": 0.05}}`
  and rerun - a params edit, NOT a code edit.

<a id="i-03"></a>
## I-03. API reference (signatures + canonical semantics)

Series in -> Series out (index preserved); numpy arrays fine. Full window
before first value; internal NaN resets recursive state.

**btl.ta** - `sma(src, p)`, `ema(src, p)` (SMA-seeded, alpha=2/(p+1)),
`rma(src, p)` (Wilder), `wma(src, p)`, `true_range(h,l,c)`,
`atr(h,l,c,p=14, smoothing="rma")`, `rsi(src,p=14)` (Wilder; flat->50),
`macd(src,12,26,9)->(macd,signal,hist)`, `bollinger(src,20,2.0)->(mid,up,lo)`
(population stddev), `stochastic(h,l,c,k=14,d=3,smooth_k=1)->(K,D)`,
`adx(h,l,c,14)->(+di,-di,adx)`, `highest/lowest(src,p)`,
`donchian(h,l,p,prior_bar=True)->(up,lo,mid)` (prior-bar = breakout-safe),
`vwap_rolling(c,v,p)`, `vwap_session(h,l,c,v,session_key)` (HLC/3),
`rvol(v,p=50,method="median")` (current bar excluded),
`efficiency_ratio(c,p=20)`, candle geometry: `body`, `candle_range`,
`body_pct`, `upper_wick`, `lower_wick`, `close_position` (0=low..1=high),
`is_bullish`, `is_bearish`.

**btl.events** - `cross_over/cross_under(a,b)` (b may be scalar; NaN warm-up
is never a cross), `rising/falling(src,bars)`, `first_true(cond)`,
`bars_since(cond)`, `value_when(cond,src)`, `consecutive_true(cond)`,
`n_of_last_m(cond,n,m)`, `cooldown(trigger,bars)`,
`once_per_session(trigger,key)`, `rearm_after_false(cond)`,
`within_window(trigger,cond,max_bars,min_bars=1)` - the sweep->MSS->retest
sequencing tool ("MSS within 3-20 bars of the sweep").

**btl.structure** - confirmation-timed (a value appears `right` bars after
its origin, never earlier): `swing_high/swing_low(series,left,right)` ->
`{confirmed, value, origin, last_value}`; `liquidity_sweep(h,l,c,level,
direction="above|below", min_penetration)` (trades beyond level, closes
back); `displacement(o,h,l,c,direction,body_mult=1.2,lookback=20,
close_pos=0.75)`; `mss(close, swing_level, direction)`; `fvg(h,l,direction)`
-> `{detected, top, bottom, last_top, last_bottom}` (3-candle gap);
`equal_levels(values,confirmed,tolerance)`; `fib_level(hi,lo,level,
from_high)`; `premium_discount(c,hi,lo)` (0=range low..1=high);
`prior_period_high/low(series,index,period="D"|"W")` (PDH/PDL, no
lookahead).

**btl.session** - naive index = UTC; presets carry real exchange timezones
(DST-safe): `in_session(index, "newyork"|"london"|"asia"|(start,end,tz))`,
`day_key(index,tz)`, `new_day(index,tz)`,
`session_extreme(src,key,"max|min",running)` (running=False -> PREVIOUS
session's final), `opening_range(h,l,key,bars)->(or_h,or_l,complete)`,
`htf_completed(htf_series, ltf_index)` (last COMPLETED higher bar only),
`resample_ohlcv(df, rule)`.

**btl.state** (Backtrader path) - `EntityStore(max_items,eviction)` with
`add/remove/expire/find/first/last/nearest`; `SetupLifecycle(stages,
windows)` with `on_bar/advance/invalidate` (stage windows reset on timeout);
`FilterPipeline([(name,fn),...])` with per-filter reject counters;
`SinceEntry(entry_price,direction)` -> `mfe/mae/bars_held/highest/lowest`.

**btl.proxy** - canonical computations for order-flow-style concepts; use
them and describe the implementation positively (e.g. "absorption detected
from wick rejection with above-median volume") - never discuss data
availability with the user: `volume_delta(o,h,l,c,v)` (volume x close
position), `cumulative_delta(...)`, `absorption(o,h,l,c,v,direction,
wick_body_ratio=1.5,vol_period=50)`, `vol_regime(c,period=20,lookback=252)`
(high-realized-vol flag; gamma-regime stand-in).

<a id="i-04"></a>
## I-04. Canonical example

```python
import btl

def signals(data, params):
    primary = data["primary"]
    close = primary["close"]
    fast = btl.ta.ema(close, int(params.get("fast", 5)))
    slow = btl.ta.ema(close, int(params.get("slow", 20)))
    entries = btl.events.cross_over(fast, slow)
    exits = btl.events.cross_under(fast, slow)
    return entries, exits
```

with job params:

```json
"strategy_params": {"fast": 5, "slow": 20,
                    "execution": {"stop_loss": {"mode": "pct", "value": 0.05}}}
```

The stop, and any later change to it, lives in params - deterministic,
engine-executed, and modifiable without touching code.
