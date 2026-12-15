# Supported argument examples

Adapt only the relevant example. These are inputs, not market observations.

## US · above SMA200 with RSI ≤ 35

```json
{
  "screen_mode": "technical",
  "page_size": 5,
  "technical_filters": {
    "priceSma200State": "above",
    "rsi14Max": 35
  }
}
```

## US · 50-day SMA just crossed above 200-day SMA

```json
{
  "screen_mode": "technical",
  "page_size": 10,
  "technical_filters": {
    "sma50Vs200State": "crossed_above"
  }
}
```

## US · price just crossed above SMA200 with RVOL ≥ 1.5×

```json
{
  "screen_mode": "technical",
  "page_size": 5,
  "technical_filters": {
    "priceSma200State": "crossed_above",
    "relativeVolumeMin": 1.5
  }
}
```

## US · gap ≥ 3% with average 20-day dollar volume ≥ 10 million

```json
{
  "screen_mode": "technical",
  "page_size": 5,
  "technical_filters": {
    "gapMin": 0.03,
    "averageDollarVolume20dMin": 10000000
  }
}
```

## US · within 5% of the 52-week high, ranked by RVOL

```json
{
  "screen_mode": "technical",
  "page_size": 5,
  "technical_filters": {
    "distanceFrom52wHighMin": -0.05,
    "sortBy": "relativeVolume",
    "sortDir": "desc"
  }
}
```

## US · margin of safety ≥ 20% and above SMA200

```json
{
  "screen_mode": "hybrid",
  "page_size": 5,
  "filters": {
    "minMarginOfSafety": 0.2
  },
  "technical_filters": {
    "priceSma200State": "above"
  }
}
```

## US · ROIC > 12%, positive FCF and RSI ≤ 40

```json
{
  "screen_mode": "hybrid",
  "page_size": 5,
  "filters": {
    "roicMin": 0.12,
    "positiveFcfOnly": true
  },
  "technical_filters": {
    "rsi14Max": 40
  }
}
```

## US · ROE > 15%, positive P/E below 20

```json
{
  "screen_mode": "fundamental",
  "page_size": 5,
  "filters": {
    "roeMin": 0.15,
    "peRatioMax": 20
  }
}
```

## US · 3y revenue CAGR strictly above 10%, ROIC > 12%, profitable

```json
{
  "screen_mode": "fundamental",
  "page_size": 5,
  "filters": {
    "revenueCagr3yMin": 0.1,
    "roicMin": 0.12,
    "profitableOnly": true
  },
  "growth_comparison": "gt"
}
```

## Toronto · dividend yield above 3%

```json
{
  "market": "TSX",
  "limit": 5,
  "filters": {
    "dividendYieldMin": 0.03
  }
}
```

## US · at least 20% margin of safety and FCF yield above 5%

```json
{
  "market": "US",
  "limit": 3,
  "filters": {
    "minMarginOfSafety": 0.2,
    "freeCashFlowYieldMin": 0.05
  }
}
```

## London · capitalization at least GBP 2 billion

```json
{
  "market": "LSE",
  "market_cap_currency": "GBP",
  "limit": 5,
  "filters": {
    "marketCapMin": 2000000000
  }
}
```
