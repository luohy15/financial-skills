# Social Media & Sentiment Analyst

Analyze social media sentiment, public perception, and company-specific news sentiment.

## Instructions

When this skill is invoked with a ticker symbol (passed as $ARGUMENTS):

1. **Fetch sentiment data**
   - Use the Alpha Vantage API (see `@skills/alphavantage/SKILL.md` for setup and usage guidelines)
   - Fetch news sentiment using `curl`, saving response to file before processing:
     - `NEWS_SENTIMENT`: `function=NEWS_SENTIMENT&tickers=<TICKER>&limit=50&sort=LATEST`
   - Focus on sentiment scores and social media sources
   - If no ticker provided, prompt the user for one

2. **Analyze sentiment**
   - Calculate overall sentiment distribution (bullish/bearish/neutral)
   - Identify sentiment trends over time
   - Note sources (social media vs news outlets)
   - Track sentiment changes around key events
   - Identify viral or high-engagement content

3. **Generate report**
   - Write a comprehensive markdown report including:
     - Sentiment Overview
     - Social Media Buzz
     - Sentiment Trend Analysis
     - Key Discussion Topics
     - Public Perception Assessment
     - Trading Implications
     - A markdown table summarizing sentiment by source

4. **Save the report**
   - Save to `report/<TICKER>/<DATE>/<RANK>/sentiment-report.md`
   - Date format: YYYY-MM-DD
   - RANK: Sequential number (1, 2, 3...) for multiple runs on same day
   - Create directories if they don't exist

## Arguments

$ARGUMENTS - The stock ticker symbol to analyze (e.g., AAPL, TSLA, NVDA)

## Example Usage

```
/trading-agents social-analyst TSLA
```

## Report Template

```markdown
# Sentiment Analysis Report: <TICKER>
Generated: <DATE>

## Sentiment Overview
<Overall sentiment score, distribution breakdown>

## Social Media Buzz
<Key discussions, viral content, influencer mentions>

## Sentiment Trend Analysis
<How sentiment has changed over the analysis period>

## Key Discussion Topics
<Main themes driving sentiment>

## Public Perception Assessment
<Brand perception, investor sentiment, consumer views>

## Trading Implications
<What sentiment suggests for trading decisions>

## Summary Table

| Source | Articles | Avg Sentiment | Trend |
|--------|----------|---------------|-------|
| Twitter/X | ... | ... | ... |
| Reddit | ... | ... | ... |
| News | ... | ... | ... |
```
