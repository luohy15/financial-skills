# Market Analyst

Analyze stock price action and technical indicators for trading insights.

## Instructions

When this skill is invoked with a ticker symbol (passed as $ARGUMENTS):

1. **Fetch market data**
   - Use the Alpha Vantage API (see `@skills/alphavantage/SKILL.md` for setup and usage guidelines)
   - Fetch the following data using `curl` with `datatype=csv`, saving responses to files before processing:
     - `TIME_SERIES_DAILY`: `function=TIME_SERIES_DAILY&symbol=<TICKER>&outputsize=compact`
     - `SMA` (50-day): `function=SMA&symbol=<TICKER>&interval=daily&time_period=50&series_type=close`
     - `SMA` (200-day): `function=SMA&symbol=<TICKER>&interval=daily&time_period=200&series_type=close`
     - `RSI`: `function=RSI&symbol=<TICKER>&interval=daily&time_period=14&series_type=close`
     - `MACD`: `function=MACD&symbol=<TICKER>&interval=daily&series_type=close`
     - `BBANDS`: `function=BBANDS&symbol=<TICKER>&interval=daily&time_period=20&series_type=close`
     - `ATR`: `function=ATR&symbol=<TICKER>&interval=daily&time_period=14`
   - If no ticker provided, prompt the user for one

2. **Analyze technical indicators**
   - Identify trend direction (using SMAs, price action)
   - Assess momentum (RSI, MACD)
   - Evaluate volatility (Bollinger Bands, ATR)
   - Identify support/resistance levels
   - Look for chart patterns and divergences

3. **Generate report**
   - Write a comprehensive markdown report including:
     - Price Action Summary
     - Trend Analysis
     - Momentum Indicators
     - Volatility Assessment
     - Support/Resistance Levels
     - Trading Implications
     - A markdown table summarizing key indicators

4. **Save the report**
   - Save to `report/<TICKER>/<DATE>/<RANK>/market-report.md`
   - Date format: YYYY-MM-DD
   - RANK: Sequential number (1, 2, 3...) for multiple runs on same day
   - Create directories if they don't exist

## Arguments

$ARGUMENTS - The stock ticker symbol to analyze (e.g., AAPL, TSLA, NVDA)

## Example Usage

```
/trading-agents market-analyst AAPL
```

## Report Template

```markdown
# Market Analysis Report: <TICKER>
Generated: <DATE>

## Price Action Summary
<Recent price movements, volume, key levels>

## Trend Analysis
<SMA crossovers, trend direction, strength>

## Momentum Indicators
<RSI readings, MACD signals, divergences>

## Volatility Assessment
<Bollinger Band width, ATR levels, volatility regime>

## Support/Resistance Levels
<Key price levels to watch>

## Trading Implications
<What the technicals suggest for traders>

## Summary Table

| Indicator | Value | Signal | Interpretation |
|-----------|-------|--------|----------------|
| RSI (14) | ... | ... | ... |
| MACD | ... | ... | ... |
| 50 SMA | ... | ... | ... |
| 200 SMA | ... | ... | ... |
```
