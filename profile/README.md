# Girnt

**Compute your edge.**

Girnt is on-demand computational trading infrastructure for discretionary traders, quantitative researchers, and autonomous agents.

- Website: [girnt.com](https://girnt.com)
- Repository: [github.com/GirntCompute/girnt](https://github.com/GirntCompute/girnt)
- API OpenAPI 3.1: [girnt.com/api/v1/openapi.json](https://girnt.com/api/v1/openapi.json)
- X: [@GrintAI](https://x.com/GrintAI)
- CA: 0x5da02dc452ec690b6f96e14acc84f754c25fd97f


## Architecture

- **Strategy Schema (`@girnt/strategy-schema`)**: strict allowlisted JSON schema, Zod validation, and canonical SHA-256 rule hashing with zero arbitrary code execution.
- **Quantitative Engine (`@girnt/quant-engine`)**: causal indicator library, next-open chronological backtester with fees and slippage, train/validation/test regime splits, bounded grid search, and seeded Cholesky Monte Carlo simulation.
- **Agent SDK & MCP (`@girnt/sdk`)**: typed TypeScript client, scoped API keys (`gk_live_...`) with budget limits, and a 12-tool Model Context Protocol stdio bridge.
- **Settlement (`contracts/`)**: optional non-custodial USDG compute payment router for Robinhood Chain (`4663` / `46630`).

## Scope & Safety

Girnt is pure research and simulation infrastructure. It does not custody user funds, execute brokerage orders, or fabricate model output when external inference providers are unconfigured.
