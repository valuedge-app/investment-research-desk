# Strategy comparison

## Applicable connector tools
- `valuedge-trading:list_saved_backtests`
- `valuedge-trading:get_backtest_result`

## Workflow

1. If IDs are not supplied, list saved backtests only when the user asks to compare their saved research. Let the user select ambiguous runs. Do not fabricate identifiers.
2. Read a requested saved run and compare_run_ids only if the live schema supports it, respecting its maximum (normally two additional runs). No new simulation is needed to compare saved data.
3. Align ticker, currency, historical interval, sizing, fill model, fee/slippage assumptions and validation periods. Show any server comparability flags. Compare absolute returns and matched benchmark differences in percentage points, not as relative ratios unless expressly defined.
4. Compare risk and evidence alongside returns: drawdown, trade count, exposure and cost stress if returned. Do not invent risk-adjusted metrics or sort noncomparable studies as a winner. If one study has no valid result, show its status separately.
5. Deliver comparison table and what can/cannot be concluded. If a genuinely comparable rerun is requested, hand off to preview/confirmation; never run automatically.
