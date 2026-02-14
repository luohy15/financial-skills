# Trading Agents

Run the complete TradingAgents workflow for comprehensive stock analysis.

> Based on [TradingAgents](https://github.com/TauricResearch/TradingAgents)

## Full Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│                        PHASE 1: ANALYSIS                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ News Analyst │  │Market Analyst│  │Fundamentals  │          │
│  │              │  │              │  │   Analyst    │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                 │                  │                  │
│  ┌──────┴─────────────────┴──────────────────┴───────┐         │
│  │              Social Media Analyst                  │         │
│  └────────────────────────┬──────────────────────────┘         │
└───────────────────────────┼─────────────────────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                    PHASE 2: RESEARCH DEBATE                     │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐         ┌──────────────┐                     │
│  │Bull Researcher│◄──────►│Bear Researcher│                    │
│  │  (Advocates   │ Debate │  (Advocates   │                    │
│  │   for BUY)    │        │  against BUY) │                    │
│  └───────┬───────┘        └───────┬───────┘                    │
│          └────────────┬───────────┘                            │
│                       ▼                                         │
│            ┌──────────────────┐                                │
│            │ Research Manager │                                │
│            │ (Investment Plan)│                                │
│            └────────┬─────────┘                                │
└─────────────────────┼───────────────────────────────────────────┘
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                      PHASE 3: TRADING                           │
├─────────────────────────────────────────────────────────────────┤
│                    ┌──────────┐                                 │
│                    │  Trader  │                                 │
│                    │(Proposal)│                                 │
│                    └────┬─────┘                                 │
└─────────────────────────┼───────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                    PHASE 4: RISK ANALYSIS                       │
├─────────────────────────────────────────────────────────────────┤
│  ┌────────────┐    ┌────────────┐    ┌────────────┐            │
│  │   Risky    │◄──►│  Neutral   │◄──►│    Safe    │            │
│  │  Analyst   │    │  Analyst   │    │  Analyst   │            │
│  │(Aggressive)│    │ (Balanced) │    │(Conservative)│          │
│  └─────┬──────┘    └─────┬──────┘    └─────┬──────┘            │
│        └─────────────────┼─────────────────┘                   │
│                          ▼                                      │
│               ┌──────────────────┐                             │
│               │   Risk Manager   │                             │
│               │(Final Decision)  │                             │
│               └──────────────────┘                             │
└─────────────────────────────────────────────────────────────────┘
```

## Instructions

When this skill is invoked with a ticker symbol (passed as $ARGUMENTS):

1. **Parse arguments**
   - Format: `<TICKER> [phase|skill]`
   - If only ticker: run FULL workflow
   - Optional: specify phase or individual skill

2. **Execute workflow phases**

   **Phase 1: Analysis** (parallel)
   - `/trading-agents news-analyst <TICKER>`
   - `/trading-agents market-analyst <TICKER>`
   - `/trading-agents fundamentals-analyst <TICKER>`
   - `/trading-agents social-analyst <TICKER>`

   **Phase 2: Research Debate**
   - `/trading-agents bull-researcher <TICKER>`
   - `/trading-agents bear-researcher <TICKER>`
   - `/trading-agents research-manager <TICKER>`

   **Phase 3: Trading**
   - `/trading-agents trader <TICKER>`

   **Phase 4: Risk Analysis**
   - `/trading-agents risk-debate <TICKER>`
   - `/trading-agents risk-manager <TICKER>`

3. **Determine RANK**
   - Check existing directories in `report/<TICKER>/<DATE>/`
   - Use next sequential number (1, 2, 3...)
   - Create directory `report/<TICKER>/<DATE>/<RANK>/`

4. **Generate final summary**
   - Compile results from all phases
   - Save to `report/<TICKER>/<DATE>/<RANK>/trading-summary.md`

## Arguments

$ARGUMENTS - Ticker and optional workflow control

## Example Usage

```bash
# Full workflow
/trading-agents NVDA

# Run only analysis phase
/trading-agents AAPL analysis

# Run only specific skill
/trading-agents TSLA news-analyst

# Run from a specific phase
/trading-agents MSFT from:research
```

## Available Skills

| Phase | Skill | Command | Description |
|-------|-------|---------|-------------|
| Analysis | News | `/trading-agents news-analyst` | News sentiment analysis |
| Analysis | Market | `/trading-agents market-analyst` | Technical indicators |
| Analysis | Fundamentals | `/trading-agents fundamentals-analyst` | Financial statements |
| Analysis | Social | `/trading-agents social-analyst` | Social media sentiment |
| Research | Bull | `/trading-agents bull-researcher` | Bullish case |
| Research | Bear | `/trading-agents bear-researcher` | Bearish case |
| Research | Manager | `/trading-agents research-manager` | Investment decision |
| Trading | Trader | `/trading-agents trader` | Trading proposal |
| Risk | Debate | `/trading-agents risk-debate` | Risk perspectives |
| Risk | Manager | `/trading-agents risk-manager` | Final decision |

## Output Files

All reports saved to `report/<TICKER>/<DATE>/<RANK>/`:

```
report/
└── NVDA/
    └── 2026-01-31/
        ├── 1/                    # First run of the day
        │   ├── news-report.md
        │   ├── market-report.md
        │   ├── fundamentals-report.md
        │   ├── sentiment-report.md
        │   ├── bull-argument.md
        │   ├── bear-argument.md
        │   ├── investment-plan.md
        │   ├── trader-proposal.md
        │   ├── risk-debate.md
        │   ├── final-decision.md
        │   └── trading-summary.md
        └── 2/                    # Second run of the day
            └── ...
```

## Summary Template

```markdown
# Trading Agents Summary: <TICKER>
Generated: <DATE>

## Final Decision
**RECOMMENDATION: BUY/SELL/HOLD**

## Analysis Phase Summary
| Analyst | Key Finding | Sentiment |
|---------|-------------|-----------|
| News | ... | ... |
| Market | ... | ... |
| Fundamentals | ... | ... |
| Social | ... | ... |

## Research Debate Summary
- **Bull Case**: ...
- **Bear Case**: ...
- **Research Manager Decision**: ...

## Trading Proposal
- **Trader Recommendation**: ...
- **Entry/Exit Strategy**: ...

## Risk Assessment
| Perspective | View | Key Concern |
|-------------|------|-------------|
| Risky | ... | ... |
| Safe | ... | ... |
| Neutral | ... | ... |

## Final Verdict
**Action**: BUY/SELL/HOLD
**Confidence**: High/Medium/Low
**Position Size**: ...
**Stop Loss**: ...
**Take Profit**: ...
```
