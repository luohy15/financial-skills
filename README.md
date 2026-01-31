# Financial Skills

Multi-agent stock analysis workflow for Claude Code.

## Installation

```bash
npx skills add luohy15/financial-skills
```

## Usage

```bash
# Full workflow
/trading-agents NVDA

# Specific phase
/trading-agents AAPL analysis

# Single skill
/trading-agents TSLA news-analyst
```

## Workflow

```
Analysis (parallel) → Research Debate → Trading → Risk Analysis
     ↓                      ↓              ↓            ↓
 4 analysts            bull/bear       trader      3 risk views
                        debate        proposal     → final decision
```

## Skills

| Phase | Skills |
|-------|--------|
| Analysis | `news-analyst`, `market-analyst`, `fundamentals-analyst`, `social-analyst` |
| Research | `bull-researcher`, `bear-researcher`, `research-manager` |
| Trading | `trader` |
| Risk | `risk-debate`, `risk-manager` |

## Output

Reports saved to `report/<TICKER>/<DATE>/<RANK>/`

## Requirements

- Claude Code CLI
- Alpha Vantage API key (for market data)

## Setup

Configure Alpha Vantage MCP server:

```bash
claude mcp add -t http finance "https://mcp.alphavantage.co/mcp?apikey=YOUR_API_KEY"
```

Get your free API key at [alphavantage.co](https://www.alphavantage.co/support/#api-key)

## Credits

trading-agents based on [TradingAgents](https://github.com/TauricResearch/TradingAgents)
