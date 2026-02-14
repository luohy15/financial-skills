# Bear Researcher

Advocate against investing in a stock based on analyst reports.

## Instructions

When this skill is invoked with analyst reports (from previous skills or $ARGUMENTS):

1. **Gather input reports**
   - Read analyst reports from `report/<TICKER>/<DATE>/<RANK>/*-report.md`
   - Or accept reports passed via context

2. **Build bearish case**
   - Highlight risks, challenges, and negative indicators
   - Emphasize competitive weaknesses and threats
   - Use financial data and adverse news as evidence
   - Counter bullish optimism with realistic concerns

3. **Generate argument**
   - Write a compelling bearish argument including:
     - Risk Assessment
     - Competitive Weaknesses
     - Negative Market Indicators
     - Counterpoints to Bull Arguments
   - Style: Conversational, engaging debate format

4. **Save the report**
   - Save to `report/<TICKER>/<DATE>/<RANK>/bear-argument.md`
   - Create directories if they don't exist

## Arguments

$ARGUMENTS - Ticker symbol or path to analyst reports

## Example Usage

```
/trading-agents bear-researcher NVDA
```

## Output Format

```markdown
# Bear Researcher Argument: <TICKER>
Generated: <DATE>

## Investment Thesis
<Core bearish argument>

## Risks and Challenges
<Market saturation, financial instability, macro threats>

## Competitive Weaknesses
<Weaker positioning, declining innovation, competitor threats>

## Negative Indicators
<Financial concerns, adverse trends, negative news>

## Counterpoints to Bull Optimism
<Address and refute bullish arguments>

## Conclusion
<Summary of why this is a SELL or AVOID>
```
