# Trading playbook

## Applicable connector tools
- `valuedge-trading:analyze_trading_performance`
- `valuedge-trading:edit_my_portfolio_transaction`

## Workflow

1. Draft a playbook with setup name, thesis, eligible universe/timeframe, exact conditions, invalidation, risk-input fields, exceptions and evidence to collect. Do not prescribe position size or claim a profitable playbook.
2. Default to an unsaved conversation draft. For an explicit request to read the user's existing saved plan, use the authorized journal overview with include_saved if exposed; return only the requested plan and actual revision.
3. For an explicit save request, verify the current schema for the journal-only operation on edit_my_portfolio_transaction. Read the actual plan and current revision, identify portfolio and exact complete replacement content. Show it and obtain explicit confirmation of the specific change. Use stable operation ID, expected revision and confirmation only as the exposed schema requires. Never use an unrelated transaction edit or invent an ID.
4. If permissions, revision, unsupported fields or access block the operation, keep the draft unsaved. On stale revision reload and reconfirm; do not overwrite other changes. On success report only verified action_applied and revision; read back if asked or needed to verify.
5. Journal annotations must not modify brokerage economics or send an order. No autonomous reminders or account changes. The user controls review cadence. Read [METHODS.md](METHODS.md).
