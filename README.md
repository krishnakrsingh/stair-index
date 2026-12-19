# stair-index

Sub-100ms Rust code intelligence & MCP server for AI coding agents — surgical AST symbol extraction, sparse 3-gram search, and BLAKE3 Merkle diffing.

![Rust](https://img.shields.io/badge/Rust-1.80%2B-orange?style=flat-square&logo=rust)
![MCP](https://img.shields.io/badge/MCP-JSON--RPC%202.0-blue?style=flat-square)
![Benchmarks](https://img.shields.io/badge/Benchmarks-40%2F40%20passed-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## Why `stair-index`

AI coding agents waste minutes and tens of thousands of tokens running cold PowerShell searches (`Get-ChildItem | Select-String`) and paging through entire files line by line.

`stair-index` replaces that exploration loop with a local Rust MCP server:
- **Exact AST symbol slices** instead of full-file reads (cutting **94.5%** of context tokens).
- **Scoped discovery in 53.6–62.3 ms** instead of **7.01 seconds** on PowerShell.
- **0.0% line-boundary hallucination** (vs. **12.5%** in the stock unindexed baseline).
- **100% local & offline** — caches stay in `%LOCALAPPDATA%` with zero repo pollution.

---

## Benchmarks vs. Standard PowerShell

Measured from [`benchmark_results.json`](benchmark_results.json) across **40 permutations (40/40 passed)** on a **1,089-file, 37.6 MB** production TypeScript / Next.js / Prisma repository (Windows 11 NTFS, 16-core CPU, Node v24.18.1).

### Discovery Latency (lower is better)

```text
PowerShell Baseline (P00)          ████████████████████████████████████  7,013.9 ms
STAIR Quad CRLF-Normalized (P38)   ▌                                       133.6 ms   (52.5x faster)
STAIR AST Slices (P02)             ▎                                        62.3 ms  (112.5x faster)
STAIR Scoped Submodule (P23)       ▏                                        53.6 ms  (130.9x faster)
```

### Context Tokens Consumed (lower is better)

```text
PowerShell + Full-File Read (P00)  ████████████████████████████████████  33,700 tokens
Crepe Grep / BM25 / Merkle         ██████████                             9,800 tokens  (-70.9%)
STAIR AST Slices (P02 / P23 / P38) ██                                     1,850 tokens  (-94.5%)
```

### Line-Boundary Hallucination Rate (lower is better)

```text
PowerShell Baseline (P00)          ████████████████████████████           12.5%
All Indexed STAIR Runs             ▏                                       0.0%
```

### Head-to-Head Summary

| Run ID | Mode | Discovery Time | vs. PowerShell | Context Tokens | Token Savings | Line Hallucination | Status |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | :---: |
| `P00` | Stock PowerShell (`Get-ChildItem \| Select-String` + full reads) | `7,013.9 ms` | `1.0x` | `33,700` | `0.0%` | `12.5%` | PASS |
| `P23` | `stair-index` Scoped AST Window | **`53.6 ms`** | **`130.9x`** | **`1,850`** | **`94.5%`** | **`0.0%`** | PASS |
| `P02` | `stair-index` AST Slices (`get_symbol_definition` / `outline`) | **`62.3 ms`** | **`112.5x`** | **`1,850`** | **`94.5%`** | **`0.0%`** | PASS |
| `P38` | `stair-index` Quad STAIR (CRLF-normalized) | **`133.6 ms`** | **`52.5x`** | **`1,850`** | **`94.5%`** | **`0.0%`** | PASS |

```mermaid
xychart-beta
    title "Context Tokens Consumed per Discovery Task"
    x-axis ["PowerShell (P00)", "Crepe / BM25 / Merkle", "STAIR AST (P02/P23)"]
    y-axis "Tokens" 0 --> 35000
    bar [33700, 9800, 1850]
```

> **Note on methodology:** Cold single-shot runs that rebuild full-workspace Crepe/BM25/Merkle indexes from scratch (`P01`, `P03`, `P04`) incur 18–29s of indexing overhead per CLI call, whereas resident/scoped STAIR AST retrieval (`P02`, `P23`, `P38`) executes in **53.6–133.6 ms**. Every raw number and gate timing is reproducible in [`benchmark_results.json`](benchmark_results.json).

---

## Architecture

```text
AI Coding Agent (MCP Client)
            │
            │  stdio JSON-RPC 2.0
            ▼
┌──────────────────────────────────────────────────────────┐
│                  stair-index (Rust)                      │
├──────────────────┬──────────────────┬────────────────────┤
│  Crepe Engine    │  Code STAIR AST  │  BLAKE3 Merkle     │
│  Sparse 3-gram   │  Symbol Trie &   │  Cryptographic     │
│  inverted index  │  byte-range lens │  dirty-file diff   │
├──────────────────┴──────────────────┴────────────────────┤
│  Local BM25 Subword Index  ·  Fail-fast compiler checks  │
└──────────────────────────────────────────────────────────┘
```

### MCP Tools

| Tool | Purpose |
| :--- | :--- |
| `instant_grep` | Candidate-pruned sparse 3-gram + parallel regex search |
| `get_symbol` | 1-shot AST definition, outline, and import extraction |
| `verify_changes` | BLAKE3 Merkle dirty-state diffing + targeted compiler verification |

---

## Quick Start

### Windows (PowerShell)
```powershell
git clone https://github.com/krishnakrsingh/stair-index
cd stair-index
./install.ps1
```

### Linux / macOS
```bash
git clone https://github.com/krishnakrsingh/stair-index
cd stair-index
chmod +x install.sh && ./install.sh
```

### Build from Source
```bash
cargo build --release
```

Execution guardrail rules for MCP clients live in [`rules/execution-guardrails.md`](rules/execution-guardrails.md).

---

## License

Dual-licensed under [MIT](LICENSE-MIT). Built by [Krishna Kumar Singh](https://krishnakr.com).
