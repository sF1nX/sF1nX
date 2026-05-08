TypeScript / Web3 developer. Working in the x402 agentic-payments ecosystem — building tooling, shipping packages, writing open conventions, and contributing fixes to upstream SDKs.

## Open conventions

- [`x402-signals`](https://github.com/sF1nX/x402-signals) — open convention for x402 services to declare fulfillment SLA, refund policy, and operational signals. v0.1 DRAFT, CC0 1.0. Designed asset- and facilitator-agnostic; first pilot target documented.

## Public packages

- [`x402station-mcp`](https://www.npmjs.com/package/x402station-mcp) — MCP adapter for the x402station pre-flight oracle. 10 tools for agents that need to vet x402 endpoints before paying. Also listed on [Glama](https://glama.ai/mcp/servers/@sF1nX/x402station-mcp).
- [`mastra-x402station`](https://www.npmjs.com/package/mastra-x402station) — pre-flight oracle tools for [Mastra](https://mastra.ai) agents (preflight, forensics, decoy catalog, alternatives, watch alerts, prepaid credits, whats-new diffs).
- [`x402station-middleware`](https://www.npmjs.com/package/x402station-middleware) — drop-in `fetch` wrapper that auto-preflights every x402 call and refuses decoy / zombie / dead endpoints automatically.

## Recent contributions

- [`coinbase/agentkit#1154`](https://github.com/coinbase/agentkit/pull/1154) — x402station action provider for AgentKit.
- [`x402-foundation/x402#2123`](https://github.com/x402-foundation/x402/pull/2123) — ecosystem listing.
- [`daydreamsai/lucid-agents#1629`](https://github.com/daydreamsai/lucid-agents/pull/1629) — `@lucid-agents/x402station` adapter.
- [`punkpeye/awesome-mcp-servers#5335`](https://github.com/punkpeye/awesome-mcp-servers/pull/5335) — Aggregators category entry for `x402station-mcp`.

## Stack

TypeScript · Bun · Node · Next.js · Postgres + TimescaleDB · viem · EVM (Base mainnet) · MCP · EIP-712 · RFC-style spec writing.

## Contact

`hello@x402station.io` — open to questions, OSS collaboration, integration discussions, and spec feedback.
