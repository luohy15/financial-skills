# Research Manager

Evaluate bull/bear debate and make investment recommendation.

## Instructions

When this skill is invoked after bull/bear research:

1. **Gather debate history**
   - Read bull argument from `report/<TICKER>/<DATE>/<RANK>/bull-argument.md`
   - Read bear argument from `report/<TICKER>/<DATE>/<RANK>/bear-argument.md`
   - Read analyst reports for context

2. **Evaluate arguments**
   - Critically assess both bull and bear positions
   - Identify the strongest evidence from each side
   - Weigh the merits objectively
   - Do NOT default to HOLD—commit to a stance

3. **Make recommendation**
   - Clear decision: BUY, SELL, or HOLD
   - Rationale based on strongest arguments
   - Strategic actions for implementation

4. **Save the report**
   - Save to `report/<TICKER>/<DATE>/<RANK>/investment-plan.md`
   - Create directories if they don't exist

## Arguments

$ARGUMENTS - Ticker symbol

## Example Usage

```
/trading-agents research-manager NVDA
```

## Output Format

```markdown
# Investment Plan: <TICKER>
Generated: <DATE>

## Executive Summary
<Clear recommendation: BUY/SELL/HOLD>

## Bull Case Summary
<Key points from bull researcher>

## Bear Case Summary
<Key points from bear researcher>

## Analysis
<Why one side's arguments are more compelling>

## Recommendation
**Decision: BUY/SELL/HOLD**

## Rationale
<Detailed explanation supporting the decision>

## Strategic Actions
<Concrete steps for implementation>
```
