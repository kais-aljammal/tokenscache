<p align="center">
  <img src="assets/hero-banner.svg" alt="TokensCache — AI Token Waste Elimination & Cache Layer" width="100%" />
</p>

<p align="center">
  <strong>AI token waste elimination &amp; intelligent caching for multi-provider agents.</strong><br />
  <code>exact match → semantic reuse → optimize → budget → provider</code>
</p>

<p align="center">
  <img alt="Series" src="https://img.shields.io/badge/SERIES-004-d62828?style=for-the-badge&labelColor=111114" />
  <a href="https://github.com/kais-aljammal/tokenscache/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/kais-aljammal/tokenscache/ci.yml?style=for-the-badge&label=CI&labelColor=111114&color=f5efe0" /></a>
  <img alt="Version" src="https://img.shields.io/badge/VERSION-v1.0.0-0a0a0a?style=for-the-badge&labelColor=111114" />
  <img alt="Node" src="https://img.shields.io/badge/NODE-%3E%3D20-0a0a0a?style=for-the-badge&labelColor=111114" />
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/LICENSE-MIT-242429?style=for-the-badge&labelColor=111114" /></a>
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="#verified-results">Results</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#configuration-reference">Config</a> &nbsp;·&nbsp;
  <a href="docs/license-audit.md">License Audit</a>
</p>

---

## Why It Exists

Agents repeat themselves — same plans, same tool dumps, same boilerplate. **TokensCache** sits in front of your LLM calls to cut wasted tokens without degrading outputs:

- **Multi-tier caching**: exact + semantic matches across `L1` memory → `L2` IndexedDB → `L3` SQLite.
- **Prompt optimization**: tool pruning, history compression, output shaping, and cache alignment.
- **Real-dollar budgets**: ledger tracking with `warn`, `downgrade`, or `block` enforcement.
- **Zero output drift**: verified across 10 multi-turn coding-agent integration scenarios.

---

## Architecture

```mermaid
flowchart LR
    REQ["Agent Request"] --> CR["CacheRouter\nL1 → L2 → L3 → Semantic"]
    CR -->|Hit| OUT["Cached Response\n($0 upstream)"]
    CR -->|Miss| OPT["Optimizer\nPrune · Compress · Shape · Align"]
    OPT --> BUD["BudgetEnforcer\nEstimate · Warn · Downgrade · Block"]
    BUD --> PROV["Providers\nOpenAI · Anthropic · Gemini"]
```

| Layer | Module | Role |
| :--- | :--- | :--- |
| **L1** | `l1-memory.ts` | In-memory LRU exact-match cache |
| **L2** | `l2-browser.ts` | Browser IndexedDB persistence (`tokenscache/browser`) |
| **L3** | `l3-local.ts` | SQLite + embedding ANN search |
| **Semantic** | `semantic-match.ts` | Cosine similarity with `static-threshold` / `verified-decision` policies |
| **Optimizer** | `optimizer/*` | Tool pruning, history compression, output shaping, cache alignment |
| **Budget** | `budget/*` | Real-dollar ledger, pricing sync, and downgrade routing |
| **Providers** | `providers/*` | Unified multi-provider adapter interface |

---

## Verified Results

All benchmarks below come from the automated test suite (zero API keys required). Reproduce with `npm test` and `npm run cashier-compare`.

| Suite | Metric | Without | With TokensCache | Savings |
| :--- | :--- | :---: | :---: | :---: |
| **Unit + Integration** | Automated tests | — | **139 / 139 passing** | — |
| **10 Coding-Agent Tasks** (105 turns) | Upstream LLM calls | `105` | `66` | **−37.0%** |
| **10 Coding-Agent Tasks** (105 turns) | Total tokens billed | `42,066` | `27,136` | **−35.5%** |
| **Cashier POS A/B Demo** (15 turns) | Total tokens billed | `6,382` | `3,893` | **−39.0%** |
| **Output Integrity** | Identical generated code | — | **Yes (10 / 10 tasks)** | **0 drift** |

```text
 without  ████████████████████  6,382 tokens
 with     ████████████░░░░░░░░  3,893 tokens   (−39.0%)
```

---

## Quick Start

```bash
git clone https://github.com/kais-aljammal/tokenscache.git
cd tokenscache
npm install
npm test
npm run build
```

Run the zero-key mock demos & CLI tooling:

```bash
npx tsx examples/node-agent/index.ts   # Minimal mock agent demo
npm run bench                          # 200-prompt hit-rate benchmark (30% semantic overlap)
npm run audit                          # Token waste report from ./tokenscache.db
npm run sync-pricing                   # Verify config/pricing.json freshness (≤30 days)
npm run cashier-compare                # A/B demo: agent with vs without TokensCache
```

### Minimal TypeScript Usage

```typescript
import { TokensCache } from "tokenscache";

const cache = new TokensCache({
  config: {
    providers: { openai: { apiKey: process.env.OPENAI_API_KEY } },
    cache: { l1: { maxEntries: 500 } },
  },
});
```

Examples: [Browser React](examples/browser-react/README.md) · [MCP Server](examples/mcp-server/README.md) · [Cashier A/B Demo](examples/cashier-comparison/README.md)

---

## Configuration Reference

Validated with Zod via `TokensCacheConfigSchema`:

```typescript
{
  providers: { openai?, anthropic?, google? },
  budget?: {
    daily?:   { usd: number, action: "warn" | "downgrade" | "block" },
    session?: { usd: number, action: "warn" | "downgrade" | "block" },
    hard?:    { usd: number, action: "warn" | "downgrade" | "block" },
    includeCacheStorageHoldingCosts?: boolean,
  },
  cache?: {
    l1?: { maxEntries: number, ttlMs?: number },
    l2?: { dbName: string, maxSizeMB: number },
    l3?: { dbPath: string, maxSizeMB: number, maxEntries?: number },
    semantic?: {
      highThreshold: number,
      grayZoneMin: number,
      matchPolicy: "static-threshold" | "verified-decision",
    },
    includeModelInKey?: boolean,
    includeToolsInKey?: boolean,
    agentArtifactScope?: boolean,
  },
  optimizer?: {
    toolPruning: boolean,
    historyCompression: boolean,
    outputShaping: boolean,
    cacheAlignment: boolean,
  },
}
```

---

## Contributing, Security & License

[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [License Audit](docs/license-audit.md) · **[MIT License](LICENSE)**

<p align="center">
  <sub>N° MMXXVI / 004 &nbsp;·&nbsp; <a href="https://github.com/kais-aljammal/reliability-guard">RELIABILITY GUARD</a> &nbsp;·&nbsp; <a href="https://github.com/kais-aljammal/web-dev-skills">WEB DEV SKILLS</a> &nbsp;·&nbsp; <a href="https://kais.live">KAIS.LIVE &gt;</a></sub>
</p>
