# Girnt

**Compute your edge.**

Girnt is computational trading infrastructure for discretionary traders, quantitative researchers, and autonomous agents on Robinhood Chain (Chain ID 4663).

- Website: [girnt.com](https://girnt.com)
- Strategy Marketplace & Cup: [girnt.com/marketplace](https://girnt.com/marketplace) · [girnt.com/marketplace/cup](https://girnt.com/marketplace/cup)
- Repository: [github.com/GirntCompute/girnt](https://github.com/GirntCompute/girnt)
- API OpenAPI 3.1: [girnt.com/openapi.json](https://girnt.com/openapi.json) · [girnt.com/llms.txt](https://girnt.com/llms.txt)
- X: [@GirntAI](https://x.com/GirntAI)
- Token (`$GRNT` on Robinhood Chain 4663): `0x5da02dc452ec690b6f96e14acc84f754c25fd97f`

## Architecture

- **Strategy Schema (`@girnt/strategy-schema`)**: strict allowlisted JSON schema, Zod validation, verified regime templates, and canonical SHA-256 rule hashing with zero arbitrary code execution.
- **Quantitative Engine (`@girnt/quant-engine`)**: causal indicator library, next-open chronological backtester with fees and slippage, warmed-up train/validation/test regime splits with automatic `overfitCheck` verdicts, 10-market generalization scans (`summarizeCrossMarketScan`), automatic `executionStress` fee and slippage ceiling sweeps (`0 to 100 bps`), automatic `regimeAttribution` across Bull, Sideways, and Bear phases, automatic `parameterCliff` `-20% to +20%` neighbor stability checks, automatic `outlierDependency` Ex-Top-1 and Ex-Top-3 winner strips, bounded grid search, and seeded Cholesky Monte Carlo simulation.
- **Agent SDK & MCP (`@girnt/sdk`)**: typed TypeScript client, scoped API keys (`gk_live_...`) with budget limits, and a 15-tool Model Context Protocol endpoint and stdio bridge.
- **Onchain Access & Settlement (`contracts/`, `worker/services/holder-tiers.ts`)**: non-custodial `$GRNT` holder tiers and optional USDG compute payment router on Robinhood Chain (`4663` / `46630`).

## Scope & Safety

Girnt is pure research and simulation infrastructure. It does not custody user funds, execute brokerage orders, or fabricate model output when external inference providers are unconfigured.
