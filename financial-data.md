# Data and financial research

## Primary data sources
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) — Filings and company financial facts.
- [FRED API](https://fred.stlouisfed.org/docs/api/fred/) — Economic time-series data.
- [IBKR API documentation (historical)](https://interactivebrokers.github.io/tws-api/historical_data.html) — Historical market-data requests; verify current documentation on IBKR Campus and subscription permissions.

## Analytics tools
- [DuckDB Python documentation](https://duckdb.org/docs/stable/clients/python/overview) — SQL analytics over CSV, Parquet and other structured data.
- [Polars](https://github.com/pola-rs/polars) — DataFrame processing.
- [Recharts](https://github.com/recharts/recharts) — Interactive charts for React.
- [QuantConnect LEAN](https://github.com/QuantConnect/Lean) — Open-source algorithmic research/backtesting engine; separate engine from any paid data access.

## Project ideas (proposed)
- Earnings tracker: preserve point-in-time reported data, compare four quarters and include year-on-year growth, margins, cash flow and guidance.
- Market data quality notebook: record units, currencies, timestamps, revisions, source licensing and missing observations.
- Reproducible event study: document hypothesis, comparison window, data provenance and sensitivity to assumptions.

Never commit API keys, account credentials, personal holdings or licensed market-data exports.
