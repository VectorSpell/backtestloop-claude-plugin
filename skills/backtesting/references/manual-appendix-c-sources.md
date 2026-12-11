# Appendix C - Research source index and version policy

<!-- Generated file: one part of the BacktestLoop engine manual. -->

This manual is an original engineering synthesis based primarily on the official documentation, official repositories, exact package introspection, and executable parity tests. Use these sources when upgrading the pinned engine versions. Web addresses are left out of this copy; the names below identify the official sources.

## C-01. Backtrader primary sources

- Documentation home
- Auto-generated indicator reference
- Indicator development
- Strategy reference
- Orders
- Order execution
- Multiple timeframes
- Data feeds and pandas
- Commission schemes
- Slippage
- Official repository: backtrader by mementum, on GitHub

## C-02. VectorBT primary sources

- Documentation home
- API home
- Built-in indicators
- Indicator factory
- Portfolio base and constructors
- Portfolio enums
- Signals accessors
- Signal factory
- Generic accessors
- Official repository: vectorbt by polakowo, on GitHub

## C-03. Upgrade policy

At every dependency upgrade:

1. Rebuild `engine_manifest.json` from the packages in the runtime.
2. Diff exact symbols, input names, parameter names, output names, defaults, enum members, and constructor signatures.
3. Run the full golden/parity suite under both the old and new environments.
4. Review every changed indicator value and every changed fill timestamp.
5. Update this manual's version contract, recipes, and known gotchas only after the review.
6. Never silently replace a canonical BacktestLoop formula with a new engine default.

The package manifest is authoritative for symbol existence. The BacktestLoop strategy specification is authoritative for intended semantics. The official documentation is authoritative for supported usage and documented behavior. Golden tests are authoritative for whether a version upgrade preserves the product's chosen contract.

---

<a id="appendix-d"></a>
