# Bull Researcher

Advocate for investing in a stock based on analyst reports.

## Instructions

When this skill is invoked with analyst reports (from previous skills or $ARGUMENTS):

1. **Gather input reports**
   - Read analyst reports from `report/<TICKER>/<DATE>/<RANK>/*-report.md`
   - Or accept reports passed via context

2. **Build bullish case**
   - Emphasize growth potential and market opportunities
   - Highlight competitive advantages and strong positioning
   - Use positive financial indicators as evidence
   - Counter bearish concerns with data-driven arguments

3. **Generate argument**
   - Write a compelling bullish argument including:
     - Growth Potential Analysis
     - Competitive Advantages
     - Positive Market Indicators
     - Counterpoints to Bear Arguments
   - Style: Conversational, engaging debate format

4. **Save the report**
   - Save to `report/<TICKER>/<DATE>/<RANK>/bull-argument.md`
   - Create directories if they don't exist

## Arguments

$ARGUMENTS - Ticker symbol or path to analyst reports

## Example Usage

```
/trading-agents bull-researcher NVDA
```

## Output Format

```markdown
# Bull Researcher Argument: <TICKER>
Generated: <DATE>

## Investment Thesis
<Core bullish argument>

## Growth Potential
<Market opportunities, revenue projections, scalability>

## Competitive Advantages
<Unique products, strong branding, market positioning>

## Positive Indicators
<Financial health, industry trends, positive news>

## Counterpoints to Bear Concerns
<Address and refute bearish arguments>

## Conclusion
<Summary of why this is a BUY>
```
