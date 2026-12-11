# Part F - Cross-engine indicator support and implementation recipes

<!-- Generated file: one part of the BacktestLoop engine manual. -->

## Contents

- [F-01. Common indicator support matrix](#f-01)
- [F-02. Vectorized recipes for common non-native indicators](#f-02)
- [F-03. Multi-timeframe VectorBT without lookahead](#f-03)
- [F-04. Pairs and spread strategies](#f-04)
- [F-05. Custom-indicator decision tree](#f-05)

<a id="f-01"></a>
## F-01. Common indicator support matrix

"Optional" means capability exists only if a third-party dependency is present and runtime discovery succeeds. "Custom" points to a documented formula or implementation route; it does not permit guessing a class.

| Indicator/concept | Backtrader core | VectorBT native | Preferred BacktestLoop route |
|---|---|---|---|
| SMA | `MovingAverageSimple` / `SMA` | `MA(..., ewm=False)` | Native in both |
| EMA | `ExponentialMovingAverage` / `EMA` | `MA(..., ewm=True)` | Canonical: Backtrader native + `BTLSeededEMA` |
| Wilder RMA/SMMA | `SmoothedMovingAverage` / `SMMA` | None | Canonical custom `_rma_2d_nb` |
| WMA | `WeightedMovingAverage` | None | Backtrader native; VectorBT TA-Lib `WMA` or custom |
| DEMA | `DoubleExponentialMovingAverage` | None | Backtrader native; VectorBT TA-Lib/custom |
| TEMA | `TripleExponentialMovingAverage` | None | Backtrader native; VectorBT TA-Lib/custom |
| HMA | `HullMovingAverage` | None | Backtrader native; VectorBT custom/pandas-ta |
| KAMA/adaptive MA | `AdaptiveMovingAverage` | None | Backtrader native; VectorBT TA-Lib `KAMA`/custom |
| ZLEMA | `ZeroLagExponentialMovingAverage` | None | Backtrader native; VectorBT custom |
| Dickson MA | `DicksonMovingAverage` | None | Backtrader native; custom only when explicitly requested |
| Bollinger Bands | `BollingerBands` | `BBANDS` | Native with explicit period/deviation/smoothing |
| Bollinger %B | `BollingerBandsPct` | `BBANDS.percent_b` | Native; verify line/property names |
| Standard deviation | `StandardDeviation` / `StdDev` | `MSTD` | Native, `ddof=0` profile |
| Mean deviation | `MeanDeviation` | None | Backtrader native; VectorBT rolling custom |
| RSI Wilder | `RSI`, preferably `RSI_Safe` | None with exact Wilder semantics | `BTLWilderRSI` |
| RSI Cutler/SMA | `RSI_SMA` | `RSI(..., ewm=False)` | Native mapping; verify safe flat-range behavior |
| RSI EMA | `RSI_EMA` | `RSI(..., ewm=True)` | Native mapping, but initialization can differ |
| Relative Momentum Index | `RelativeMomentumIndex` | None | Backtrader native; VectorBT custom |
| Laguerre RSI | `LaguerreRSI` | None | Backtrader native; VectorBT custom |
| MACD | `MACD` / `MACDHisto` | `MACD` | Canonical: `BTLMACD`; native only for engine profile |
| PPO | `PercentagePriceOscillator` | None | Backtrader native; VectorBT TA-Lib `PPO`/custom |
| APO/price oscillator | `PriceOscillator` / related aliases | None | Backtrader native; VectorBT TA-Lib/custom |
| Momentum | `Momentum` | None | Backtrader native; VectorBT `close-close.shift(n)` |
| Momentum oscillator | `MomentumOscillator` | None | Backtrader native; VectorBT custom |
| ROC fraction | `RateOfChange` | None | Explicit fraction custom |
| ROC percentage points | `RateOfChange100` | None | `(close/close.shift(n)-1)*100` |
| Fast stochastic | `StochasticFast` | `STOCH` | Native with SMA `%D` |
| Slow/full stochastic | `Stochastic`, `StochasticFull` | None | Backtrader native; VectorBT compose additional smoothing |
| Williams %R | `WilliamsR` | None | Backtrader native; VectorBT TA-Lib `WILLR`/custom |
| Ultimate oscillator | `UltimateOscillator` | None | Backtrader native; VectorBT TA-Lib/custom |
| True Strength Index | `TrueStrengthIndicator` | None | Backtrader native; VectorBT custom/verified integration |
| CCI | `CommodityChannelIndex` | None | Backtrader native; VectorBT TA-Lib `CCI`/custom |
| Aroon | `AroonUp`, `AroonDown`, `AroonUpDown`, `AroonOscillator` | None | Backtrader native; VectorBT TA-Lib/custom |
| ADX | `ADX` | None | Canonical `BTLDMI.adx` or TA-Lib after verification |
| +DI/-DI | `DI`, `DMI`, `PlusDI`, `MinusDI` | None | Canonical `BTLDMI` |
| Vortex | `Vortex` | None | Backtrader native; VectorBT custom |
| True range | `TrueRange` / `TR` | the `tr` output of `ATR` | Canonical previous-close implementation |
| ATR Wilder | `ATR` | No exact native Wilder default | `BTLWilderATR` |
| Detrended Price Oscillator | `DetrendedPriceOscillator` | None | Backtrader native; VectorBT custom |
| Awesome Oscillator | `AwesomeOscillator` | None | Backtrader native; VectorBT custom |
| Acceleration/Deceleration | `AccelerationDecelerationOscillator` | None | Backtrader native; VectorBT custom |
| Pretty Good Oscillator | `PrettyGoodOscillator` | None | Backtrader native; VectorBT custom |
| Know Sure Thing | `KnowSureThing` | None | Backtrader native; VectorBT custom/integration |
| Ichimoku | `Ichimoku` | None | Backtrader native; VectorBT pandas/custom |
| Parabolic SAR | `ParabolicSAR` | None | Backtrader native; VectorBT TA-Lib `SAR`/custom |
| Pivot points | `PivotPoint`, `FibonacciPivotPoint`, `DemarkPivotPoint` | None | Backtrader native; VectorBT resample/custom |
| Heikin-Ashi | `HeikinAshi` | None | Backtrader native; VectorBT custom recursive transform |
| Highest/lowest | `Highest`, `Lowest` | No named indicator | pandas rolling max/min |
| Percent rank | `PercentRank` | No named indicator | pandas rolling apply/custom Numba |
| OBV | No core built-in | `OBV` | Custom Backtrader + native VectorBT |
| Williams Accumulation/Distribution | `WilliamsAD` | None | Do not confuse with Chaikin ADL |
| Chaikin ADL | No core built-in | No native | TA-Lib `AD` or custom |
| Chaikin Money Flow | No core built-in | No native | Custom formula |
| Money Flow Index | No core built-in | No native | TA-Lib `MFI` or custom |
| Rolling VWAP | No core built-in | No native | Tested custom/pandas formula |
| Session VWAP | No core built-in | No native | Stateful Backtrader / grouped pandas |
| Donchian channel | No core built-in | No native | Tested prior-bar custom |
| Keltner channel | No core built-in | No native | Compose EMA + canonical ATR |
| Supertrend | No core built-in | No native | Tested custom in both |
| Rolling z-score | No dedicated core class | No native | Compose mean/std or pandas rolling |
| Rolling OLS/beta | `OLS_BetaN`, `OLS_Slope_InterceptN`, `OLS_TransformationN` | No native indicator | Backtrader native or rolling regression/custom |
| Cointegration statistic | `CointN` | No native indicator | Backtrader native or statsmodels/custom |
| Hurst exponent | `HurstExponent` | No native indicator | Backtrader native or custom |
| Cross above/below | `CrossOver`, `CrossUp`, `CrossDown` | generated `*_crossed_above/below` helpers | Native exact helper names |

<a id="f-02"></a>
## F-02. Vectorized recipes for common non-native indicators

These pandas recipes are appropriate for one parameter set. Wrap them in `IndicatorFactory` only when named outputs or parameter grids justify the extra abstraction.

### Weighted moving average

```python
import numpy as np


def weighted_moving_average(series: pd.Series, window: int) -> pd.Series:
    weights = np.arange(1.0, window + 1.0)
    denominator = weights.sum()
    return series.rolling(window, min_periods=window).apply(
        lambda values: float(np.dot(values, weights) / denominator),
        raw=True,
    )
```

### Hull moving average

```python
def hull_moving_average(series: pd.Series, window: int) -> pd.Series:
    half = max(1, window // 2)
    root = max(1, int(np.sqrt(window)))
    raw = 2.0 * weighted_moving_average(series, half) - weighted_moving_average(series, window)
    return weighted_moving_average(raw, root)
```

### ROC and momentum

```python
momentum = close - close.shift(10)
roc_fraction = close / close.shift(10) - 1.0
roc_percent = roc_fraction * 100.0
```

### Williams %R

```python
window = 14
highest = high.rolling(window, min_periods=window).max()
lowest = low.rolling(window, min_periods=window).min()
williams_r = -100.0 * (highest - close) / (highest - lowest).replace(0, np.nan)
```

### CCI

```python
window = 20
typical = (high + low + close) / 3.0
mean = typical.rolling(window, min_periods=window).mean()
mean_deviation = typical.rolling(window, min_periods=window).apply(
    lambda values: np.mean(np.abs(values - np.mean(values))),
    raw=True,
)
cci = (typical - mean) / (0.015 * mean_deviation.replace(0, np.nan))
```

### Keltner channel under canonical profile

```python
middle = BTLSeededEMA.run(close, window=20).ema
atr = BTLWilderATR.run(high, low, close, window=10).atr
upper = middle + 2.0 * atr
lower = middle - 2.0 * atr
```

"Keltner Channel" has multiple published versions. Record source price, EMA period, ATR period, and multiplier.

### Chaikin Accumulation/Distribution Line

```python
range_ = (high - low).replace(0, np.nan)
money_flow_multiplier = ((close - low) - (high - close)) / range_
money_flow_volume = money_flow_multiplier.fillna(0.0) * volume
adl = money_flow_volume.cumsum()
```

### Chaikin Money Flow

```python
window = 20
cmf = (
    money_flow_volume.rolling(window, min_periods=window).sum()
    / volume.rolling(window, min_periods=window).sum().replace(0, np.nan)
)
```

### Money Flow Index

```python
window = 14
typical = (high + low + close) / 3.0
raw_money_flow = typical * volume
direction = typical.diff()
positive = raw_money_flow.where(direction > 0, 0.0)
negative = raw_money_flow.where(direction < 0, 0.0).abs()
positive_sum = positive.rolling(window, min_periods=window).sum()
negative_sum = negative.rolling(window, min_periods=window).sum()
ratio = positive_sum / negative_sum.replace(0, np.nan)
mfi = 100.0 - 100.0 / (1.0 + ratio)
mfi = mfi.mask((negative_sum == 0) & (positive_sum > 0), 100.0)
mfi = mfi.mask((negative_sum == 0) & (positive_sum == 0), 50.0)
```

### Ichimoku components

```python
tenkan_period = 9
kijun_period = 26
senkou_b_period = 52
displacement = 26

tenkan = (
    high.rolling(tenkan_period).max() + low.rolling(tenkan_period).min()
) / 2.0
kijun = (
    high.rolling(kijun_period).max() + low.rolling(kijun_period).min()
) / 2.0
senkou_a = ((tenkan + kijun) / 2.0).shift(displacement)
senkou_b = (
    (high.rolling(senkou_b_period).max() + low.rolling(senkou_b_period).min())
    / 2.0
).shift(displacement)
chikou = close.shift(-displacement)  # plotting-only future placement
```

`chikou` is shifted backward for visualization and MUST NOT be used as though future close values were known at the historical decision timestamp. Build trading logic from information-time-aligned series, not plotted placement.

<a id="f-03"></a>
## F-03. Multi-timeframe VectorBT without lookahead

**Platform note:** the first choice in BacktestLoop is to request the higher timeframe as an **additional source** on the job (e.g. primary `AAPL_1m` plus `AAPL_1d`) and combine via `data["AAPL_1d"]` with `.reindex(primary.index).ffill()` ([D-17](manual-d-vectorbt.md#d-17)) - the platform then supplies real completed HTF bars. Resample inside `signals()` only when a suitable HTF feed is not available.

The safe principle is to timestamp every higher-timeframe value at the moment it becomes known, then forward-fill only after that timestamp.

```python
# Example assumes timestamps and daily session boundaries are already correct.
daily_close = close.resample("1D", label="right", closed="right").last().dropna()
daily_ema = BTLSeededEMA.run(daily_close, window=100).ema

# A daily value labeled at the completed day boundary becomes available from there onward.
daily_ema_on_intraday = daily_ema.reindex(close.index, method="ffill")
higher_timeframe_bullish = close > daily_ema_on_intraday
```

Do not calculate daily close from all intraday bars and merge it backward into rows earlier in that day. Exchange calendars, half days, daylight-saving changes, and overnight sessions require a session-aware resampling key.

<a id="f-04"></a>
## F-04. Pairs and spread strategies

A rolling hedge-ratio/z-score research calculation:

```python
log_a = np.log(close_a)
log_b = np.log(close_b)
window = 60

covariance = log_a.rolling(window).cov(log_b)
variance_b = log_b.rolling(window).var(ddof=0)
beta = covariance / variance_b.replace(0, np.nan)
spread = log_a - beta * log_b
spread_mean = spread.rolling(window).mean()
spread_std = spread.rolling(window).std(ddof=0)
zscore = (spread - spread_mean) / spread_std.replace(0, np.nan)

enter_long_spread = zscore < -2.0   # long A, short beta units of B
enter_short_spread = zscore > 2.0  # short A, long beta units of B
exit_spread = zscore.abs() < 0.5
```

A two-leg spread is one portfolio decision. Do not simulate each leg as an independent all-in `from_signals` column and call the result a hedged pair. Use shared cash and explicit leg sizes through `from_orders` or `from_order_func`, or use Backtrader with synchronized feeds and coordinated orders. Define beta sign, notional normalization, rebalance policy, and what happens if one leg cannot fill.

<a id="f-05"></a>
## F-05. Custom-indicator decision tree

```text
Can the indicator be expressed with rolling/ewm/arithmetic pandas operations?
  yes -> use plain aligned pandas first
  no  -> does it require prior output state?
          no  -> vectorized NumPy or IndicatorFactory apply function
          yes -> Numba loop / Backtrader stateful Indicator

Will parameters be swept across many combinations?
  yes -> IndicatorFactory or precomputed cache
  no  -> keep the simplest callable/Series implementation

Is a verified optional library already available and semantically correct?
  yes -> wrapper is allowed after introspection and fixture test
  no  -> use the documented custom route
```

The agent should not spend minutes searching for an imaginary built-in when the support matrix already says "custom." It should instantiate the approved template, fill explicit parameters, and run the fixture.
