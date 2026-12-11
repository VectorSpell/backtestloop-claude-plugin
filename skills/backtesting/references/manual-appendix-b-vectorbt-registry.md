# Appendix B - VectorBT exact native registry and portfolio contracts

<!-- Generated file: one part of the BacktestLoop engine manual. -->

VectorBT intentionally exposes a compact native indicator set: the standard built-in factories are `MA`, `MSTD`, `BBANDS`, `RSI`, `STOCH`, `MACD`, `ATR`, and `OBV`. Every other indicator name must resolve through an available integration, a BacktestLoop canonical factory, or an explicit custom implementation. (Portfolio-constructor contracts in this appendix apply inside the `build_portfolio` escape hatch - in the standard `signals()` path the platform runner owns the portfolio.)

| Factory | Inputs to `.run(...)` | Parameters | Output attributes | Important derived attributes / methods |
|---|---|---|---|---|
| `MA` (on `vbt`) | `close` | `window`, `ewm` | `.ma` | `.ma_crossed_above(...)`, `.ma_crossed_below(...)` |
| `vbt.MSTD` | `close` | `window`, `ewm` | `.mstd` | generic comparison and stats accessors |
| `vbt.BBANDS` | `close` | `window`, `ewm`, `alpha` | `.middle`, `.upper`, `.lower` | `.percent_b`, `.bandwidth` |
| `vbt.RSI` | `close` | `window`, `ewm` | `.rsi` | `.rsi_above(...)`, `.rsi_below(...)` |
| `vbt.STOCH` | `high`, `low`, `close` | `k_window`, `d_window`, `d_ewm` | `.percent_k`, `.percent_d` | crossing/comparison methods on each output |
| `vbt.MACD` | `close` | `fast_window`, `slow_window`, `signal_window`, `macd_ewm`, `signal_ewm` | `.macd`, `.signal` | `.hist` |
| `vbt.ATR` | `high`, `low`, `close` | `window`, `ewm` | `.tr`, `.atr` | generic comparison and stats accessors |
| `vbt.OBV` | `close`, `volume` | none | `.obv` | generic comparison and stats accessors |

### B-01. Runtime capability manifest

```python
from __future__ import annotations

import json
from typing import Any

import vectorbt as vbt


NATIVE_FACTORIES = ("MA", "MSTD", "BBANDS", "RSI", "STOCH", "MACD", "ATR", "OBV")


def describe_factory(name: str) -> dict[str, Any]:
    factory = getattr(vbt, name, None)
    if factory is None:
        raise LookupError(f"VectorBT factory not found: {name}")
    return {
        "name": name,
        "inputs": list(factory.input_names),
        "parameters": list(factory.param_names),
        "outputs": list(factory.output_names),
    }


manifest = {
    "engine": "vectorbt",
    "engine_version": vbt.__version__,
    "native_factories": [describe_factory(name) for name in NATIVE_FACTORIES],
}
print(json.dumps(manifest, indent=2))
```

### B-02. Portfolio-constructor decision table

| Requirement | Constructor | Reason |
|---|---|---|
| Boolean entry/exit rules with standard sizing/stops | `vbt.Portfolio.from_signals` | Signal-aware, conflict policies, stop handling |
| Explicit order size/price/direction arrays | `vbt.Portfolio.from_orders` | Direct broadcastable order specification |
| Stateful/custom order logic, per-bar callbacks, dynamic cash-aware logic | `vbt.Portfolio.from_order_func` | Maximum flexibility; highest implementation burden |

Hard rules:

- Do not pass "desired holdings" to a constructor expecting "order size" without choosing the corresponding `SizeType`.
- Do not rely on defaults for same-bar entry/exit conflicts or opposite-entry behavior; set policy explicitly.
- Next-open execution is the platform's `signals()`-path convention ([B-02](manual-b-data-math-timing.md#b-02)) - the runner shifts orders one bar itself; inside `build_portfolio` you choose the fill reference explicitly, and a close-derived signal priced at that same bar's *open* must be shifted first.
- Do not treat row-wise callback ordering as a perfect intrabar event simulator. A bar is still a black box unless finer data are supplied.
- Do not feed mixed-index pandas objects and assume position-based alignment; normalize index and columns first.

### B-03. Exact enum discovery

Enum member names can evolve. Resolve the runtime's version rather than generating remembered strings:

```python
from vectorbt.portfolio import enums


def public_enum_fields(obj: object) -> list[str]:
    return [name for name in getattr(obj, "_fields", ()) if not name.startswith("_")]


for enum_name in (
    "Direction",
    "SizeType",
    "ConflictMode",
    "DirectionConflictMode",
    "OppositeEntryMode",
    "CallSeqType",
    "StopEntryPrice",
    "StopExitPrice",
    "StopExitMode",
    "StopUpdateMode",
):
    enum_obj = getattr(enums, enum_name, None)
    if enum_obj is not None:
        print(enum_name, public_enum_fields(enum_obj))
```

### B-04. Names the agent must not invent

The following are representative hallucinations, not a complete blacklist:

```text
vbt.EMA
vbt.SMA
vbt.WMA
vbt.ADX
vbt.DMI
vbt.CCI
vbt.VWAP
vbt.SuperTrend
vbt.DonchianChannels
vbt.Ichimoku
vbt.PSAR
vbt.ROC
vbt.MFI
vbt.CMF
vbt.Portfolio.from_trades
vbt.Portfolio.from_strategy
```

Some concepts can be built with the `MA` factory's parameters, pandas/NumPy, an integration, or `IndicatorFactory`, but that does not make the invented symbol valid.

---

<a id="appendix-c"></a>
