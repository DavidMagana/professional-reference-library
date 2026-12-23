# Human-in-the-loop options research system

**Status:** proposed architecture and evaluation backlog, not a deployed or validated trading system. The goal is a reproducible research and paper-trading environment, not autonomous real-money execution or investment advice.

## Architecture

A stateful Python orchestrator coordinates specialized analytical roles. Model-generated findings remain advisory; structured evidence and explicit human review precede simulated order construction. Deterministic checks cannot be overruled by model consensus. Any real securities order requires the investor to review and personally submit it through the broker.

| Role | Responsibility |
| --- | --- |
| Chief of Staff | Coordinate tasks and consolidate evidence into a consistent review record. |
| Morning Briefing | Summarize overnight developments and the economic calendar. |
| Company Research | Examine business models, competitors, fundamentals and thesis evidence. |
| Earnings Transcript | Extract guidance, management concerns and unresolved questions. |
| SEC Filings | Flag material disclosures, accounting changes and risks. |
| Newswire | Track timely developments with source and timestamp. |
| Catalyst | Maintain a calendar of earnings, economic releases and corporate events. |
| Valuation | Record assumptions, scenarios, comparisons and sensitivity. |
| Options Scanner | Assess data completeness, liquidity and volatility measures. |
| Options Advisor | Explain candidate strategy structures, tradeoffs and assignment exposure. |
| Trade Builder | Produce a human-reviewable, simulated multi-leg proposal and assumptions. |
| Trade Risk | Calculate modeled maximum loss, Greeks, sizing and margin exposure. |
| Portfolio Risk | Examine aggregate exposures, concentration, correlation and drawdowns. |
| Devil’s Advocate | Seek contradictory evidence and possible failure modes. |
| Backtesting | Test historical hypotheses with realistic costs and fills. |
| Execution | Simulated broker adapter and paper-order lifecycle; never submit real orders autonomously. |
| Position Monitoring | Reconcile simulated fills, expiration and assignment risks. |
| Trading Journal | Record decisions, assumptions, outcomes and lessons. |
| Performance | Compare paper, historical and independently recorded live outcomes after costs. |
| System Watchdog | Detect stale data, failed connections, duplicate proposal IDs and incomplete records. |

## Proposed evaluation path

1. Use public or synthetic inputs first; build a repeatable, dated evidence pack, not a recommendation or an order.
2. Validate structured outputs, citations and missing-data behavior. Pause for human review before a simulated trade enters the test environment.
3. Test historical results on point-in-time data, account for spreads and fees, and use out-of-sample evaluation. Document data entitlement, survivorship and look-ahead limitations.
4. Use a mock or broker paper environment with no live brokerage credentials, test fail-closed behavior, and reconcile simulated transactions.
5. Compare latency, research coverage, reproducibility, evidence quality and cost. Document actual measurements, errors and limitations.
6. Keep live investing separate: no automated real-money order placement; the investor must personally review and submit any live order.

## Data and tooling to investigate

- Official SEC filings and issuer communications; economic series from FRED.
- IBKR market-data documentation, ORATS, OPRA, TradingView, Koyfin and OptionStrat are candidate research or visualization sources. They may require subscriptions, licenses, or data entitlements. Confirm current terms and access before integrating; do not publish licensed data.
- QuantConnect/LEAN is a backtesting candidate. Keep the source data, simulation assumptions, code revision and results traceable.
- Model choice and local workstation versus hosted execution are open implementation decisions. Measure actual latency, compute cost and reliability rather than assume a particular hardware or model is necessary.
- DuckDB or SQLite may support a local research journal. Do not commit secrets, account statements, personal holdings or order records.

## Repository evaluation backlog

Checked December 23, 2026 using public GitHub metadata. Existence, repository status and stated scope are verified; code, dependency safety, license applicability, broker compatibility, investment performance and risk controls remain untested. Examples that automate execution are reference material only, not recommendations to connect them to a live brokerage account.

### Orchestration and research agents
- [LangGraph](https://github.com/langchain-ai/langgraph) — Stateful orchestration and human review; strong foundational candidate.
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) — Typed agent interfaces and validation.
- [TradingAgents](https://github.com/TauricResearch/TradingAgents) — Multi-agent financial research example; examine evidence and role separation.
- [AI Trading Lab](https://github.com/david-sanchezperez/ai-trading-lab) — Public case-study snapshot describing local modeling, retrieval and IBKR paper trading; no detected license, so review rights before reuse.
- [FinanceAgent-LangGraph](https://github.com/aakarsh31/FinanceAgent-LangGraph) — Specialist financial research workflow; proposed compliance-gate claim has not been validated.

### Financial data and analysis
- [OpenBB](https://github.com/openbq-org/OpenBB) — Typed financial-data platform; current canonical repository has moved from OpenBB-finance.
- [Awesome OpenBB](https://github.com/OpenBB-finance/awesome-openbb) — Reference index of ecosystem projects; **archived**, use historically.
- [EdgarTools](https://github.com/dgunning/edgartools) — Python interface for SEC filing research.
- [Options Analytics Agent](https://github.com/nuglifeleoji/Options-Analytics-Agent) — Agent-based options analysis example; data-access and licensing requirements need review.
- [Awesome Agentic Trading](https://github.com/orangejustin/awesome-agentic-trading) — Discovery index; independently assess each project.

### Options modeling and risk references
- [OpenclawDerivativeTrading](https://github.com/Alexanderk30/OpenclawDerivativeTrading) — Multi-agent options project; repository describes Alpaca, not IBKR. Review architecture only.
- [Oxotradex](https://github.com/palakv07/Oxotradex) — Describes defined-risk strategies and deterministic checks. Treat safety and performance claims as unproven.
- [Auto Options Trader](https://github.com/alpha2phi/auto-options-trader) — Automated options example; specific strategies and compatibility not validated.
- [Options Analyzer](https://github.com/chelms9/options-analyzer) — Greeks, volatility surfaces and arbitrage analysis candidate.
- [QuantLib](https://github.com/quantlib/QuantLib) — Quantitative pricing and risk library; assess conventions and binding versions.

### Historical simulation
- [LEAN](https://github.com/QuantConnect/Lean) — Algorithmic research and simulation engine; confirm data availability separately.
- [vectorbt](https://github.com/polakowo/vectorbt) — Vectorized research/backtesting candidate; validate multi-leg options and fill assumptions.

### Simulated broker integration, monitoring and reconciliation
- [ib_async](https://github.com/ib-api-reloaded/ib_async) — Maintained successor to ib_insync. Verify current IBKR compatibility; its primary documentation states recent TWS/Gateway releases require the current protobuf-compatible major version. The originally suggested ib-api-reloaded/ib_insync URL returned HTTP 404.
- [samvid-trading-core](https://github.com/AshishTalpada/samvid-trading-core) — Describes agent coordination, broker reconciliation and risk controls; inspect in isolation only.
- [new-ibkr-trader](https://github.com/trustdan/new-ibkr-trader) — IBKR-oriented project; specific strategy and architecture claims not validated.
- [ibkr-llm-assistant](https://github.com/omdv/ibkr-llm-assistant) — LLM-oriented IBKR project; evaluate read-only interface ideas without granting order permissions.
- [ThetaGang](https://github.com/fatmeat/thetagang) — IBKR bot example for historical comparison; not an endorsement of its strategy or returns.

## Initial shortlist

Evaluate LangGraph, Pydantic AI, OpenBB, EdgarTools, QuantLib and LEAN first. Consider ib_async only in an isolated mock/paper environment. Study the specialist projects for architecture rather than trusting their strategy or risk claims. No licensing or data purchase is authorized by inclusion here.

