# Trader

Make trading proposal based on investment plan.

## Instructions

When this skill is invoked after research manager:

1. **Gather investment plan**
   - Read investment plan from `report/<TICKER>/<DATE>/<RANK>/investment-plan.md`
   - Read analyst reports for additional context

2. **Formulate trading decision**
   - Analyze the investment plan
   - Consider market conditions and timing
   - Factor in position sizing and risk
   - Make a specific, actionable proposal

3. **Generate proposal**
   - Clear FINAL TRANSACTION PROPOSAL: BUY/SELL/HOLD
   - Entry/exit considerations
   - Position sizing guidance
   - Risk parameters

4. **Save the report**
   - Save to `report/<TICKER>/<DATE>/<RANK>/trader-proposal.md`
   - Create directories if they don't exist

## Arguments

$ARGUMENTS - Ticker symbol

## Example Usage

```
/trading-agents trader NVDA
```

## Output Format

```markdown
# Trading Proposal: <TICKER>
Generated: <DATE>

## Investment Context
<Summary of research manager's recommendation>

## Market Analysis
<Current market conditions and timing considerations>

## Trading Decision
**FINAL TRANSACTION PROPOSAL: BUY/SELL/HOLD**

## Execution Plan
- Entry Strategy: <When/how to enter>
- Position Size: <Recommended allocation>
- Stop Loss: <Risk management level>
- Take Profit: <Target exit>

## Risk Considerations
<Key risks and mitigation>

## Rationale
<Why this trading approach makes sense>
```
