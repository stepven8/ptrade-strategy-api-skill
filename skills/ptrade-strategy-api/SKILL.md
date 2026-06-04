---
name: ptrade-strategy-api
description: PTRade/PTrade quantitative trading Python API development guide and reference. Use when Codex needs to design, write, modify, review, debug, or port PTRade strategies, including initialize/handle_data lifecycle code, before/after trading hooks, g/context state, scheduled tasks, historical or live market data, order placement, order/deal/position queries, financial data, backtest-vs-live behavior, or API-compatible PTRade strategy templates.
---

# PTRade Strategy API

## Core Rule

Develop PTRade strategies against the bundled API reference, not generic Python trading assumptions. Before using unfamiliar PTRade functions, parameters, enums, object fields, lifecycle hooks, or return structures, search `references/ptrade_api_full.md` and follow its documented signatures and notes.

## Required Reference

Use `references/ptrade_api_full.md` as the authoritative local API reference. Prefer targeted searches instead of loading the whole file.

Useful searches:

```bash
rg -n "initialize|handle_data|before_trading_start|after_trading_end" references/ptrade_api_full.md
rg -n "run_daily|run_interval|定时调度" references/ptrade_api_full.md
rg -n "get_history|get_price|get_fundamentals|Tick|L2" references/ptrade_api_full.md
rg -n "order|order_value|order_target|order_target_value|撤单|成交|持仓" references/ptrade_api_full.md
rg -n "context|portfolio|Position|Order|Deal|g|持久化" references/ptrade_api_full.md
rg -n "数据字典|status|entrust_type|entrust_prop|market_type|交易状态" references/ptrade_api_full.md
```

## Strategy Workflow

1. Start from PTRade's lifecycle:
   - Implement `initialize(context)` for setup, stock pools, benchmark, parameters, and scheduled tasks.
   - Implement `handle_data(context, data)` as the required trading logic entrypoint.
   - Add `before_trading_start(context, data)` for pre-market preparation when needed.
   - Add `after_trading_end(context, data)` for post-market reporting or cleanup when needed.
2. Use `g` for strategy-level shared state across callbacks, following PTRade persistence limits.
3. Use `context.portfolio`, `context.portfolio.positions`, and `context.blotter.current_dt` according to documented update timing and object fields.
4. Use `run_daily(context, func, time=...)` for daily scheduled tasks, and `run_interval(context, func, seconds=...)` only where the reference says it is supported.
5. Keep backtest-only settings and trading-only settings separate; do not assume a backtest API works in live trading.
6. Before placing orders, verify order function semantics, quantity/value/target behavior, price handling, cancellation support, and returned order structures against the reference.
7. Separate universe construction, data retrieval, signal generation, risk control, execution, and logging so PTRade-specific assumptions stay easy to audit.

## Common Patterns

Minimal PTRade skeleton:

```python
def initialize(context):
    g.security = "600570.SS"
    g.trade_flag = True


def before_trading_start(context, data):
    # Optional pre-market preparation.
    pass


def handle_data(context, data):
    # Required main strategy entrypoint.
    bar = data[g.security]
    cash = context.portfolio.cash
    # Fetch data, compute signal, then execute according to PTRade API rules.


def after_trading_end(context, data):
    # Optional post-market summary.
    pass
```

Daily scheduled task skeleton:

```python
def initialize(context):
    g.security = "600570.SS"
    run_daily(context, rebalance, time="09:35")


def rebalance(context):
    # Scheduled strategy logic.
    pass
```

History data skeleton:

```python
def handle_data(context, data):
    hist = get_history(
        count=20,
        frequency="1d",
        field=["close", "volume"],
        security_list=[g.security],
    )
    # Confirm the return structure in references/ptrade_api_full.md before indexing.
```

## API Safety Checklist

Check these before finalizing PTRade strategy code:

- Required lifecycle functions are present, especially `initialize(context)` and `handle_data(context, data)`.
- Optional hooks use PTRade-compatible signatures: `before_trading_start(context, data)` and `after_trading_end(context, data)`.
- `g` state is initialized before use and respects persistence rules.
- Symbol format matches PTRade conventions used by the target broker environment, for example `600570.SS`.
- Data access uses documented fields and return shapes for `data[sid]`, `get_history`, `get_price`, L2/Tick functions, and `get_fundamentals`.
- Order placement uses documented order functions and does not invent enum/status names.
- Portfolio, position, order, and deal fields match documented PTRade objects and update timing.
- Trading-only APIs and backtest-only APIs are not mixed silently.
- Broker/Python-version differences are either avoided or clearly called out when relevant.

## Reference Map

`references/ptrade_api_full.md` contains:

- Sections 2-3: lifecycle, `context`, `g`, core data objects, persistence rules.
- Sections 4-6: setup APIs, backtest parameters, trading parameters, scheduled tasks.
- Section 7: trading days, historical/live market data, Tick/L2 data, information functions, fundamentals.
- Section 8: order placement, order/deal queries, cancellation.
- Section 9: dictionaries and status enums.
- Section 10: engineering usage recommendations.
