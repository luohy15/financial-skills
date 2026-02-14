# Risk Debate

Conduct risk analysis debate between Risky, Safe, and Neutral analysts.

## Instructions

When this skill is invoked after trader proposal:

1. **Gather context**
   - Read trader proposal from `report/<TICKER>/<DATE>/<RANK>/trader-proposal.md`
   - Read all analyst reports for data

2. **Simulate three-way debate**

   **Risky Analyst** advocates for:
   - High-reward opportunities
   - Bold strategies
   - Growth potential even with elevated risk

   **Safe/Conservative Analyst** advocates for:
   - Asset protection
   - Minimizing volatility
   - Steady, reliable growth
   - Risk mitigation

   **Neutral Analyst** advocates for:
   - Balanced perspective
   - Weighing both upsides and downsides
   - Moderate, sustainable strategy

3. **Generate debate**
   - Each analyst presents their view
   - Analysts counter each other's arguments
   - Focus on trader's decision and risk implications

4. **Save the report**
   - Save to `report/<TICKER>/<DATE>/<RANK>/risk-debate.md`
   - Create directories if they don't exist

## Arguments

$ARGUMENTS - Ticker symbol

## Example Usage

```
/trading-agents risk-debate NVDA
```

## Output Format

```markdown
# Risk Analysis Debate: <TICKER>
Generated: <DATE>

## Trader's Proposal
<Summary of the trading decision being evaluated>

---

## Risky Analyst Argument
<Bold case for accepting/increasing risk>

### Key Points
- Growth opportunity analysis
- Upside potential
- Counter to conservative concerns

---

## Safe Analyst Argument
<Conservative case for reducing/avoiding risk>

### Key Points
- Risk assessment
- Potential downsides
- Counter to aggressive assumptions

---

## Neutral Analyst Argument
<Balanced perspective>

### Key Points
- Weighing both sides
- Moderate approach benefits
- Critique of extreme positions

---

## Debate Summary
| Perspective | Recommendation | Key Concern |
|-------------|---------------|-------------|
| Risky | ... | ... |
| Safe | ... | ... |
| Neutral | ... | ... |
```
