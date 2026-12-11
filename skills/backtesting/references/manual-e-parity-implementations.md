# Part E - BacktestLoop canonical parity implementations

<!-- Generated file: one part of the BacktestLoop engine manual. -->

## Contents

- [E-01. When to use the parity layer](#e-01)
- [E-02. Reusable VectorBT canonical indicator module](#e-02)
- [E-03. Canonical strategy examples in VectorBT](#e-03)
- [E-04. Parity fixture requirements](#e-04)

<a id="e-01"></a>
## E-01. When to use the parity layer

Use this section when the same natural-language strategy must mean the same calculation in both engines. Under `BTL_CANONICAL_V1`:

| Concept | Backtrader implementation | VectorBT implementation |
|---|---|---|
| SMA | `bt.ind.SMA` | `vbt.MA.run(..., ewm=False)` |
| EMA | `bt.ind.EMA` | `BTLSeededEMA` below |
| Wilder RMA | `bt.ind.SMMA` | `_rma_2d_nb` / custom factory |
| RSI | `bt.ind.RSI_Safe` | `BTLWilderRSI` |
| ATR | `bt.ind.ATR` | `BTLWilderATR` |
| MACD | `bt.ind.MACDHisto` | `BTLMACD` |
| Bollinger | `bt.ind.BollingerBands` | `vbt.BBANDS(..., ewm=False, alpha=...)` |
| Fast stochastic | `bt.ind.StochasticFast(..., movav=bt.ind.SMA)` | `vbt.STOCH(..., d_ewm=False)` |
| DMI/ADX | `bt.ind.DMI` | `BTLDMI` |
| OBV | custom `OnBalanceVolume` | `vbt.OBV` |
| Donchian prior-bar | custom `DonchianChannel` | `BTLDonchian` or pandas rolling |
| Supertrend | custom `SuperTrend` | `BTLSuperTrend` |

The parity code was designed for two-dimensional, contiguous OHLC arrays. Internal `NaN` runs reset recursive state. For sparse multi-asset datasets, decide whether reset, pause, or externally masked state is desired before using it unchanged.

<a id="e-02"></a>
## E-02. Reusable VectorBT canonical indicator module

```python
from __future__ import annotations

import numpy as np
import vectorbt as vbt
from numba import njit


@njit
def _rma_2d_nb(values: np.ndarray, window: int) -> np.ndarray:
    """SMA-seeded Wilder moving average for a 2D float array."""
    out = np.full(values.shape, np.nan, dtype=np.float64)
    rows, columns = values.shape
    for column in range(columns):
        count = 0
        total = 0.0
        previous = np.nan
        for i in range(rows):
            value = values[i, column]
            if np.isnan(value):
                count = 0
                total = 0.0
                previous = np.nan
                continue
            if count < window:
                total += value
                count += 1
                if count == window:
                    previous = total / window
                    out[i, column] = previous
            else:
                previous = (previous * (window - 1) + value) / window
                out[i, column] = previous
    return out


@njit
def _seeded_ema_2d_nb(values: np.ndarray, window: int) -> np.ndarray:
    """EMA with alpha=2/(window+1) and an initial SMA seed."""
    out = np.full(values.shape, np.nan, dtype=np.float64)
    rows, columns = values.shape
    alpha = 2.0 / (window + 1.0)
    for column in range(columns):
        count = 0
        total = 0.0
        previous = np.nan
        for i in range(rows):
            value = values[i, column]
            if np.isnan(value):
                count = 0
                total = 0.0
                previous = np.nan
                continue
            if count < window:
                total += value
                count += 1
                if count == window:
                    previous = total / window
                    out[i, column] = previous
            else:
                previous = previous + alpha * (value - previous)
                out[i, column] = previous
    return out


@njit
def _true_range_2d_nb(
    high: np.ndarray,
    low: np.ndarray,
    close: np.ndarray,
) -> np.ndarray:
    """Previous-close true range; first bar after a reset is undefined."""
    out = np.full(close.shape, np.nan, dtype=np.float64)
    rows, columns = close.shape
    for column in range(columns):
        previous_close = np.nan
        for i in range(rows):
            current_high = high[i, column]
            current_low = low[i, column]
            current_close = close[i, column]
            if (
                np.isnan(current_high)
                or np.isnan(current_low)
                or np.isnan(current_close)
            ):
                previous_close = np.nan
                continue
            if not np.isnan(previous_close):
                out[i, column] = max(
                    current_high - current_low,
                    abs(current_high - previous_close),
                    abs(current_low - previous_close),
                )
            previous_close = current_close
    return out


@njit
def _wilder_atr_2d_nb(
    high: np.ndarray,
    low: np.ndarray,
    close: np.ndarray,
    window: int,
) -> np.ndarray:
    return _rma_2d_nb(_true_range_2d_nb(high, low, close), window)


@njit
def _wilder_rsi_2d_nb(close: np.ndarray, window: int) -> np.ndarray:
    out = np.full(close.shape, np.nan, dtype=np.float64)
    rows, columns = close.shape
    for column in range(columns):
        previous_close = np.nan
        count = 0
        sum_gain = 0.0
        sum_loss = 0.0
        average_gain = np.nan
        average_loss = np.nan

        for i in range(rows):
            current_close = close[i, column]
            if np.isnan(current_close):
                previous_close = np.nan
                count = 0
                sum_gain = 0.0
                sum_loss = 0.0
                average_gain = np.nan
                average_loss = np.nan
                continue
            if np.isnan(previous_close):
                previous_close = current_close
                continue

            delta = current_close - previous_close
            gain = max(delta, 0.0)
            loss = max(-delta, 0.0)

            if count < window:
                sum_gain += gain
                sum_loss += loss
                count += 1
                if count == window:
                    average_gain = sum_gain / window
                    average_loss = sum_loss / window
            else:
                average_gain = (average_gain * (window - 1) + gain) / window
                average_loss = (average_loss * (window - 1) + loss) / window

            if count == window:
                if average_loss == 0.0:
                    out[i, column] = 50.0 if average_gain == 0.0 else 100.0
                else:
                    relative_strength = average_gain / average_loss
                    out[i, column] = 100.0 - 100.0 / (1.0 + relative_strength)
            previous_close = current_close
    return out


@njit
def _seeded_macd_2d_nb(
    close: np.ndarray,
    fast_window: int,
    slow_window: int,
    signal_window: int,
):
    fast = _seeded_ema_2d_nb(close, fast_window)
    slow = _seeded_ema_2d_nb(close, slow_window)
    macd = fast - slow
    signal = _seeded_ema_2d_nb(macd, signal_window)
    histogram = macd - signal
    return macd, signal, histogram


@njit
def _dmi_2d_nb(
    high: np.ndarray,
    low: np.ndarray,
    close: np.ndarray,
    window: int,
):
    rows, columns = close.shape
    true_range = np.full(close.shape, np.nan, dtype=np.float64)
    plus_dm = np.full(close.shape, np.nan, dtype=np.float64)
    minus_dm = np.full(close.shape, np.nan, dtype=np.float64)

    for column in range(columns):
        for i in range(1, rows):
            if (
                np.isnan(high[i, column])
                or np.isnan(low[i, column])
                or np.isnan(close[i, column])
                or np.isnan(high[i - 1, column])
                or np.isnan(low[i - 1, column])
                or np.isnan(close[i - 1, column])
            ):
                continue

            previous_close = close[i - 1, column]
            true_range[i, column] = max(
                high[i, column] - low[i, column],
                abs(high[i, column] - previous_close),
                abs(low[i, column] - previous_close),
            )
            up_move = high[i, column] - high[i - 1, column]
            down_move = low[i - 1, column] - low[i, column]
            plus_dm[i, column] = (
                up_move if up_move > down_move and up_move > 0.0 else 0.0
            )
            minus_dm[i, column] = (
                down_move if down_move > up_move and down_move > 0.0 else 0.0
            )

    atr = _rma_2d_nb(true_range, window)
    average_plus_dm = _rma_2d_nb(plus_dm, window)
    average_minus_dm = _rma_2d_nb(minus_dm, window)
    plus_di = 100.0 * average_plus_dm / atr
    minus_di = 100.0 * average_minus_dm / atr

    dx = np.full(close.shape, np.nan, dtype=np.float64)
    for column in range(columns):
        for i in range(rows):
            denominator = plus_di[i, column] + minus_di[i, column]
            if np.isnan(denominator):
                continue
            if denominator == 0.0:
                dx[i, column] = 0.0
            else:
                dx[i, column] = (
                    100.0
                    * abs(plus_di[i, column] - minus_di[i, column])
                    / denominator
                )
    adx = _rma_2d_nb(dx, window)
    return adx, plus_di, minus_di


@njit
def _prior_donchian_2d_nb(
    high: np.ndarray,
    low: np.ndarray,
    window: int,
):
    upper = np.full(high.shape, np.nan, dtype=np.float64)
    lower = np.full(low.shape, np.nan, dtype=np.float64)
    rows, columns = high.shape

    for column in range(columns):
        for i in range(window, rows):
            highest = high[i - window, column]
            lowest = low[i - window, column]
            valid = not np.isnan(highest) and not np.isnan(lowest)
            for j in range(i - window + 1, i):
                current_high = high[j, column]
                current_low = low[j, column]
                if np.isnan(current_high) or np.isnan(current_low):
                    valid = False
                    break
                highest = max(highest, current_high)
                lowest = min(lowest, current_low)
            if valid:
                upper[i, column] = highest
                lower[i, column] = lowest
    return upper, lower


@njit
def _supertrend_2d_nb(
    high: np.ndarray,
    low: np.ndarray,
    close: np.ndarray,
    window: int,
    multiplier: float,
):
    atr = _wilder_atr_2d_nb(high, low, close, window)
    supertrend = np.full(close.shape, np.nan, dtype=np.float64)
    direction = np.full(close.shape, np.nan, dtype=np.float64)
    final_upper = np.full(close.shape, np.nan, dtype=np.float64)
    final_lower = np.full(close.shape, np.nan, dtype=np.float64)
    rows, columns = close.shape

    for column in range(columns):
        seeded = False
        previous_upper = np.nan
        previous_lower = np.nan
        previous_supertrend = np.nan
        previous_close = np.nan

        for i in range(rows):
            if (
                np.isnan(atr[i, column])
                or np.isnan(high[i, column])
                or np.isnan(low[i, column])
                or np.isnan(close[i, column])
            ):
                seeded = False
                previous_upper = np.nan
                previous_lower = np.nan
                previous_supertrend = np.nan
                previous_close = np.nan
                continue

            midpoint = (high[i, column] + low[i, column]) / 2.0
            basic_upper = midpoint + multiplier * atr[i, column]
            basic_lower = midpoint - multiplier * atr[i, column]

            if not seeded:
                current_upper = basic_upper
                current_lower = basic_lower
                current_supertrend = (
                    current_upper
                    if close[i, column] <= current_upper
                    else current_lower
                )
                seeded = True
            else:
                current_upper = (
                    basic_upper
                    if basic_upper < previous_upper or previous_close > previous_upper
                    else previous_upper
                )
                current_lower = (
                    basic_lower
                    if basic_lower > previous_lower or previous_close < previous_lower
                    else previous_lower
                )
                if previous_supertrend == previous_upper:
                    current_supertrend = (
                        current_upper
                        if close[i, column] <= current_upper
                        else current_lower
                    )
                else:
                    current_supertrend = (
                        current_lower
                        if close[i, column] >= current_lower
                        else current_upper
                    )

            final_upper[i, column] = current_upper
            final_lower[i, column] = current_lower
            supertrend[i, column] = current_supertrend
            direction[i, column] = (
                1.0 if close[i, column] > current_supertrend else -1.0
            )

            previous_upper = current_upper
            previous_lower = current_lower
            previous_supertrend = current_supertrend
            previous_close = close[i, column]

    return supertrend, direction, final_upper, final_lower


BTLSeededEMA = vbt.IndicatorFactory(
    class_name="BTLSeededEMA",
    short_name="btl_ema",
    input_names=["close"],
    param_names=["window"],
    output_names=["ema"],
).from_apply_func(_seeded_ema_2d_nb)

BTLWilderRSI = vbt.IndicatorFactory(
    class_name="BTLWilderRSI",
    short_name="btl_rsi",
    input_names=["close"],
    param_names=["window"],
    output_names=["rsi"],
).from_apply_func(_wilder_rsi_2d_nb)

BTLWilderATR = vbt.IndicatorFactory(
    class_name="BTLWilderATR",
    short_name="btl_atr",
    input_names=["high", "low", "close"],
    param_names=["window"],
    output_names=["atr"],
).from_apply_func(_wilder_atr_2d_nb)

BTLMACD = vbt.IndicatorFactory(
    class_name="BTLMACD",
    short_name="btl_macd",
    input_names=["close"],
    param_names=["fast_window", "slow_window", "signal_window"],
    output_names=["macd", "signal", "hist"],
).from_apply_func(_seeded_macd_2d_nb)

BTLDMI = vbt.IndicatorFactory(
    class_name="BTLDMI",
    short_name="btl_dmi",
    input_names=["high", "low", "close"],
    param_names=["window"],
    output_names=["adx", "plus_di", "minus_di"],
).from_apply_func(_dmi_2d_nb)

BTLDonchian = vbt.IndicatorFactory(
    class_name="BTLDonchian",
    short_name="btl_dc",
    input_names=["high", "low"],
    param_names=["window"],
    output_names=["upper", "lower"],
).from_apply_func(_prior_donchian_2d_nb)

BTLSuperTrend = vbt.IndicatorFactory(
    class_name="BTLSuperTrend",
    short_name="btl_st",
    input_names=["high", "low", "close"],
    param_names=["window", "multiplier"],
    output_names=["supertrend", "direction", "final_upper", "final_lower"],
).from_apply_func(_supertrend_2d_nb)
```

**In BacktestLoop there is no shared indicator module in the strategy sandbox - paste the kernels you actually use directly into the strategy file** (only the ones the strategy needs, with these exact names and formulas; do not rename or "improve" them per strategy). Keep the decorators as plain `@njit` - `cache=True` requires a real importable file locator and can raise `RuntimeError: no locator available` in the sandboxed strategy runtime. Do not rewrite the formulas; copy them verbatim.

Also note: for one parameter set, most of these concepts are equally correct in plain pandas ([D-16](manual-d-vectorbt.md#d-16), [F-02](manual-f-indicator-recipes.md#f-02)) with far less code. Reach for the Numba kernels when you need Wilder/seeded parity with Backtrader or genuine prior-output recursion (Supertrend); reach for pandas when you just need a working indicator.

<a id="e-03"></a>
## E-03. Canonical strategy examples in VectorBT

### EMA crossover matching Backtrader

```python
def signals(data, params):
    primary = data["primary"]
    close = primary["close"]
    fast = BTLSeededEMA.run(close, window=params.get("fast", 20))
    slow = BTLSeededEMA.run(close, window=params.get("slow", 50))
    entries = fast.ema_crossed_above(slow.ema)
    exits = fast.ema_crossed_below(slow.ema)
    return entries, exits
```

(The `BTLSeededEMA` factory and its `_seeded_ema_2d_nb` kernel from [E-02](#e-02) must be pasted into the same file, above `signals()`.)

### Wilder RSI mean reversion matching `bt.ind.RSI_Safe`

```python
rsi = BTLWilderRSI.run(close, window=14)
raw_entries = rsi.rsi_crossed_below(30.0)
raw_exits = rsi.rsi_crossed_above(50.0)
```

### MACD matching `bt.ind.MACDHisto`

```python
macd = BTLMACD.run(
    close,
    fast_window=12,
    slow_window=26,
    signal_window=9,
)
raw_entries = macd.macd_crossed_above(macd.signal)
raw_exits = macd.macd_crossed_below(macd.signal)
histogram = macd.hist
```

### DMI trend filter matching `bt.ind.DMI`

```python
dmi = BTLDMI.run(high, low, close, window=14)
trend_up = (dmi.plus_di > dmi.minus_di) & (dmi.adx > 25.0)
trend_down = (dmi.minus_di > dmi.plus_di) & (dmi.adx > 25.0)
raw_entries = trend_up & ~trend_up.shift(1, fill_value=False)
raw_exits = trend_down & ~trend_down.shift(1, fill_value=False)
```

### Prior-bar Donchian breakout

```python
entry_channel = BTLDonchian.run(high, low, window=20)
exit_channel = BTLDonchian.run(high, low, window=10)
raw_entries = close > entry_channel.upper
raw_exits = close < exit_channel.lower
```

### Supertrend reversal

```python
supertrend = BTLSuperTrend.run(
    high,
    low,
    close,
    window=10,
    multiplier=3.0,
)
raw_long_entries = (supertrend.direction > 0) & (supertrend.direction.shift(1) < 0)
raw_long_exits = (supertrend.direction < 0) & (supertrend.direction.shift(1) > 0)
```

For a long/short Supertrend strategy in the platform `signals()` path, use **level-persistent** signals plus a signed size series (see the runner semantics in [D-05](manual-d-vectorbt.md#d-05) - entries fire only when flat, exits close everything, and a reversal's opposite entry executes one bar after the exit because entry-when-flat is checked before exit):

```python
def signals(data, params):
    df = data["primary"]
    st = BTLSuperTrend.run(
        df["high"], df["low"], df["close"],
        window=params.get("window", 10),
        multiplier=params.get("multiplier", 3.0),
    )
    up = st.direction > 0                        # level signals: true for the whole regime
    down = st.direction < 0

    entries = (up | down).fillna(False).astype(bool)      # want a position in every regime
    exits = pd.Series(False, index=df.index)
    exits |= (up & down.shift(1).fillna(False))           # regime flipped -> close, then re-enter
    exits |= (down & up.shift(1).fillna(False))

    qty = float(params.get("size", 1))
    size = pd.Series(qty, index=df.index).where(up, -qty) # negative size at short entries
    return entries, exits, size
```

If exact same-bar reversal semantics (`upon_opposite_entry="close"`) are a hard requirement, that is a `build_portfolio` escape-hatch case.

<a id="e-04"></a>
## E-04. Parity fixture requirements

Every canonical indicator should have a permanent fixture containing:

- monotonically rising prices;
- monotonically falling prices;
- flat prices;
- a price gap;
- alternating gains/losses;
- at least one internal missing-data segment if supported;
- enough bars for full warm-up;
- more than one asset column.

Compare only overlapping non-NaN values:

```python
import numpy as np
import pandas as pd


def assert_series_close(
    left: pd.Series,
    right: pd.Series,
    *,
    rtol: float = 1e-10,
    atol: float = 1e-10,
) -> None:
    aligned = pd.concat([left.rename("left"), right.rename("right")], axis=1).dropna()
    if aligned.empty:
        raise AssertionError("No overlapping non-NaN values to compare")
    np.testing.assert_allclose(
        aligned["left"].to_numpy(),
        aligned["right"].to_numpy(),
        rtol=rtol,
        atol=atol,
    )
```

The validated fixture used while preparing this manual produced matching final values, to floating-point precision, for seeded EMA, Wilder RSI, Wilder ATR, Bollinger Bands, seeded MACD, DMI/ADX, prior-bar Donchian, and Supertrend across the two target engines.
