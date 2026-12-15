<img alt="ValuEdge" src="assets/valuedge.png" width="64" height="64">

# Investment Research Desk by ValuEdge

Put a stock idea to a test you can repeat next quarter. Build a one-page report with dated financial data, the growth implied by the price, a competing explanation and a specific observation that could overturn the investment thesis.

Choose one of six report formats or ask a narrow question. The Desk includes 108 specialist skills, 16 worksheets and 16 optional ValuEdge connections. Start with the figures below without signing in to ValuEdge.

## Start with one question

| Report | Try this |
| --- | --- |
| Equity research | “A company earned 10 on 10 shares last year and 11 on 12 shares this year. Draft a one-page equity report. At a price of 20, what must EPS reach in five years at 16× to keep the price flat?” |
| Earnings follow-up | “My memo required cash conversion above 80%. This quarter operating cash flow was 36 on profit of 50. Grade the claim and show what I still need to check.” |
| Stock screener dossier | “Screen profitable US stocks with a positive margin of safety. Give me three candidates, one counterexample for each and any known exclusions.” |
| ETF exposure | “I own 10% of my portfolio in A, 50% in an ETF with 8% in A, 30% in a second fund whose holdings are unknown and 10% in cash. Bound my exposure to A.” |
| Watchlist agenda | “Review my ValuEdge watchlist for unresolved research questions. Which idea needs a new filing, and which just needs a fresh quote?” |
| Trading evidence | “Check whether my stock scanner result and my saved historical test describe the same trading rule. Flag timing differences and missing costs.” |

## What an answer looks like

**Earnings rose, but each share earned less.** In the first hypothetical case, the company's additional earnings were spread over more shares.

| Measure | Earlier year | Latest year | Change |
| --- | ---: | ---: | ---: |
| Profit | 10 | 11 | +10.0% |
| Diluted shares | 10 | 12 | +20.0% |
| Earnings per share | 1.00 | 0.917 | −8.3% |

Maintaining a share price of 20 at a 16× exit multiple requires earnings of 1.25 per share. From 11/12 today, that implies about 6.4% annual EPS growth over five years, excluding dividends. This is a hurdle derived from assumptions. It does not forecast earnings.

**What to check next** — If the new shares financed an acquisition, compare the next full period of incremental earnings with dilution. Keep the old EPS basis and record changes separately. Bring the checkpoint back when you want to revisit it. The Desk does not monitor your account in the background.

## Explore the research behind each report

Use one specialist for a narrow question or combine evidence in a report. For example, a stock market briefing can supply context for stock analysis, while technical analysis can check whether a breakout held through the close. A valuation exercise can test a discount rate against the cash the business generates.

The reading notes cover owner earnings, value traps, reinvestment, market expectations and trading discipline. The illustrations are independent exercises. They imply no endorsement by the investors or authors discussed.

## Accounts and troubleshooting

The plugin and all its research instructions are free. Use figures you provide for offline exercises. For connected data, [sign in to ValuEdge](https://valuedge.app/connect) through the host's authorization flow. ValuEdge offers free accounts. Server-side usage limits and existing service entitlements apply, and some connected features require a paid ValuEdge plan. If a service is unavailable, continue with supplied values and label the gaps.

If a result is empty, check the exchange, period and data coverage. If a sign-in expires, reconnect through your client. A blank field is not evidence of a zero value. Avoid including private identifiers in any example or research note.

## What each connection does

All connections use the ValuEdge HTTPS service. The same operation can be present on multiple connections. Only the applicable connection and current tool schema are needed for a given lookup. The catalog and the permissions in your session determine availability.

| Connection | Research task | Service path |
| --- | --- | --- |
| ValuEdge - Stock Research & Portfolio Analysis | Equity research, stock valuation, portfolios, alerts and watchlists | `/mcp` |
| Financial Data by ValuEdge | Company financial statements, comparisons, quotes, price history and plan usage | `/mcp/financial-data` |
| Trading Assistant by ValuEdge | Stock scanner, breakout and pullback setups, candidate saves and risk scenarios | `/mcp/trading-assistant` |
| Dividend Tracker & Data by ValuEdge | Dividend safety, dividend screener, income, calendars and receipts | `/mcp/dividends` |
| Day Trading Journal by ValuEdge | Day trading journal, historical results and hypothetical sizing | `/mcp/day-trading` |
| Investing Research by ValuEdge | Investing research, fair value and margin of safety | `/mcp/value-investing` |
| Trading Journal & Backtesting by ValuEdge | Trading performance, journal entries, strategy discovery and backtesting | `/mcp/trading` |
| Stock Screener - ValuEdge | Stock screening by market, financial conditions and technical filters | `/mcp/screener` |
| Congress & Insider Stock Tracker by ValuEdge | Insider filings, congressional disclosures and ownership | `/mcp/ownership` |
| Stock Market News & Data | Stock market data, news, market movers, dated prices and catalysts | `/mcp/market-data` |
| Broker Sync by ValuEdge | Brokerage linking, synchronized holdings, activity and exposure | `/mcp/broker-sync` |
| Quant Stock Research | Quantitative screening and peer comparisons | `/mcp/quant` |
| Technical Analysis by ValuEdge | Technical analysis of a resolved listing | `/mcp/technical-analysis` |
| Stock Analysis - ValuEdge | Stock analysis, business fundamentals and valuation comparisons | `/mcp/stock-analysis` |
| Portfolio Tracker by ValuEdge | Portfolio analysis and manual tracker records | `/mcp/portfolio` |
| Stock Watchlist Tracker - ValuEdge | Watchlists, folders and ticker changes | `/mcp/watchlist` |

## Install and test

For a local test in Grok Build or Cursor, clone this repository into the local plugin directory, then restart the app or run Developer: Reload Window.

```sh
git clone https://github.com/valuedge-app/investment-research-desk.git ~/.cursor/plugins/local/investment-research-desk
```

1. In Customize, confirm the plugin is available and inspect the skills and MCP servers. On a managed device, local plugin imports must be allowed.
2. Ask for the ETF exposure report in the example above. With a fully disclosed first fund and no other holdings, the known weight is 14% and the upper bound is 44%. The 30% opaque fund accounts for the gap. No ValuEdge connection is needed.
3. Try the earnings follow-up. A result of 72% misses the 80% threshold by 8 percentage points. A single quarter does not establish a trend.
4. To test connected research, authorize only the stock screener with your own account, then use the screener example. Confirm the filters, visible matches and data limits. Do not save a list or change account data during this test.

With the Grok Build CLI, use a fresh test profile with no other copies of the plugin. Run these commands from the cloned repository after reviewing the files. Approve local installation only if you trust the code.

```sh
grok plugin validate .
grok plugin install .
grok plugin details investment-research-desk
grok inspect
```

Look for 114 skills and 16 MCP servers from this plugin. No API keys or sample customer records are included. Connected tools may require sign-in.

## Data, controls and limits

- The plugin can perform local calculations from supplied numbers. The exercises use transparent formulas, worked examples and Markdown worksheets. No local program or package installation is needed for these calculations.
- A connected task sends the relevant request fields to ValuEdge. Depending on the task these may include symbols, filter criteria, dates, selected account records, transaction details or confirmed journal fields. Account lookups can return private holdings and history to your client. Do not paste credentials or authentication codes. Use the authorized connection flow.
- Account changes require your request, a preview, confirmation and the relevant permission. Examples include a watchlist change, a manual portfolio correction, a saved candidate, a journal annotation, a brokerage connection or a saved historical simulation. Records created through these operations can persist in ValuEdge. Some settings and import operations may be unavailable in your session. Review a sanitized preview before transferring any selected rows.
- Use only the specific figures you want analyzed. Keep private statements, login codes, transcripts and other personal documents out of research prompts. Do not attach files. This edition is intended for adults.
- Dates, coverage and price adjustments matter. Data can be delayed, daily, cached, incomplete or unavailable. Fair value is a model estimate. Backtests depend on timing, sample size, fees and assumptions. Past performance does not guarantee future results.
- Research and education only. You make investment decisions. The plugin cannot place orders, move funds or change subscriptions.

[Setup](https://valuedge.app/connect) · [Terms](https://valuedge.app/terms) · [Privacy](https://valuedge.app/privacy) · [Support](https://valuedge.app/contact)
