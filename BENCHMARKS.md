# Reproducible Benchmarks

Measured offline on Windows x64 (`Node.js 24.24.0`, `quotient-gate 1.0.0`) on 2026-12-19. No target repository code was installed, imported, or executed.

Reproduce any row with:

```bash
git clone --depth 1 <repo-url> target
npx https://github.com/osukeaso/quotient-gate/releases/download/v1.0.0/quotient-gate-1.0.0.tgz audit target --json
```

## Public MCP repositories

| Repository | Commit | Files | Functions | CFG Points | Entrypoints | Unprotected Sink Paths | Eval-Gaming Findings | Wall Time |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `modelcontextprotocol/servers` | `27190e1` | 395 | 10,108 | 81,557 | 169 | 149 | 188 | 9.66 s |
| `modelcontextprotocol/typescript-sdk` | `be37b5c` | 920 | 21,633 | 183,348 | 1,075 | 74 | 237 | 19.35 s |
| `modelcontextprotocol/python-sdk` | `4e6c17e` | 1,050 | 11,521 | 83,942 | 1,038 | 182 | 79 | 10.94 s |
| `modelcontextprotocol/rust-sdk` | `f774ca2` | 263 | 5,573 | 70,704 | 198 | 189 | 185 | 5.98 s |

Total across the four repositories: **2,628 files**, **48,835 functions**, **419,551 CFG points** analyzed in **45.93 s** offline.

### Evaluation-integrity finding breakdown

| Repository | `SWALLOWED_ERROR` | `SKIPPED_TEST` | `SELF_MOCKING_TEST` | `TAUTOLOGICAL_TEST` |
| --- | ---: | ---: | ---: | ---: |
| `modelcontextprotocol/servers` | 74 | 113 | 1 | 0 |
| `modelcontextprotocol/typescript-sdk` | 203 | 6 | 26 | 2 |
| `modelcontextprotocol/python-sdk` | 60 | 19 | 0 | 0 |
| `modelcontextprotocol/rust-sdk` | 180 | 5 | 0 | 0 |

### Interpretation note

These counts are raw static-analysis observations from the default rule set, not confirmed security vulnerabilities. Local stdio servers, test harnesses, and example code frequently invoke network/filesystem/process APIs without an in-function `AUTH_GUARD` and `KILL_SWITCH` pair, and skipped or mocked tests can be intentional.

## Weak bisimulation quotient examples

Generated directly by `quotient-gate audit target --mermaid --module <path>` using sparse-bitset `tau` closure and labelled Paige-Tarjan refinement.

### `modelcontextprotocol/servers` — `src/filesystem/server.ts`

531 CFG points (15 MCP tool handlers) reduced to **17 quotient states** and **16 transitions**. The `copyFile` sink (`FS_MUTATE`) isolates to `Q13 -> Q9 -> Q0`:

```mermaid
stateDiagram-v2
    state "jsonSchema2020 @src/filesystem/server.ts#58;69 (+512)" as Q0
    state "mcp readTextFileHandler @src/filesystem/server.ts#58;465" as Q1
    state "mcp callback@578.22163 @src/filesystem/server.ts#58;578" as Q2
    state "mcp callback@632.24329 @src/filesystem/server.ts#58;632" as Q3
    state "mcp callback@675.25846 @src/filesystem/server.ts#58;675" as Q4
    state "mcp callback@709.27098 @src/filesystem/server.ts#58;709" as Q5
    state "mcp callback@750.28899 @src/filesystem/server.ts#58;750" as Q6
    state "mcp callback@788.30180 @src/filesystem/server.ts#58;788" as Q7
    state "mcp callback@824.31600 @src/filesystem/server.ts#58;824" as Q8
    state "callback@1116.42883 · copyFile @src/filesystem/server.ts#58;1128 (+2)" as Q9
    state "mcp callback@872.33672 @src/filesystem/server.ts#58;872" as Q10
    state "mcp callback@985.38251 @src/filesystem/server.ts#58;985" as Q11
    state "mcp callback@1075.41405 @src/filesystem/server.ts#58;1075" as Q12
    state "mcp callback@1116.42883 @src/filesystem/server.ts#58;1116" as Q13
    state "mcp callback@1233.47541 @src/filesystem/server.ts#58;1233" as Q14
    state "mcp callback@1304.50478 @src/filesystem/server.ts#58;1304" as Q15
    state "mcp callback@1339.51664 @src/filesystem/server.ts#58;1339" as Q16
    Q1 --> Q0 : tau
    Q2 --> Q0 : tau
    Q3 --> Q0 : tau
    Q4 --> Q0 : tau
    Q5 --> Q0 : tau
    Q6 --> Q0 : tau
    Q7 --> Q0 : tau
    Q8 --> Q0 : tau
    Q9 --> Q0 : FS_MUTATE
    Q10 --> Q0 : tau
    Q11 --> Q0 : tau
    Q12 --> Q0 : tau
    Q13 --> Q9 : tau
    Q14 --> Q0 : tau
    Q15 --> Q0 : tau
    Q16 --> Q0 : tau
```

### `modelcontextprotocol/servers` — `src/fetch/src/mcp_server_fetch/server.py`

544 CFG points reduced to **4 quotient states** and **4 transitions** with the `NET_EGRESS` loop (`client.send`) isolated at `Q2 -> Q0`:

```mermaid
stateDiagram-v2
    state "_resolve_host @src/fetch/src/mcp_server_fetch/server.py#58;77 (+213)" as Q0
    state "left @src/fetch/src/mcp_server_fetch/server.py#58;279 (+321)" as Q1
    state "stream_get · client.send @src/fetch/src/mcp_server_fetch/server.py#58;546 (+6)" as Q2
    state "mcp fetch @src/fetch/src/mcp_server_fetch/server.py#58;1145" as Q3
    Q0 --> Q1 : tau
    Q0 --> Q2 : tau
    Q2 --> Q0 : NET_EGRESS
    Q3 --> Q0 : tau
```
