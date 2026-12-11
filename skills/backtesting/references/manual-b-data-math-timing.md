# Part B - Shared data, mathematics, and timing

<!-- Generated file: one part of the BacktestLoop engine manual. -->

## Contents

- [B-01. Canonical OHLCV data contract](#b-01)
- [B-02. Signal and execution timeline](#b-02)
- [B-03. Calculation profiles](#b-03)
- [B-04. Formula and warm-up registry](#b-04)
- [B-05. Cross-engine semantic hazards](#b-05)

<a id="b-01"></a>
## B-01. Canonical OHLCV data contract

**In BacktestLoop, every injected feed already satisfies this contract** - the platform's market-data layer loads, validates, and normalizes all bars before the strategy sees them. The strategy MUST NOT re-validate, re-sort, rename columns, or fabricate bars. The guarantees:

- `DatetimeIndex`, monotonically increasing and unique;
- lowercase fields `open`, `high`, `low`, `close`, `volume`;
- numeric finite OHLC values;
- `high >= max(open, close)`, `low <= min(open, close)`, `high >= low`;
- nonnegative volume;
- no hidden forward fill of OHLC.

What the strategy still owns on top of this contract:

- **Warm-up handling.** Indicator warm-up NaNs must translate to no-trade (`False` signals / engine minimum-period behavior), never to zero-filled values.
- **Cross-feed alignment.** When combining feeds of different timeframes in `signals()`, align to `data["primary"].index` explicitly (`.reindex(...).ffill()` for state, `.fillna(False)` for booleans). Feeds of different timeframes have different indexes by design.
- **Session awareness where the logic needs it** (e.g. session VWAP): derive the session key from the feed's timestamps; do not assume a particular exchange calendar beyond what the bars show.

### Missing-bar policy

Missing timestamps and missing values are different problems. A market may legitimately have no bar outside its session. Do not create tradable prices by forward-filling OHLC. When a lower-frequency feed is forward-filled onto the primary index for *state* (an HTF trend flag), that is fine - it propagates a known value forward, not a fabricated price.

### Symbol-form notes (platform conventions)

- Futures symbols are already continuous - use plain `ES`, `NQ`, `YM` (never `ES.c.0`).
- Crypto and forex use the plain pair ticker (`BTCUSD`, `ETHUSD`, `EURUSD`, `GBPJPY`) - no slashes, dashes, or exchange prefixes.
- These belong in **job parameters**, not in strategy code.

<a id="b-02"></a>
## B-02. Signal and execution timeline

A strategy must distinguish four concepts:

```text
observation time -> signal time -> order submission time -> fill time
```

**BacktestLoop execution semantics differ per engine - know which one you are writing for:**

| Engine path | What happens to a signal computed from bar `t` | Convention name |
|---|---|---|
| **Backtrader** (platform default event cycle) | A market order created in `next()` after observing bar `t` fills at **open(t+1)** | next-open execution |
| **VectorBT `signals()` path** (platform runner) | An entry/exit that is `True` on bar `t` fills at **open(t+1)** - the runner shifts orders one bar and prices them at that bar's open, matching Backtrader | next-open execution |
| **VectorBT `build_portfolio` escape hatch** | Whatever the author configures (`price=`, shifting) - author's responsibility | explicit |

Implications for the VectorBT `signals()` path:

- The platform convention is **next-open** for BOTH engines: the signal is computed from bar `t`'s data and the fill lands at bar `t+1`'s open (the runner does the one-bar shift itself). Do **not** add your own `.shift(1)` - the runner already applies it, and double-shifting delays fills by two bars. Legacy same-close timing is available per job via `params.strategy_params.executionTiming = "same_close"` (reproducibility only).
- It follows that signals MUST be derived only from information available at or before bar `t`'s close (standard indicator math qualifies). Never use `.shift(-1)`, centered rolling windows, full-sample normalization, or a resampled higher-timeframe bar before it has completed - those are true lookahead regardless of fill convention.
- A signal that is `True` on the FINAL bar never fills (there is no next open) - same as a Backtrader order created on the last bar. Do not shift signals yourself to "fix" this.

| Signal information | Earliest ordinary execution | Required implementation |
|---|---|---|
| Current bar high/low/close | open(t+1) in both engines | Standard authoring - nothing special |
| Intrabar tick/order-book state | Intrabar model only | Bar data alone is insufficient |
| Current bar open only | Not supported as a decision phase | Backtrader `cheat_on_open` is NOT enabled by the platform runner - do not rely on it |

Do not claim exact stop/limit sequencing when only OHLC bars are available. A bar is a summary, not a known path through open, high, low, and close.

<a id="b-03"></a>
## B-03. Calculation profiles

### `ENGINE_NATIVE`

Use each engine's built-in defaults exactly and record them. This is appropriate when reproducing an existing engine-specific strategy.

### `BTL_CANONICAL_V1`

Use the following explicit conventions so that Backtrader and VectorBT implementations are comparable:

| Concept | Canonical convention |
|---|---|
| SMA | Arithmetic mean of the last `n` values; first output after `n` valid values |
| EMA | `alpha = 2 / (n + 1)`; seed with the SMA of the first `n` valid values |
| Wilder RMA / SMMA | `alpha = 1 / n`; seed with the SMA of the first `n` valid values |
| True range | Requires previous close; first bar is undefined; `max(H-L, abs(H-Cprev), abs(L-Cprev))` |
| ATR | Wilder RMA of true range |
| RSI | Wilder averages over positive/negative close differences; `0/0 -> 50`, positive/`0 -> 100` |
| MACD | Fast seeded EMA minus slow seeded EMA; signal is a seeded EMA of MACD; histogram = MACD - signal |
| Bollinger Bands | SMA middle; population standard deviation (`ddof=0`); upper/lower = middle +/- `k*std` |
| Fast stochastic | raw `%K` over current rolling high/low; `%D` is SMA of `%K` |
| Donchian breakout | Channel uses prior bars only; current bar excluded |
| OBV | First valid value equals first volume; add/subtract current volume by close direction |
| Session VWAP | Cumulative typical-price x volume divided by cumulative volume, resetting at declared session |
| Rolling VWAP | Rolling sum of typical-price x volume divided by rolling sum of volume |
| Supertrend | Canonical final-band recursion using canonical Wilder ATR |
| ROC | Percentage points: `(close / close.shift(n) - 1) * 100` unless request explicitly asks for fraction |
| Rolling standard deviation | Population (`ddof=0`) unless the request explicitly names sample standard deviation |

A strategy generated under `BTL_CANONICAL_V1` MUST NOT use VectorBT native EMA, RSI, ATR, or EMA-based MACD merely because they have the right names. Their default smoothing/seed semantics differ from this profile.

<a id="b-04"></a>
## B-04. Formula and warm-up registry

Let `x_t` be the current value and `n` the period.

### SMA

```text
SMA_t = sum(x[t-n+1 : t+1]) / n
```

First output index on clean data: `n - 1`.

### SMA-seeded EMA

```text
alpha = 2 / (n + 1)
EMA_(n-1) = mean(x_0 ... x_(n-1))
EMA_t = EMA_(t-1) + alpha * (x_t - EMA_(t-1))
```

### Wilder RMA / SMMA

```text
RMA_seed = mean(first n valid values)
RMA_t = (RMA_(t-1) * (n - 1) + x_t) / n
```

### True range and ATR

```text
TR_t = max(high_t - low_t,
           abs(high_t - close_(t-1)),
           abs(low_t - close_(t-1)))
ATR = WilderRMA(TR, n)
```

With the canonical previous-close requirement, first ATR index on clean data is `n`.

### RSI

```text
delta_t = close_t - close_(t-1)
gain_t = max(delta_t, 0)
loss_t = max(-delta_t, 0)
avg_gain = WilderRMA(gain, n)
avg_loss = WilderRMA(loss, n)
RS = avg_gain / avg_loss
RSI = 100 - 100 / (1 + RS)
```

Special cases: if average gain and loss are both zero, RSI is `50`; if loss is zero and gain is positive, RSI is `100`.

### Bollinger Bands

```text
middle = SMA(close, n)
std = sqrt(mean(close^2, n) - middle^2)   # population std
upper = middle + k * std
lower = middle - k * std
percent_b = (close - lower) / (upper - lower)
bandwidth = (upper - lower) / middle
```

### MACD

```text
macd = EMA(close, fast) - EMA(close, slow)
signal = EMA(macd, signal_period)
histogram = macd - signal
```

For `12/26/9` with seeded EMAs, first histogram index is normally `33` on clean data.

### Fast stochastic

```text
lowest = rolling_min(low, k_period)
highest = rolling_max(high, k_period)
percent_k = 100 * (close - lowest) / (highest - lowest)
percent_d = SMA(percent_k, d_period)
```

Flat range policy must be explicit. The canonical safe behavior is `NaN` when `highest == lowest`, rather than inventing momentum.

### Donchian breakout

```text
upper_t = max(high[t-n : t])     # excludes high_t
lower_t = min(low[t-n : t])      # excludes low_t
long_breakout_t = close_t > upper_t
short_breakout_t = close_t < lower_t
```

Including `high_t` while checking `close_t > upper_t` can make the rule impossible; including current `close_t` in a close-based channel can create a self-reference. Prior-bar channels are the default.

### Warm-up summary

| Indicator | Earliest clean-data output index |
|---|---:|
| SMA / seeded EMA, period `n` | `n - 1` |
| RSI, period `n` | `n` |
| ATR, period `n`, previous-close TR | `n` |
| Bollinger, period `n` | `n - 1` |
| Fast stochastic `%K`, period `n` | `n - 1` |
| Fast stochastic `%D`, `n` and `d` | `n + d - 2` |
| Prior-bar Donchian, period `n` | `n` |
| MACD histogram, fast/slow/signal | `(slow - 1) + (signal - 1)` |

The strategy MUST let the engine's minimum-period behavior or explicit NaNs suppress trading during warm-up. Do not fill warm-up values with zero.

<a id="b-05"></a>
## B-05. Cross-engine semantic hazards

| Name | Backtrader default | VectorBT default | Required action |
|---|---|---|---|
| EMA | SMA-seeded exponential smoothing | `MA(..., ewm=True)` uses pandas-style span recursion | Use canonical custom VectorBT EMA for parity |
| RSI | Wilder/SMMA | `RSI(..., ewm=False)` uses simple averages; `ewm=True` is ordinary EMA, not Wilder | Use custom Wilder RSI for parity |
| ATR | Wilder/SMMA | `ATR(..., ewm=True)` is ordinary EMA smoothing | Use custom Wilder ATR for parity |
| MACD | EMA for fast, slow, and signal | Defaults all moving averages to simple unless flags set; EWM seed differs | Use canonical custom VectorBT MACD for parity |
| Stochastic | `Stochastic` means slow; `StochasticFast` is fast | Native `STOCH` is raw `%K` plus one `%D` smoothing | Resolve exact variant explicitly |
| Bollinger outputs | `.mid`, `.top`, `.bot` | `.middle`, `.upper`, `.lower` | Never guess output names |
| MACD histogram | `MACDHisto(...).histo` | `MACD(...).hist` computed property | Use exact object/property |
| ADX/DMI | `ADX` only has `.adx`; `DMI` includes DI lines | No native ADX/DMI | Use verified integration or custom implementation |
| OBV | No core built-in | Native `OBV` | Custom Backtrader indicator or optional TA-Lib |
| VWAP | No core built-in | No native built-in | Custom implementation or verified optional integration |
| Supertrend | No core built-in | No native built-in | Custom stateful implementation |

**Session-anchored candle rules (HARD RULE - proven zero-trade bug).** Bars in
every feed are UTC-aligned. A rule like "the 9:00 PM New York H4 candle" must
NEVER be coded as a local-open-hour equality (`local_open.hour == 21`): H4
bars open at 00/04/08/12/16/20 UTC, which in New York is 20:00/00:00/04:00/
08:00/12:00/16:00 - the check structurally never matches and the strategy
produces zero trades while looking correct. Select the bar whose
[open, open+period) interval CONTAINS the stated local time after timezone
conversion (`btl.session` helpers handle tz+DST), and self-verify during
generation that the reference-candle detector fires a nonzero count over the
data before relying on it.
