# News Analyst

Analyze recent news for a stock ticker and generate a comprehensive report.

## Instructions

When this skill is invoked with a ticker symbol (passed as $ARGUMENTS):

1. **Fetch news data**
   - Use the Alpha Vantage API (see `@skills/alphavantage/SKILL.md` for setup and usage guidelines)
   - Fetch news sentiment using `curl`, saving response to file before processing:
     - `NEWS_SENTIMENT`: `function=NEWS_SENTIMENT&tickers=<TICKER>&limit=50&sort=LATEST`
   - If no ticker provided, prompt the user for one

2. **Analyze the news**
   - Review all articles returned
   - Identify key themes, trends, and market-moving events
   - Assess overall sentiment (positive, negative, neutral)
   - Note any significant price-impacting news

3. **Generate report**
   - Write a comprehensive markdown report including:
     - Executive Summary
     - Key News Events (with dates and sources)
     - Sentiment Analysis
     - Market Implications
     - A markdown table summarizing key points

4. **Save the report**
   - Save to `report/<TICKER>/<DATE>/<RANK>/news-report.md`
   - Date format: YYYY-MM-DD
   - RANK: Sequential number (1, 2, 3...) for multiple runs on same day
   - Create directories if they don't exist

## Arguments

$ARGUMENTS - The stock ticker symbol to analyze (e.g., AAPL, TSLA, NVDA)

## Example Usage

```
/trading-agents news-analyst AAPL
```

This fetches recent news for Apple Inc. and generates a comprehensive analysis report.

## Report Template

```markdown
# News Analysis Report: <TICKER>
Generated: <DATE>

## Executive Summary
<Brief overview of current news landscape and sentiment>

## Key News Events
<Detailed analysis of important news items>

## Sentiment Analysis
<Overall sentiment breakdown with supporting evidence>

## Market Implications
<What this means for traders and investors>

## Summary Table

| Date | Headline | Source | Sentiment | Impact |
|------|----------|--------|-----------|--------|
| ... | ... | ... | ... | ... |
```
