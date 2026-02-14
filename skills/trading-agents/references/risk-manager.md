# Risk Manager

Final judge who evaluates risk debate and makes final trading decision.

## Instructions

When this skill is invoked after risk debate:

1. **Gather debate history**
   - Read risk debate from `report/<TICKER>/<DATE>/<RANK>/risk-debate.md`
   - Read trader proposal for context
   - Review all analyst reports

2. **Evaluate debate**
   - Summarize strongest arguments from each risk analyst
   - Assess which perspective best fits current conditions
   - Consider the trader's original plan
   - Do NOT default to HOLD—be decisive

3. **Make final decision**
   - Clear recommendation: BUY, SELL, or HOLD
   - Detailed rationale anchored in debate
   - Refined trading plan with risk adjustments

4. **Save the report**
   - Save to `report/<TICKER>/<DATE>/<RANK>/final-decision.md`
   - Create directories if they don't exist

## Arguments

$ARGUMENTS - Ticker symbol

## Example Usage

```
/trading-agents risk-manager NVDA
```

## Output Format

```markdown
# Final Trading Decision: <TICKER>
Generated: <DATE>

## Executive Summary
**FINAL DECISION: BUY/SELL/HOLD**

## Risk Debate Summary

### Risky Analyst Key Points
<Strongest arguments>

### Safe Analyst Key Points
<Strongest arguments>

### Neutral Analyst Key Points
<Strongest arguments>

## Decision Rationale
<Why this decision considering all perspectives>

## Refined Trading Plan
- Action: BUY/SELL/HOLD
- Position Size: <Adjusted for risk>
- Stop Loss: <Risk-adjusted level>
- Take Profit: <Target>
- Time Horizon: <Expected holding period>

## Risk Management
<Specific risk controls and contingencies>

## Conclusion
<Final summary and confidence level>
```
