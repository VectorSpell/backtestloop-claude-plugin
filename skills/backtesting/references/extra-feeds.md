# Extra feeds: more than one symbol or timeframe

A strategy can read more than one feed: several symbols, one symbol on several timeframes, or both. The extra
feeds are asked for together with the backtest, and the strategy code reads them by name.

## How to ask for extra feeds

The extra feeds belong to the backtest's parameters. They are not written into the code.

- When the backtest is created, give `create_backtest` the `additional_sources` list, which holds one entry for
  each extra feed. Each entry gives the `symbol` and the `timeframe` of the feed. The optional `alias` field is
  a name of your choice for it.
- To change the feeds of an existing backtest, send the full `additional_sources` list in the `params` of
  `update_backtest`.
- When the strategy works on several timeframes, the backtest's own `timeframe` is the smallest one, which is
  the one the strategy trades on. Every longer timeframe is an extra feed. Do not merge two timeframes the user
  asked for into one feed, and do not leave out a feed the user asked for unless you say so.
- Call `get_symbol_coverage` for each symbol of the backtest: the primary symbol and all extra symbols. Use
  only valid timeframes (see the first section of
  [the symbols, data and defaults guide](symbols-data-and-defaults.md)), for the extra feeds too.

The engine manual calls the same list the job's `additionalSources`.

## Names of the feeds

The primary feed and each extra feed have a name of the form `SYMBOL_TIMEFRAME`, for example `AAPL_1d`, which is
AAPL on daily bars, or `NVDA_1h`, which is NVDA on one-hour bars. The naming is the same in both engines. When
the `alias` field is set, the feed is read under that alias instead.

## Writing the strategy

Start with VectorBT when the strategy trades one symbol and only reads the others. Use Backtrader when it holds
positions in several symbols at the same time, or when the orders depend on the path of a trade in a way that
VectorBT cannot express.

- **VectorBT:** the strategy trades the primary feed and reads the other feeds as filters.
  [D-17](manual-d-vectorbt.md#d-17) (multi-asset strategies) has the example, the alignment rules and the
  limits of this approach.
- **Backtrader:** feeds are read by name, and every order and position belongs to one feed.
  [C-11](manual-c-backtrader.md#c-11) (data feeds) shows how a feed is read.
  [C-12](manual-c-backtrader.md#c-12) (multiple assets and timeframes) has the rules and two full examples: one
  trades every feed on its own, the other uses a longer timeframe as a filter.

Two more rules for a Backtrader strategy with several feeds:

- Keep the strategy generic. Take the names of the feeds from the strategy's parameters (`primary_name`,
  `htf_name`, ...) and do not write a ticker or a timeframe into the code.
- When the user mentions a first and a second feed and gives them no names, add one parameter for each name
  and fall back to the first feed when a name is empty.

In both engines, a value from a longer timeframe may be used only after its bar is complete. D-17 and C-12
show how each engine does that.
