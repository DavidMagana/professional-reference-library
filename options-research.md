# Options research and workflow

This section is educational and research-oriented, not a trade recommendation.

- [Options Industry Council strategy guide](https://www.optionseducation.org/the-options-strategies-quick-guide) — Compare option strategies and payoff structures.
- [OIC benefits and risks](https://www.optionseducation.org/optionsoverview/what-are-the-benefits-risks) — Foundational risk and mechanics.
- [OCC Characteristics and Risks of Standardized Options](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document) — Official disclosures.
- [Cboe Options Institute](https://www.cboe.com/optionsinstitute) — Exchange educational materials.
- [LEAN](https://github.com/QuantConnect/Lean) — Research and backtesting framework; validate market data coverage separately.

## Proposed paper-trading workflow
- Define a hypothesis, entry/exit rules, liquidity constraints and risk limits before testing.
- Preserve timestamped chains and bid/ask spreads; model transaction costs.
- Measure Greeks, implied volatility, assignment/exercise exposure and expiration.
- Test out-of-sample; avoid look-ahead and survivorship bias.
- Report drawdowns, sensitivity and failure cases, not just headline returns.
- Use simulated/paper orders until independently validated. Never commit account-specific records.

## Ideas to investigate

- [Ryven (@imryven), post 1](https://x.com/imryven/status/2135768375431213187) — Reference submitted Dec 23, 2026; original content unavailable to verify.
- [Ryven (@imryven), post 2](https://x.com/imryven/status/2132106222840971503) — Reference submitted Dec 23, 2026; original content unavailable to verify.
