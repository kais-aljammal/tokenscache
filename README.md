<p align="center">
  <img src="assets/hero-banner.svg" alt="TokensCache — FinOps Cache & Budget SDK" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/kais-aljammal/tokenscache/actions/workflows/ci.yml"><img alt="CI Status" src="https://img.shields.io/github/actions/workflow/status/kais-aljammal/tokenscache/ci.yml?style=flat-square&label=CI&labelColor=071310&color=10B981" /></a>
  <img alt="Version v1.0.0" src="https://img.shields.io/badge/VERSION-v1.0.0-10B981?style=flat-square&labelColor=071310" />
  <img alt="Node >= 20" src="https://img.shields.io/badge/NODE-%3E%3D20-34D399?style=flat-square&labelColor=071310" />
  <img alt="Tests 139/139" src="https://img.shields.io/badge/TESTS-139%2F139_PASS-F59E0B?style=flat-square&labelColor=071310" />
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/LICENSE-MIT-1E4D3E?style=flat-square&labelColor=071310" /></a>
</p>

<table width="100%">
  <tr>
    <td width="25%" align="center"><strong>−37.0%</strong><br /><sub>Upstream LLM Calls<br />(105 → 66)</sub></td>
    <td width="25%" align="center"><strong>−35.5%</strong><br /><sub>Total Tokens Billed<br />(42,066 → 27,136)</sub></td>
    <td width="25%" align="center"><strong>−39.0%</strong><br /><sub>Cashier POS A/B Demo<br />(6,382 → 3,893)</sub></td>
    <td width="25%" align="center"><strong>0 Drift</strong><br /><sub>Identical Code Output<br />(10 / 10 tasks)</sub></td>
  </tr>
</table>

---

## Quick Start (Zero API Keys Required to Benchmark)

```bash
git clone https://github.com/kais-aljammal/tokenscache.git
cd tokenscache
npm install
npm test          # 139 / 139 unit + integration tests
npm run build
```

```typescript
import { TokensCache } from "tokenscache";

const cache = new TokensCache({
  config: {
    providers: { openai: { apiKey: process.env.OPENAI_API_KEY } },
    cache: { l1: { maxEntries: 500 } },
  },
});
```

Run the mock demos & FinOps CLI tools:

```bash
npx tsx examples/node-agent/index.ts   # Minimal mock agent demo
npm run bench                          # 200-prompt hit-rate benchmark (30% semantic overlap)
npm run audit                          # Token waste report from ./tokenscache.db
npm run sync-pricing                   # Verify config/pricing.json freshness (<=30 days)
npm run cashier-compare                # A/B demo: agent with vs without TokensCache
```

Examples: [Browser React](examples/browser-react/README.md) · [MCP Server](examples/mcp-server/README.md) · [Cashier A/B Demo](examples/cashier-comparison/README.md)

---

## Verified Benchmark Results

<p align="center">
  <img src="assets/savings-chart.svg" alt="TokensCache benchmark comparison bar chart" width="100%" />
</p>

| Suite | Metric | Without | With TokensCache | Delta |
| :--- | :--- | :---: | :---: | :---: |
| **Unit + Integration** | Automated tests | — | **139 / 139 passing** | — |
| **10 Coding-Agent Tasks** (105 turns) | Upstream LLM calls | `105` | `66` | **−37.0%** |
| **10 Coding-Agent Tasks** (105 turns) | Total tokens billed | `42,066` | `27,136` | **−35.5%** |
| **Cashier POS A/B Demo** (15 turns) | Total tokens billed | `6,382` | `3,893` | **−39.0%** |
| **Output Integrity** | Identical generated code | — | **Yes (10 / 10 tasks)** | **0 drift** |

---

## Multi-Tier Architecture

`exact match → semantic reuse → optimize → budget → provider`

| Layer | Module | Responsibility |
| :--- | :--- | :--- |
| **L1** | `l1-memory.ts` | In-memory LRU exact-match cache |
| **L2** | `l2-browser.ts` | Browser IndexedDB persistence (`tokenscache/browser`) |
| **L3** | `l3-local.ts` | SQLite + embedding ANN search |
| **Semantic** | `semantic-match.ts` | Cosine similarity with `static-threshold` / `verified-decision` policies |
| **Optimizer** | `optimizer/*` | Tool pruning, history compression, output shaping, cache alignment |
| **Budget** | `budget/*` | Real-dollar ledger, pricing sync, and `warn` / `downgrade` / `block` routing |
| **Providers** | `providers/*` | Unified adapter interface for OpenAI, Anthropic &amp; Gemini |

<details>
<summary><strong>⚙ Configuration Reference (Zod-validated <code>TokensCacheConfigSchema</code>)</strong></summary>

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

</details>

---

[CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [License Audit](docs/license-audit.md) · **[MIT License](LICENSE)**
