# Part H - BacktestLoop agent workflow

<!-- Generated file: one part of the BacktestLoop engine manual. -->

<a id="h-01"></a>
## H-01. Standard job workflow

The manual's knowledge is applied through the BacktestLoop connector's tools. The canonical create-and-run cycle:

1. **Coverage pre-check (mandatory):** `get_symbol_coverage` for the requested symbol(s); clamp the date range to the valid intersection of data coverage and the active plan's limits (and say so), or stop if unsupported.
2. For non-trivial strategies: decompose the user's rules and plan the implementation before writing code - the strategy manifest ([A-02](manual-a-operating-contract.md#a-02)) lives in that plan, not in code comments.
3. Generate the strategy per this manual and create the backtest with `create_backtest` (the code is saved as the strategy file; the tool's description gives its exact name). Later code changes go through `write_file`, `edit_file` or `multiedit_file` on that file. Write for the standard environment and do not create a `requirements.txt` (the packages rule in the skill's main instructions says when one is allowed).
4. `check_python_syntax` on every written file; repair until clean. Remember its limit: hallucinated APIs and missing imports pass this check ([G-03](manual-g-verification-repair.md#g-03)).
5. Review the code against the user's rules and your plan - the implementation must reflect the user's strategy exactly, not an "improved" reinterpretation.
6. Run: `run_backtest`, and poll `get_backtest_status` until the status is terminal. On failure, read the cause from `get_backtest_status` and `get_backtest_log`, classify per [G-10](manual-g-verification-repair.md#g-10), patch the failing layer only, re-run (up to 3 retries).
7. After a successful run, always check the equity and drawdown curves in `get_result` - the curves are the only way to see whether growth is steady or a single lucky spike - and review the implementation against the trade list before presenting anything.

For variations and sweeps, use `run_experiments` (parameter overrides map onto `params` / `Strategy.params`; code variations use file overrides - which need their own complete imports). Edit the job itself only when the user wants the job changed.

<a id="h-02"></a>
## H-02. How to use this manual at generation time

The manual is split into reference files; read the parts the task needs (the skill's reading map lists them). Precedence when statements appear to conflict:

1. **The platform contract** (the READ-FIRST section, B-02 execution semantics, C-03/D-05 authoring interfaces) - always wins.
2. **The exact-symbol registries** (Appendix A, Appendix B, D-02) - never override them from memory.
3. **The canonical formulas and profiles** (B-03/B-04, Part E) - when parity or a named convention is requested.
4. General engine guidance elsewhere in the manual.

Defaults when the user is silent: VectorBT engine; `BTL_CANONICAL_V1` only when cross-engine parity is requested (otherwise engine-native is fine and simpler); long-only; no pyramiding; percent-of-equity sizing stated in one line - in the vbt path that means the [D-05](manual-d-vectorbt.md#d-05) size-series pattern, NOT a bare 2-tuple (which is 1-unit sizing); platform fee model; reject unsupported capability with a precise message rather than substituting a lookalike.

If your rules breakdown or plan names a sizing rule, the code MUST implement it before the first run - a plan that says "95% of equity" followed by a bare `(entries, exits)` return is a self-contradiction that wastes a paid run.

<a id="h-03"></a>
## H-03. Result reporting discipline

- Never claim success if the run was not executed and its output read.
- Never change the strategy merely to make a result look better; never bend, loosen, or reinterpret the user's rules - a truthful mediocre result plus one good improvement suggestion beats a flattering broken one.
- Give every strategy its best *fair* shot: sensible sizing, a date range with a meaningful trade sample, the correct fee model, no avoidable order rejections.
- Explain degenerate results (zero trades, one trade, all-warm-up windows) - never just report them.
- Lead with return %, state assumed defaults in one line, end with a verdict and a next step.
