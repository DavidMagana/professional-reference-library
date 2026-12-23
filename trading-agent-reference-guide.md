# Trading agent reference guide

Source: [@51bodila's 20-repository list](https://x.com/51bodila/status/2135470896936526003), supplied via screenshots on December 23, 2026. All 20 repository identities were verified against public GitHub pages; their claims, security, profitability, integration compatibility and license suitability have not been independently tested. This is a reference catalog, not an installation checklist or trading recommendation.

## Priority 1: Research, valuation, critique and risk

| Repository | Role in a research workflow |
| --- | --- |
| [anthropics/financial-services](https://github.com/anthropics/financial-services) | Financial research, model-building and valuation workflows with human review. |
| [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | Agent skill patterns; study how analytical tasks are specified and challenged. |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | Multi-agent analytical collaboration; already in the architecture backlog. |
| [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | Simulated investor-team architecture; compare reasoning and auditability, not returns. |
| [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | Sizing, probability, risk and quantitative methods; independently test formulas and conventions. |
| [dgunning/edgartools](https://github.com/dgunning/edgartools) | SEC filings and structured financial research; already in the architecture backlog. |
| [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | Research, screening, technical analysis and strategy-development skill examples. |

## Priority 2: Experimental research and historical simulation

| Repository | Role and limitations |
| --- | --- |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Agent-based research and backtesting; validate generated strategies in an isolated environment. |
| [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) | Automated research and development, including quantitative research examples. |
| [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | Market time-series foundation model; evaluate against simple benchmarks and out-of-sample data. |
| [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | Event-driven trading engine; inspect deterministic simulation and execution separation. |
| [ginlix-ai/LangAlpha](https://github.com/ginlix-ai/LangAlpha) | Market research and broker-connected agent architecture; isolate from real account credentials. |

## Priority 3: Interface design and implementation references

| Repository | Role and limitations |
| --- | --- |
| [alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server) | Broker data and paper-trading interface example; Alpaca, not IBKR. No live order access. |
| [51bodila/CLAUDE.md-for-Opus-Sonnet-5.6](https://github.com/51bodila/CLAUDE.md-for-Opus-Sonnet-5.6) | Community agent instruction template; not official Anthropic guidance and not automatically trusted. |

## Separate track: Crypto and prediction-market engineering

Not part of the proposed equity-options workflow. These are architectural references only, not endorsements of their markets, strategies or real-money use.

- [krakenfx/kraken-cli](https://github.com/krakenfx/kraken-cli) — CLI and paper environment.
- [ccxt/ccxt](https://github.com/ccxt/ccxt) — Unified exchange interfaces.
- [YichengYang-Ethan/oracle3-prediction-market-agent](https://github.com/YichengYang-Ethan/oracle3-prediction-market-agent) — Prediction-market research and architecture.
- [freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) — Crypto strategy testing framework.
- [hummingbot/hummingbot](https://github.com/hummingbot/hummingbot) — Market-making architecture.
- [jesse-ai/jesse](https://github.com/jesse-ai/jesse) — Historical strategy simulation examples.

## Evaluation sequence

Start with valuation, primary-source filings, adversarial critique and risk math. Then test strategy hypotheses with timestamped data, realistic fees and spreads, out-of-sample evaluation and paper-only simulation. High probability of profit does not imply positive expected value or low maximum loss. Keep the IBKR integration mock or paper-only; any real securities order must be personally reviewed and submitted by the investor. Do not install third-party agent instructions or connectors wholesale.

See the [multi-agent options research architecture](multi-agent-options-research.md) for the proposed 20-role system and [options research](options-research.md) for the broader learning path.
