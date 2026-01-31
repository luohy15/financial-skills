# Fundamentals Analyst

Analyze company fundamentals including financials, balance sheet, cash flow, and income statements.

## Instructions

When this skill is invoked with a ticker symbol (passed as $ARGUMENTS):

1. **Fetch fundamental data**
   - Use `mcp__finance__TOOL_CALL` with these tools:
     - `COMPANY_OVERVIEW`: `{"symbol": "<TICKER>"}`
     - `BALANCE_SHEET`: `{"symbol": "<TICKER>"}`
     - `CASH_FLOW`: `{"symbol": "<TICKER>"}`
     - `INCOME_STATEMENT`: `{"symbol": "<TICKER>"}`
   - If no ticker provided, prompt the user for one

2. **Analyze the fundamentals**
   - Review company profile and business description
   - Analyze key financial ratios (P/E, P/B, ROE, ROA, etc.)
   - Examine balance sheet health (assets, liabilities, equity)
   - Assess cash flow trends (operating, investing, financing)
   - Review income statement (revenue, margins, earnings growth)

3. **Generate report**
   - Write a comprehensive markdown report including:
     - Company Overview
     - Key Financial Ratios
     - Balance Sheet Analysis
     - Cash Flow Analysis
     - Income Statement Analysis
     - Investment Implications
     - A markdown table summarizing key metrics

4. **Save the report**
   - Save to `report/<TICKER>/<DATE>/<RANK>/fundamentals-report.md`
   - Date format: YYYY-MM-DD
   - RANK: Sequential number (1, 2, 3...) for multiple runs on same day
   - Create directories if they don't exist

## Arguments

$ARGUMENTS - The stock ticker symbol to analyze (e.g., AAPL, TSLA, NVDA)

## Example Usage

```
/fundamentals-analyst AAPL
```

## Report Template

```markdown
# Fundamentals Analysis Report: <TICKER>
Generated: <DATE>

## Company Overview
<Business description, sector, industry>

## Key Financial Ratios
<P/E, P/B, ROE, ROA, debt ratios, etc.>

## Balance Sheet Analysis
<Assets, liabilities, equity trends>

## Cash Flow Analysis
<Operating, investing, financing cash flows>

## Income Statement Analysis
<Revenue, margins, earnings trends>

## Investment Implications
<What the fundamentals suggest for investors>

## Summary Table

| Metric | Value | Industry Avg | Assessment |
|--------|-------|--------------|------------|
| ... | ... | ... | ... |
```
