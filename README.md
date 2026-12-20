# QuotientGate

Offline static verifier for TypeScript, JavaScript, Python, Rust, and Go. Finds control-flow paths from entrypoints to critical side effects that skip authentication or a kill switch, detects evaluation-gaming patterns, and reduces module behavior to a weak bisimulation quotient. Never imports or executes the code under review.

- **Package release (`v1.0.0`):** https://github.com/osukeaso/quotient-gate/releases/tag/v1.0.0 (`quotient-gate-1.0.0.tgz`)
- **Buy Pro / Enterprise key (Card / Apple Pay):** https://framepulse-8k.pages.dev/checkout?product=quotient-gate&tier=pro
- **Instant offline Pro / Enterprise key (Base USDC):** https://polar-license-worker.x402-arbitrage-node.workers.dev/buy?product=quotient-gate
- **Reproducible OSS benchmarks (4 public MCP repos, 48,835 functions in 45.9s):** [`BENCHMARKS.md`](BENCHMARKS.md)

## Install & run

Requires Node.js >= 24. Run immediately without an npm registry token:

```bash
npx https://github.com/osukeaso/quotient-gate/releases/download/v1.0.0/quotient-gate-1.0.0.tgz audit .
npx https://github.com/osukeaso/quotient-gate/releases/download/v1.0.0/quotient-gate-1.0.0.tgz gate . --json
npx https://github.com/osukeaso/quotient-gate/releases/download/v1.0.0/quotient-gate-1.0.0.tgz audit . --verify-artifacts --strict
npx https://github.com/osukeaso/quotient-gate/releases/download/v1.0.0/quotient-gate-1.0.0.tgz audit . --mermaid --module src/cli.ts
```

Or install globally from the release tarball:

```bash
npm install -g https://github.com/osukeaso/quotient-gate/releases/download/v1.0.0/quotient-gate-1.0.0.tgz
quotient-gate audit .
```

Exit codes: `0` clean, `1` strict/gate finding, `2` invalid input / parse error / bad license / failed verification.

## How it works

Entrypoints (HTTP routes, MCP tool handlers, CLI mains, cron jobs, queue consumers) are traced across calls and returns against an 8-bit effect mask:

- Critical sinks: `NET_EGRESS`, `PAYMENT_SIGN`, `DB_DELETE`, `PROC_SPAWN`, `FS_MUTATE` (plus reported `DB_WRITE`)
- Required guards: `AUTH_GUARD` (64) and `KILL_SWITCH` (128) -> protected sink mask `192`

For every entrypoint, QuotientGate constructs an immediate-dominator tree and reachable guard-mask set, printing the shortest `file:line` bypass witness when a sink is reachable without both guards.

**Evaluation-integrity detectors**: flags `TEST_ENV_BYPASS`, `TAUTOLOGICAL_TEST`, `SELF_MOCKING_TEST`, `SWALLOWED_ERROR`, `SKIPPED_TEST`, `COMMENTED_ASSERTION`, `PAYMENT_BYPASS`, and (with `--verify-artifacts`) `UNVERIFIED_ARTIFACT`.

**Weak bisimulation quotient**: collapses silent (`tau`) transitions via sparse-bitset closure and refines partitions with labelled Paige-Tarjan (`O((n + M) log n)`), rendering deterministic Mermaid `stateDiagram-v2` and standalone SVG.

## Evidence bundles (Pro / Enterprise offline key)

```bash
quotient-gate bundle src test --license-file license.qg --out evidence --json
quotient-gate verify evidence --head <expected-head-hash> --json
```

Writes `audit.json`, `dominators.json`, `quotient.json`, `quotient.mmd`, `quotient.svg`, a SHA-256 Merkle `manifest.json`, and an append-only hash-chained `audit.jsonl` (engineering audit artifact aligned with CA AB 1 §22757.12.3 logging workflows; not a legal certification). `verify` works free and offline.
