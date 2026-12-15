# Weekly and monthly trading review

## Applicable connector tools
- `valuedge-trading:analyze_trading_performance`

## Workflow

1. Resolve exact inclusive current and comparison date ranges, portfolio and currency. Use comparable completed trading periods or clearly label partial periods. Do not assume user's timezone or verified intraday timing.
2. When exposed and requested, call analyze_trading_performance with from/to and period_review.from/to for the comparison; keep it separate from review, breakdown and include_saved. Use actual plan eligibility; do not automatically issue multiple calls to bypass limits.
3. Compare like-for-like matched sales or observed cycles, P&L basis, currencies, coverage, trade count and recorded fees. Show denominators; avoid interpreting larger total P&L in a longer period as improvement.
4. Identify observed changes and explicitly uncertain explanations. Include a user-chosen process goal, measurement and review date as a conversation note. A weekly review is not a scheduled task; do not create automation.
5. If comparison is limited, show the actual restriction once and offer a basic single-period review if eligible or compare user-provided aggregates locally. Do not imply the user needs to upgrade to read their own accessible records.
