# Appendix A - Backtrader exact indicator registry

<!-- Generated file: one part of the BacktestLoop engine manual. -->

This registry is generated from the official Backtrader indicator-reference names and introspected against the runtime's **Backtrader 1.9.78 build 123** package. It is a symbol-resolution aid, not permission to instantiate every row blindly. Several rows are bases, mix-ins, helpers, line operations, or statistical wrappers rather than ordinary end-user indicators.

Rules for using this table:

1. Resolve the exact class or alias at runtime before generating code.
2. Use the listed output line names; never infer an output such as `.value`, `.result`, or `.signal`.
3. Treat defaults as engine-native behavior, not necessarily the BacktestLoop parity profile.
4. Read the dedicated manual section before using pivot points, OLS/cointegration, Heikin-Ashi, Ichimoku, signals, or moving-average envelope/oscillator meta-classes.
5. A class appearing here does **not** imply that VectorBT has the same class or formula.
6. Registry aliases containing punctuation, such as `+DI` and `-DI`, are metadata aliases but are not valid Python dot-attribute syntax. Generate `PlusDI`/`MinusDI` or use `getattr` only when truly necessary.

`Fractal` is a documented contrib study and is the one registry entry here that must be imported explicitly:

```python
from backtrader.studies.contrib.fractal import Fractal
```

It is not available as `bt.indicators.Fractal` in the target package.

| Exact class | Verified aliases | Output lines | Runtime defaults | Defining module |
|---|---|---|---|---|
| `AccelerationDecelerationOscillator` | `AccDeOsc` | `accde` | `period=5, movav=SMA` | `backtrader.indicators.accdecoscillator` |
| `Accum` | `CumSum`, `CumulativeSum` | `accum` | `seed=0.0` | `backtrader.indicators.basicops` |
| `AdaptiveMovingAverage` | `KAMA`, `MovingAverageAdaptive` | `kama` | `period=30, fast=2, slow=30` | `backtrader.indicators.kama` |
| `AdaptiveMovingAverageEnvelope` | `KAMAEnvelope`, `MovingAverageAdaptiveEnvelope` | `kama`, `top`, `bot` | `period=30, fast=2, slow=30, perc=2.5` | `backtrader.indicators.envelope` |
| `AdaptiveMovingAverageOscillator` | `AdaptiveMovingAverageOsc`, `KAMAOscillator`, `KAMAOsc`, `MovingAverageAdaptiveOscillator`, `MovingAverageAdaptiveOsc` | `kama` | `period=30, fast=2, slow=30` | `backtrader.indicators.oscillator` |
| `AllN` | - | `alln` | `period=1` | `backtrader.indicators.basicops` |
| `AnyN` | - | `anyn` | `period=1` | `backtrader.indicators.basicops` |
| `ApplyN` | - | `apply` | `period=1, func=None` | `backtrader.indicators.basicops` |
| `AroonDown` | - | `aroondown` | `period=14, upperband=70, lowerband=30` | `backtrader.indicators.aroon` |
| `AroonOscillator` | `AroonOsc` | `aroonosc` | `period=14, upperband=70, lowerband=30` | `backtrader.indicators.aroon` |
| `AroonUp` | - | `aroonup` | `period=14, upperband=70, lowerband=30` | `backtrader.indicators.aroon` |
| `AroonUpDown` | `AroonIndicator` | `aroonup`, `aroondown` | `period=14, upperband=70, lowerband=30` | `backtrader.indicators.aroon` |
| `AroonUpDownOscillator` | `AroonUpDownOsc` | `aroonup`, `aroondown`, `aroonosc` | `period=14, upperband=70, lowerband=30` | `backtrader.indicators.aroon` |
| `Average` | `ArithmeticMean`, `Mean` | `av` | `period=1` | `backtrader.indicators.basicops` |
| `AverageDirectionalMovementIndex` | `ADX` | `adx` | `period=14, movav=SmoothedMovingAverage` | `backtrader.indicators.directionalmove` |
| `AverageDirectionalMovementIndexRating` | `ADXR` | `adx`, `adxr` | `period=14, movav=SmoothedMovingAverage` | `backtrader.indicators.directionalmove` |
| `AverageTrueRange` | `ATR` | `atr` | `period=14, movav=SmoothedMovingAverage` | `backtrader.indicators.atr` |
| `AwesomeOscillator` | `AwesomeOsc`, `AO` | `ao` | `fast=5, slow=34, movav=SMA` | `backtrader.indicators.awesomeoscillator` |
| `BaseApplyN` | - | - | `period=1, func=None` | `backtrader.indicators.basicops` |
| `BollingerBands` | `BBands` | `mid`, `top`, `bot` | `period=20, devfactor=2.0, movav=MovingAverageSimple` | `backtrader.indicators.bollinger` |
| `BollingerBandsPct` | - | `mid`, `top`, `bot`, `pctb` | `period=20, devfactor=2.0, movav=MovingAverageSimple` | `backtrader.indicators.bollinger` |
| `CointN` | - | `score`, `pvalue` | `period=10, trend='c'` | `backtrader.indicators.ols` |
| `CommodityChannelIndex` | `CCI` | `cci` | `period=20, factor=0.015, movav=MovingAverageSimple, upperband=100.0, lowerband=-100.0` | `backtrader.indicators.cci` |
| `CrossDown` | - | `cross` | `-` | `backtrader.indicators.crossover` |
| `CrossOver` | - | `crossover` | `-` | `backtrader.indicators.crossover` |
| `CrossUp` | - | `cross` | `-` | `backtrader.indicators.crossover` |
| `DV2` | - | `dv2` | `period=252, maperiod=2, _movav=SMA` | `backtrader.indicators.dv2` |
| `DemarkPivotPoint` | - | `p`, `s1`, `r1` | `open=False, close=False, _autoplot=True, level1=0.382, level2=0.618, level3=1.0` | `backtrader.indicators.pivotpoint` |
| `DetrendedPriceOscillator` | `DPO` | `dpo` | `period=20, movav=MovingAverageSimple` | `backtrader.indicators.dpo` |
| `DicksonMovingAverage` | `DMA`, `DicksonMA` | `dma` | `period=30, gainlimit=50, hperiod=7, _movav=EMA, _hma=HMA` | `backtrader.indicators.dma` |
| `DicksonMovingAverageEnvelope` | `DMAEnvelope`, `DicksonMAEnvelope` | `dma`, `top`, `bot` | `period=30, gainlimit=50, hperiod=7, _movav=EMA, _hma=HMA, perc=2.5` | `backtrader.indicators.envelope` |
| `DicksonMovingAverageOscillator` | `DicksonMovingAverageOsc`, `DMAOscillator`, `DMAOsc`, `DicksonMAOscillator`, `DicksonMAOsc` | `dma` | `period=30, gainlimit=50, hperiod=7, _movav=EMA, _hma=HMA` | `backtrader.indicators.oscillator` |
| `DirectionalIndicator` | `DI` | `plusDI`, `minusDI` | `period=14, movav=SmoothedMovingAverage` | `backtrader.indicators.directionalmove` |
| `DirectionalMovement` | `DM` | `adx`, `adxr`, `plusDI`, `minusDI` | `period=14, movav=SmoothedMovingAverage` | `backtrader.indicators.directionalmove` |
| `DirectionalMovementIndex` | `DMI` | `adx`, `plusDI`, `minusDI` | `period=14, movav=SmoothedMovingAverage` | `backtrader.indicators.directionalmove` |
| `DoubleExponentialMovingAverage` | `DEMA`, `MovingAverageDoubleExponential` | `dema` | `period=30, _movav=EMA` | `backtrader.indicators.dema` |
| `DoubleExponentialMovingAverageEnvelope` | `DEMAEnvelope`, `MovingAverageDoubleExponentialEnvelope` | `dema`, `top`, `bot` | `period=30, _movav=EMA, perc=2.5` | `backtrader.indicators.envelope` |
| `DoubleExponentialMovingAverageOscillator` | `DoubleExponentialMovingAverageOsc`, `DEMAOscillator`, `DEMAOsc`, `MovingAverageDoubleExponentialOscillator`, `MovingAverageDoubleExponentialOsc` | `dema` | `period=30, _movav=EMA` | `backtrader.indicators.oscillator` |
| `DownDay` | - | `downday` | `period=1` | `backtrader.indicators.rsi` |
| `DownDayBool` | - | `downday` | `period=1` | `backtrader.indicators.rsi` |
| `DownMove` | - | `downmove` | `-` | `backtrader.indicators.directionalmove` |
| `Envelope` | - | `src`, `top`, `bot` | `perc=2.5` | `backtrader.indicators.envelope` |
| `ExponentialMovingAverage` | `EMA`, `MovingAverageExponential` | `ema` | `period=30` | `backtrader.indicators.ema` |
| `ExponentialMovingAverageEnvelope` | `EMAEnvelope`, `MovingAverageExponentialEnvelope` | `ema`, `top`, `bot` | `period=30, perc=2.5` | `backtrader.indicators.envelope` |
| `ExponentialMovingAverageOscillator` | `ExponentialMovingAverageOsc`, `EMAOscillator`, `EMAOsc`, `MovingAverageExponentialOscillator`, `MovingAverageExponentialOsc` | `ema` | `period=30` | `backtrader.indicators.oscillator` |
| `ExponentialSmoothing` | `ExpSmoothing` | `av` | `period=1, alpha=None` | `backtrader.indicators.basicops` |
| `ExponentialSmoothingDynamic` | `ExpSmoothingDynamic` | `av` | `period=1, alpha=None` | `backtrader.indicators.basicops` |
| `FibonacciPivotPoint` | - | `p`, `s1`, `s2`, `s3`, `r1`, `r2`, `r3` | `open=False, close=False, _autoplot=True, level1=0.382, level2=0.618, level3=1.0` | `backtrader.indicators.pivotpoint` |
| `FindFirstIndex` | - | `index` | `period=1, _evalfunc=None` | `backtrader.indicators.basicops` |
| `FindFirstIndexHighest` | - | `index` | `period=1, _evalfunc=max` | `backtrader.indicators.basicops` |
| `FindFirstIndexLowest` | - | `index` | `period=1, _evalfunc=min` | `backtrader.indicators.basicops` |
| `FindLastIndex` | - | `index` | `period=1, _evalfunc=None` | `backtrader.indicators.basicops` |
| `FindLastIndexHighest` | - | `index` | `period=1, _evalfunc=max` | `backtrader.indicators.basicops` |
| `FindLastIndexLowest` | - | `index` | `period=1, _evalfunc=min` | `backtrader.indicators.basicops` |
| `Fractal` | - | `fractal_bearish`, `fractal_bullish` | `period=5, bardist=0.015, shift_to_potential_fractal=2` | `backtrader.studies.contrib.fractal` |
| `HeikinAshi` | - | `ha_open`, `ha_high`, `ha_low`, `ha_close` | `-` | `backtrader.indicators.heikinashi` |
| `Highest` | `MaxN` | `highest` | `period=1` | `backtrader.indicators.basicops` |
| `HullMovingAverage` | `HMA`, `HullMA` | `hma` | `period=30, _movav=WMA` | `backtrader.indicators.hma` |
| `HullMovingAverageEnvelope` | `HMAEnvelope`, `HullMAEnvelope` | `hma`, `top`, `bot` | `period=30, _movav=WMA, perc=2.5` | `backtrader.indicators.envelope` |
| `HullMovingAverageOscillator` | `HullMovingAverageOsc`, `HMAOscillator`, `HMAOsc`, `HullMAOscillator`, `HullMAOsc` | `hma` | `period=30, _movav=WMA` | `backtrader.indicators.oscillator` |
| `HurstExponent` | `Hurst` | `hurst` | `period=40, lag_start=None, lag_end=None` | `backtrader.indicators.hurst` |
| `Ichimoku` | - | `tenkan_sen`, `kijun_sen`, `senkou_span_a`, `senkou_span_b`, `chikou_span` | `tenkan=9, kijun=26, senkou=52, senkou_lead=26, chikou=26` | `backtrader.indicators.ichimoku` |
| `KnowSureThing` | `KST` | `kst`, `signal` | `rp1=10, rp2=15, rp3=20, rp4=30, rma1=10, rma2=10, rma3=10, rma4=10, rsignal=9, rfactors=[1.0, 2.0, 3.0, 4.0], _rmovav=SMA, _smovav=SMA` | `backtrader.indicators.kst` |
| `LaguerreFilter` | `LAGF` | `lfilter` | `period=1, gamma=0.5` | `backtrader.indicators.lrsi` |
| `LaguerreRSI` | `LRSI` | `lrsi` | `period=6, gamma=0.5` | `backtrader.indicators.lrsi` |
| `LinePlotterIndicator` | - | - | `-` | `backtrader.indicator` |
| `Lowest` | `MinN` | `lowest` | `period=1` | `backtrader.indicators.basicops` |
| `MACD` | - | `macd`, `signal` | `period_me1=12, period_me2=26, period_signal=9, movav=ExponentialMovingAverage` | `backtrader.indicators.macd` |
| `MACDHisto` | `MACDHistogram` | `macd`, `signal`, `histo` | `period_me1=12, period_me2=26, period_signal=9, movav=ExponentialMovingAverage` | `backtrader.indicators.macd` |
| `MeanDeviation` | `MeanDev` | `meandev` | `period=20, movav=MovingAverageSimple` | `backtrader.indicators.deviation` |
| `MinusDirectionalIndicator` | `MinusDI`, `-DI` | `minusDI` | `period=14, movav=SmoothedMovingAverage` | `backtrader.indicators.directionalmove` |
| `Momentum` | - | `momentum` | `period=12` | `backtrader.indicators.momentum` |
| `MomentumOscillator` | `MomentumOsc` | `momosc` | `period=12, band=100.0` | `backtrader.indicators.momentum` |
| `MovingAverageBase` | - | - | `period=30` | `backtrader.indicators.mabase` |
| `MovingAverageSimple` | `SMA`, `SimpleMovingAverage` | `sma` | `period=30` | `backtrader.indicators.sma` |
| `MovingAverageSimpleEnvelope` | `SMAEnvelope`, `SimpleMovingAverageEnvelope` | `sma`, `top`, `bot` | `period=30, perc=2.5` | `backtrader.indicators.envelope` |
| `MovingAverageSimpleOscillator` | `MovingAverageSimpleOsc`, `SMAOscillator`, `SMAOsc`, `SimpleMovingAverageOscillator`, `SimpleMovingAverageOsc` | `sma` | `period=30` | `backtrader.indicators.oscillator` |
| `NonZeroDifference` | `NZD` | `nzd` | `-` | `backtrader.indicators.crossover` |
| `OLS_BetaN` | - | `beta` | `period=10` | `backtrader.indicators.ols` |
| `OLS_Slope_InterceptN` | - | `slope`, `intercept` | `period=10` | `backtrader.indicators.ols` |
| `OLS_TransformationN` | - | `spread`, `spread_mean`, `spread_std`, `zscore` | `period=10` | `backtrader.indicators.ols` |
| `OperationN` | - | - | `period=1` | `backtrader.indicators.basicops` |
| `Oscillator` | - | `osc` | `-` | `backtrader.indicators.oscillator` |
| `OscillatorMixIn` | - | - | `-` | `backtrader.indicators.oscillator` |
| `ParabolicSAR` | `PSAR` | `psar` | `period=2, af=0.02, afmax=0.2` | `backtrader.indicators.psar` |
| `PercentChange` | `PctChange` | `pctchange` | `period=30` | `backtrader.indicators.percentchange` |
| `PercentRank` | `PctRank` | `pctrank` | `period=50, func=<lambda>` | `backtrader.indicators.percentrank` |
| `PercentagePriceOscillator` | `PPO`, `PercPriceOsc` | `ppo`, `signal`, `histo` | `period1=12, period2=26, _movav=ExponentialMovingAverage, period_signal=9` | `backtrader.indicators.priceoscillator` |
| `PercentagePriceOscillatorShort` | `PPOShort`, `PercPriceOscShort` | `ppo`, `signal`, `histo` | `period1=12, period2=26, _movav=ExponentialMovingAverage, period_signal=9` | `backtrader.indicators.priceoscillator` |
| `PeriodN` | - | - | `period=1` | `backtrader.indicators.basicops` |
| `PivotPoint` | - | `p`, `s1`, `s2`, `r1`, `r2` | `open=False, close=False, _autoplot=True` | `backtrader.indicators.pivotpoint` |
| `PlusDirectionalIndicator` | `PlusDI`, `+DI` | `plusDI` | `period=14, movav=SmoothedMovingAverage` | `backtrader.indicators.directionalmove` |
| `PrettyGoodOscillator` | `PGO`, `PrettyGoodOsc` | `pgo` | `period=14, _movav=MovingAverageSimple` | `backtrader.indicators.prettygoodoscillator` |
| `PriceOscillator` | `PriceOsc`, `AbsolutePriceOscillator`, `APO`, `AbsPriceOsc` | `po` | `period1=12, period2=26, _movav=ExponentialMovingAverage` | `backtrader.indicators.priceoscillator` |
| `RSI_EMA` | - | `rsi` | `period=14, movav=ExponentialMovingAverage, upperband=70.0, lowerband=30.0, safediv=False, safehigh=100.0, safelow=50.0, lookback=1` | `backtrader.indicators.rsi` |
| `RSI_SMA` | `RSI_Cutler` | `rsi` | `period=14, movav=MovingAverageSimple, upperband=70.0, lowerband=30.0, safediv=False, safehigh=100.0, safelow=50.0, lookback=1` | `backtrader.indicators.rsi` |
| `RSI_Safe` | - | `rsi` | `period=14, movav=SmoothedMovingAverage, upperband=70.0, lowerband=30.0, safediv=True, safehigh=100.0, safelow=50.0, lookback=1` | `backtrader.indicators.rsi` |
| `RateOfChange` | `ROC` | `roc` | `period=12` | `backtrader.indicators.momentum` |
| `RateOfChange100` | `ROC100` | `roc100` | `period=12` | `backtrader.indicators.momentum` |
| `ReduceN` | - | `reduced` | `period=1` | `backtrader.indicators.basicops` |
| `RelativeMomentumIndex` | `RMI` | `rsi` | `period=20, movav=SmoothedMovingAverage, upperband=70.0, lowerband=30.0, safediv=False, safehigh=100.0, safelow=50.0, lookback=5` | `backtrader.indicators.rmi` |
| `RelativeStrengthIndex` | `RSI`, `RSI_SMMA`, `RSI_Wilder` | `rsi` | `period=14, movav=SmoothedMovingAverage, upperband=70.0, lowerband=30.0, safediv=False, safehigh=100.0, safelow=50.0, lookback=1` | `backtrader.indicators.rsi` |
| `Signal` | - | `signal` | `-` | `backtrader.signal` |
| `SmoothedMovingAverage` | `SMMA`, `WilderMA`, `MovingAverageSmoothed`, `MovingAverageWilder`, `ModifiedMovingAverage` | `smma` | `period=30` | `backtrader.indicators.smma` |
| `SmoothedMovingAverageEnvelope` | `SMMAEnvelope`, `WilderMAEnvelope`, `MovingAverageSmoothedEnvelope`, `MovingAverageWilderEnvelope`, `ModifiedMovingAverageEnvelope` | `smma`, `top`, `bot` | `period=30, perc=2.5` | `backtrader.indicators.envelope` |
| `SmoothedMovingAverageOscillator` | `SmoothedMovingAverageOsc`, `SMMAOscillator`, `SMMAOsc`, `WilderMAOscillator`, `WilderMAOsc`, `MovingAverageSmoothedOscillator`, `MovingAverageSmoothedOsc`, `MovingAverageWilderOscillator`, `MovingAverageWilderOsc`, `ModifiedMovingAverageOscillator`, `ModifiedMovingAverageOsc` | `smma` | `period=30` | `backtrader.indicators.oscillator` |
| `StandardDeviation` | `StdDev` | `stddev` | `period=20, movav=MovingAverageSimple, safepow=True` | `backtrader.indicators.deviation` |
| `Stochastic` | `StochasticSlow` | `percK`, `percD` | `period=14, period_dfast=3, movav=MovingAverageSimple, upperband=80.0, lowerband=20.0, safediv=False, safezero=0.0, period_dslow=3` | `backtrader.indicators.stochastic` |
| `StochasticFast` | - | `percK`, `percD` | `period=14, period_dfast=3, movav=MovingAverageSimple, upperband=80.0, lowerband=20.0, safediv=False, safezero=0.0` | `backtrader.indicators.stochastic` |
| `StochasticFull` | - | `percK`, `percD`, `percDSlow` | `period=14, period_dfast=3, movav=MovingAverageSimple, upperband=80.0, lowerband=20.0, safediv=False, safezero=0.0, period_dslow=3` | `backtrader.indicators.stochastic` |
| `SumN` | - | `sumn` | `period=1` | `backtrader.indicators.basicops` |
| `TripleExponentialMovingAverage` | `TEMA`, `MovingAverageTripleExponential` | `tema` | `period=30, _movav=EMA` | `backtrader.indicators.dema` |
| `TripleExponentialMovingAverageEnvelope` | `TEMAEnvelope`, `MovingAverageTripleExponentialEnvelope` | `tema`, `top`, `bot` | `period=30, _movav=EMA, perc=2.5` | `backtrader.indicators.envelope` |
| `TripleExponentialMovingAverageOscillator` | `TripleExponentialMovingAverageOsc`, `TEMAOscillator`, `TEMAOsc`, `MovingAverageTripleExponentialOscillator`, `MovingAverageTripleExponentialOsc` | `tema` | `period=30, _movav=EMA` | `backtrader.indicators.oscillator` |
| `Trix` | `TRIX` | `trix` | `period=15, _rocperiod=1, _movav=EMA` | `backtrader.indicators.trix` |
| `TrixSignal` | - | `trix`, `signal` | `period=15, _rocperiod=1, _movav=EMA, sigperiod=9` | `backtrader.indicators.trix` |
| `TrueHigh` | - | `truehigh` | `-` | `backtrader.indicators.atr` |
| `TrueLow` | - | `truelow` | `-` | `backtrader.indicators.atr` |
| `TrueRange` | `TR` | `tr` | `-` | `backtrader.indicators.atr` |
| `TrueStrengthIndicator` | `TSI` | `tsi` | `period1=25, period2=13, pchange=1, _movav=EMA` | `backtrader.indicators.tsi` |
| `UltimateOscillator` | - | `uo` | `p1=7, p2=14, p3=28, upperband=70.0, lowerband=30.0` | `backtrader.indicators.ultimateoscillator` |
| `UpDay` | - | `upday` | `period=1` | `backtrader.indicators.rsi` |
| `UpDayBool` | - | `upday` | `period=1` | `backtrader.indicators.rsi` |
| `UpMove` | - | `upmove` | `-` | `backtrader.indicators.directionalmove` |
| `Vortex` | - | `vi_plus`, `vi_minus` | `period=14` | `backtrader.indicators.contrib.vortex` |
| `WeightedAverage` | `AverageWeighted` | `av` | `period=1, coef=1.0, weights=()` | `backtrader.indicators.basicops` |
| `WeightedMovingAverage` | `WMA`, `MovingAverageWeighted` | `wma` | `period=30` | `backtrader.indicators.wma` |
| `WeightedMovingAverageEnvelope` | `WMAEnvelope`, `MovingAverageWeightedEnvelope` | `wma`, `top`, `bot` | `period=30, perc=2.5` | `backtrader.indicators.envelope` |
| `WeightedMovingAverageOscillator` | `WeightedMovingAverageOsc`, `WMAOscillator`, `WMAOsc`, `MovingAverageWeightedOscillator`, `MovingAverageWeightedOsc` | `wma` | `period=30` | `backtrader.indicators.oscillator` |
| `WilliamsAD` | - | `ad` | `-` | `backtrader.indicators.williams` |
| `WilliamsR` | - | `percR` | `period=14, upperband=-20.0, lowerband=-80.0` | `backtrader.indicators.williams` |
| `ZeroLagExponentialMovingAverage` | `ZLEMA`, `ZeroLagEma` | `zlema` | `period=30, _movav=EMA` | `backtrader.indicators.zlema` |
| `ZeroLagExponentialMovingAverageEnvelope` | `ZLEMAEnvelope`, `ZeroLagEmaEnvelope` | `zlema`, `top`, `bot` | `period=30, _movav=EMA, perc=2.5` | `backtrader.indicators.envelope` |
| `ZeroLagExponentialMovingAverageOscillator` | `ZeroLagExponentialMovingAverageOsc`, `ZLEMAOscillator`, `ZLEMAOsc`, `ZeroLagEmaOscillator`, `ZeroLagEmaOsc` | `zlema` | `period=30, _movav=EMA` | `backtrader.indicators.oscillator` |
| `ZeroLagIndicator` | `ZLIndicator`, `ZLInd`, `EC`, `ErrorCorrecting` | `ec` | `period=30, gainlimit=50, _movav=EMA` | `backtrader.indicators.zlind` |
| `ZeroLagIndicatorEnvelope` | `ZLIndicatorEnvelope`, `ZLIndEnvelope`, `ECEnvelope`, `ErrorCorrectingEnvelope` | `ec`, `top`, `bot` | `period=30, gainlimit=50, _movav=EMA, perc=2.5` | `backtrader.indicators.envelope` |
| `ZeroLagIndicatorOscillator` | `ZeroLagIndicatorOsc`, `ZLIndicatorOscillator`, `ZLIndicatorOsc`, `ZLIndOscillator`, `ZLIndOsc`, `ECOscillator`, `ECOsc`, `ErrorCorrectingOscillator`, `ErrorCorrectingOsc` | `ec` | `period=30, gainlimit=50, _movav=EMA` | `backtrader.indicators.oscillator` |
| `haDelta` | `haD` | `haDelta`, `smoothed` | `period=3, movav=SMA, autoheikin=True` | `backtrader.indicators.hadelta` |

### A-01. Runtime registry export

Use the following utility in CI to regenerate a machine-readable subset from the actual environment. Do not make the model memorize the appendix when a deterministic query is possible.

```python
from __future__ import annotations

import importlib
import inspect
import json
from typing import Any

import backtrader as bt


SPECIAL_IMPORTS = {
    "Fractal": ("backtrader.studies.contrib.fractal", "Fractal"),
}


def stable_repr(value: Any) -> str:
    if inspect.isclass(value):
        return value.__name__
    if callable(value):
        return getattr(value, "__name__", type(value).__name__)
    return repr(value)


def resolve_bt_indicator(name: str) -> type[bt.Indicator]:
    cls = getattr(bt.indicators, name, None)
    if cls is None and name in SPECIAL_IMPORTS:
        module_name, attr_name = SPECIAL_IMPORTS[name]
        cls = getattr(importlib.import_module(module_name), attr_name)
    if cls is None or not isinstance(cls, type) or not issubclass(cls, bt.Indicator):
        raise LookupError(f"Backtrader indicator not found: {name}")
    return cls


def describe_bt_indicator(name: str) -> dict[str, Any]:
    cls = resolve_bt_indicator(name)

    aliases = getattr(cls, "alias", ())
    if isinstance(aliases, str):
        aliases = (aliases,)

    return {
        "engine": "backtrader",
        "engine_version": bt.__version__,
        "requested_name": name,
        "canonical_class": cls.__name__,
        "module": cls.__module__,
        "aliases": list(aliases),
        "output_lines": list(cls.lines.getlinealiases()),
        "params": {
            key: stable_repr(value)
            for key, value in cls.params._getitems()
        },
    }


print(json.dumps(describe_bt_indicator("AverageTrueRange"), indent=2))
```

### A-02. Names that are not ordinary direct indicators

The following categories need extra care:

- **Bases and helpers:** `PeriodN`, `OperationN`, `ApplyN`, `BaseApplyN`, `ReduceN`, `MovingAverageBase`, `OscillatorMixIn`, `Envelope`, and `LinePlotterIndicator` are primarily extension machinery.
- **Line operations:** `CrossOver`, `CrossUp`, `CrossDown`, `Highest`, `Lowest`, `SumN`, `Average`, `StandardDeviation`, `AllN`, `AnyN`, `FindFirstIndex*`, and `FindLastIndex*` operate on supplied lines.
- **Statistical integrations:** `OLS_*`, `CointN`, and `HurstExponent` can depend on optional scientific packages and have statistical assumptions beyond API correctness.
- **Meta-classes:** moving-average envelope and oscillator classes inherit the semantics of their underlying moving average. Never substitute one family for another because the names look similar.
- **Feed transforms or plot helpers:** `HeikinAshi`, `haDelta`, `Fractal`, `Signal`, and pivot-point classes have special input/output or plotting semantics. Inspect their lines and intended usage first.

### A-03. High-value exact alias map

Use the canonical spelling in generated code unless the user's existing code already uses a verified alias.

| Concept | Preferred class | Common verified alias or related class |
|---|---|---|
| Simple moving average | `bt.indicators.SimpleMovingAverage` | `bt.indicators.SMA`, `bt.indicators.MovingAverageSimple` |
| Exponential moving average | `bt.indicators.ExponentialMovingAverage` | `bt.indicators.EMA` |
| Wilder-smoothed average | `bt.indicators.SmoothedMovingAverage` | `bt.indicators.SMMA`, `bt.indicators.WilderMA` |
| Weighted moving average | `bt.indicators.WeightedMovingAverage` | `bt.indicators.WMA` |
| Hull moving average | `bt.indicators.HullMovingAverage` | `bt.indicators.HMA` |
| Bollinger Bands | `bt.indicators.BollingerBands` | `bt.indicators.BBands` |
| RSI, default Wilder smoothing | `bt.indicators.RelativeStrengthIndex` | `bt.indicators.RSI`, `bt.indicators.RSI_Wilder` |
| RSI with EMA smoothing | `bt.indicators.RSI_EMA` | explicit variant; do not confuse with default RSI |
| RSI with SMA smoothing | `bt.indicators.RSI_SMA` | explicit variant; do not confuse with default RSI |
| True range | `bt.indicators.TrueRange` | `TR` (in `bt.indicators`) |
| Average true range | `bt.indicators.AverageTrueRange` | `bt.indicators.ATR` |
| Directional movement index | `bt.indicators.DirectionalMovementIndex` | `bt.indicators.DMI` |
| ADX | `bt.indicators.AverageDirectionalMovementIndex` | `bt.indicators.ADX` |
| MACD | `bt.indicators.MACD` | output lines `.macd`, `.signal` |
| MACD histogram | `bt.indicators.MACDHisto` | adds output line `.histo` |
| Stochastic slow | `bt.indicators.Stochastic` | `bt.indicators.StochasticSlow` |
| Stochastic fast | `bt.indicators.StochasticFast` | use exact class |
| Parabolic SAR | `bt.indicators.ParabolicSAR` | `bt.indicators.PSAR` |
| Williams %R | `bt.indicators.WilliamsR` | no alias in the target package; output is `.percR` |
| Commodity Channel Index | `bt.indicators.CommodityChannelIndex` | `bt.indicators.CCI` |
| Rate of change | `bt.indicators.RateOfChange` | `bt.indicators.ROC` |
| Rate of change x100 | `bt.indicators.RateOfChange100` | `bt.indicators.ROC100` |

Do not create aliases that are absent from `getattr(bt.indicators, alias, None)` in the running environment.

---

<a id="appendix-b"></a>
