# BatchClear

**A Batch Auction DEX for Studying Order Dependence and Clearing Trade-offs**

[![CI](https://github.com/Cynr1cChen/FTEC5520-BatchClear/actions/workflows/ci.yml/badge.svg)](https://github.com/Cynr1cChen/FTEC5520-BatchClear/actions/workflows/ci.yml)
[![Solidity 0.8.20](https://img.shields.io/badge/Solidity-0.8.20-363636?logo=solidity&logoColor=white)](prototype/contracts/)
[![Hardhat 3.22](https://img.shields.io/badge/Hardhat-3.22.0-FFF100?logo=ethereum&logoColor=black)](prototype/hardhat.config.js)
[![React 19](https://img.shields.io/badge/Frontend-React%2019%20%2B%20Vite%206-61DAFB?logo=react&logoColor=black)](prototype/frontend/)
[![Empirical Study 236 Runs](https://img.shields.io/badge/55--Book%20Study-236%20Settlements-4F46E5)](prototype/verification/rule_study_results.json)
[![Replay Parity](https://img.shields.io/badge/Live%20%E2%89%A1%20Replay-1--Wei%20Verified-1D4ED8)](prototype/frontend/src/lib/reconcile.ts)
[![Demo Video](https://img.shields.io/badge/Demo%20Video-Release%20v1.0.0%20(7m%2031s)-0D9488)](https://github.com/Cynr1cChen/FTEC5520-BatchClear/releases/tag/v1.0.0)
[![License: MIT](https://img.shields.io/badge/License-MIT-059669.svg)](LICENSE)

> **CUHK FTEC5520A · Applied Blockchain and Cryptocurrencies · Group 9**
>
> **BatchClear** is a reproducible on-chain research prototype and interactive verification workbench comparing sequential constant-product AMMs (`TraditionalAMM.sol`) against an order-invariant batch auction DEX (`BatchAuctionDEX.sol`) featuring Coincidence of Wants (CoW) demand matching, a closed-form $O(1)$ uniform clearing price (`UCP`) solver, anti-DoS iterative limit exclusion, and three deterministic clearing-rule extensions (**Variants A, B, and A+B**).

*All assets and transactions in Live mode run on a local Hardhat chain (`Chain 31337`). The workbench UI uses `ETH` and `USDC` as display labels for 18-decimal local ERC-20 test tokens.*

<p align="center">
  <img src="assets/workbench_view1.png" alt="BatchClear View 1 — Core Arena (Acts 1–4)" width="49%" />
  <img src="assets/workbench_view2.png" alt="BatchClear View 2 — Clearing Rule Lab (Act 5)" width="49%" />
</p>

<p align="center">
  <a href="https://github.com/Cynr1cChen/FTEC5520-BatchClear/releases/tag/v1.0.0"><strong>Watch / Download Full Prototype Demonstration Video (7m 31s MP4 — Release v1.0.0)</strong></a>
</p>

---

## Table of Contents

- [Core Architecture](#core-architecture)
- [Key Empirical Findings](#key-empirical-findings)
- [Visual Highlights](#visual-highlights)
- [Repository Layout](#repository-layout)
- [Quick Start](#quick-start)
  - [1. Install & Verify Contracts and Frontend](#1-install--verify-contracts-and-frontend)
  - [2. Offline Deterministic Replay (No Local Node Required)](#2-offline-deterministic-replay-no-local-node-required)
  - [3. Local Live Chain Execution (3-Terminal Walkthrough)](#3-local-live-chain-execution-3-terminal-walkthrough)
  - [4. Reproduce the 55-Orderbook Rule Study](#4-reproduce-the-55-orderbook-rule-study)
- [Documentation & Course Materials](#documentation--course-materials)
- [Honest Scope & Limitations](#honest-scope--limitations)
- [License & AI Acknowledgement](#license--ai-acknowledgement)

---

## Core Architecture

BatchClear eliminates off-chain solver trust by executing every lifecycle step—escrow, CoW matching, net-flow routing against `x · y = k`, iterative limit exclusion, and pull-based CEI `claim()`—directly inside Solidity `0.8.20` smart contracts, paired with a dual-view `React 19` workbench that reconciles live on-chain receipts to **1 wei** against saved traces.

```mermaid
flowchart LR
    subgraph L1["1. On-Chain Stack (7 Solidity 0.8.20 Contracts)"]
        T["Test ERC-20s (ETH / USDC)<br/>18-dec · 100 ETH / 200k USDC"]
        AMM["TraditionalAMM.sol<br/>Sequential x·y=k (0.3% fee)"]
        DEX["BatchAuctionDEX.sol (v2.2)<br/>120s Escrow · O(1) UCP · Anti-DoS"]
        EXT["Variants A, B, A+B<br/>+ BatchCommitReveal.sol"]
    end

    subgraph L2["2. Verification & Trace Engine"]
        HH["Hardhat 3.22 Suite<br/>21/21 Automated Tests"]
        TR["rule_comparison_trace.json<br/>31 Traces · 14 Presets"]
        ST["rule_study_results.json<br/>55 Books + 4 Reversals (236 Runs)"]
    end

    subgraph L3["3. Dual-View Workbench UI (React 19 + ethers v6)"]
        V1["View 1 · Core Arena (Acts 1–4)<br/>Ordering · CoW · Guardrails · S3"]
        V2["View 2 · Clearing Rule Lab (Act 5)<br/>4-Contract Race · Vol vs. Gas"]
        REC["1-Wei Live ≡ Replay Auditor<br/>+ Receipt Drawer"]
    end

    L1 -->|ABI & Events| L2
    L2 -->|1-Wei Parity| L3
```

---

## Key Empirical Findings

| Experiment / Benchmark | Baseline (`TraditionalAMM` / `v2.2`) | BatchClear / Extension Outcome | Key Takeaway |
| :--- | :--- | :--- | :--- |
| **Act 1 · Arrival-Order Swing** (`S1_ordinary_*`) | Alice gets `9.0661` (Buy 1st) vs. `10.8688 ETH` (Sell 1st) → **`Δ 1.8026 ETH`** | Identical **`10.0000 ETH`** (`UCP 2,000`) for both sequences | Batching eliminates intra-batch order dependence for fixed pool & admitted set |
| **Historical MEV Sandwich** (`Py-EVM S1`, 3-Tx) | Alice loses **`23.45%`** (`6.9400` vs. `9.0661 ETH`); Bot nets `+4,858.85 USDC` cash | Alice recovers **`9.0190 ETH`** across all 3 permutations (`UCP 2,217.53`) | Same-batch clearing removes intra-batch positional extraction |
| **Act 2 · CoW Matching Ladder** (`S2_sell_0/5/10`) | `0 ETH` sell → `0%` CoW (`2,206.02` UCP) | `5 ETH` → `52.5%` CoW · `10 ETH` → **`100%` CoW** (`20,000 USDC` P2P) | Symmetric demand bypasses the 0.3% pool fee; reserves stay untouched to 1 wei |
| **Act 3 · Guardrails & Anti-DoS** (`T-06b`) | 5 custom 4-byte selectors (`0x25abfb0c`, etc.) | Drops `Bot #2` (`Rd 0`) → cascades `Arb #3` (`Rd 1`) → settles `Rd 2` (`UCP 2,000`) | Unfillable orders are cleanly refunded without reverting honest traders |
| **Balanced-Flow Gas Scaling** (`Py-EVM`) | `72,538 Gas/order` (AMM `swap`) | `n=20`: `231,247` (`3.19×`) · `n=50`: **`223,454` (`3.08×`)** (excl. deploy/approve) | Settlement overhead amortizes across batch size; CoW fee savings offset on larger trades |
| **55-Orderbook Rule Study** (`236 Runs`) | `v2.2` baseline (`0` changes) | CoW lift: **A** `5/55` (`+1.60%` med. Gas) · **B** `6/55` (`+31.62%`) · **A+B** `9/55` (`+33.15%`) | **Variant A** strikes the best cost-benefit balance; `A+B` protects winners (`0W / 54T / 1L`) |
| **Winner Protection Trade-Off** (`AB_preserve_payout`) | `v2.2` refunds Alice (`0 CoW`) | **Var B**: `23,885.27 USDC` CoW, dilutes Alice to `9.9643 ETH` · **A+B**: protects **`10.0000 ETH`** | Maximizing matched volume can conflict directly with baseline winner payout protection |
| **Act 4 · Cross-Batch Risk** (`S3`) | Batch 0 entry at `UCP 2,506.02` | Uncontested exit: `+2,438.69 USDC` · With 15 ETH rival seller: **`−2,097.77 USDC`** | Plaintext batches remove intra-batch MEV, but cross-batch price risk remains across 120s |

---

## Visual Highlights

<table>
  <tr>
    <td align="center" width="33%"><img src="assets/ucp_3regime_curve.png" alt="O(1) 3-Regime Closed-Form UCP" width="100%" /><br/><sub><b>O(1) 3-Regime Clearing Band</b><br/>0.3% AMM fee defines [1,994, 2,006.02] CoW band</sub></td>
    <td align="center" width="33%"><img src="assets/ab_tradeoff.png" alt="AB_preserve_payout Trade-off" width="100%" /><br/><sub><b>Volume vs. Winner Payout (AB_preserve_payout)</b><br/>A+B rejects dilution of Alice's 10.0000 ETH floor</sub></td>
    <td align="center" width="33%"><img src="assets/study55_results.png" alt="55-Orderbook Empirical Rule Study" width="100%" /><br/><sub><b>55-Book Study (236 Hardhat Runs)</b><br/>Variant A balances CoW lift with +1.60% med. Gas</sub></td>
  </tr>
</table>

---

## Repository Layout

```text
FTEC5520-BatchClear/
├── .github/workflows/ci.yml          # CI: Solidity compile, 21 tests, frontend typecheck & build
├── assets/                           # Workbench UI screenshots & 300-DPI empirical charts
├── prototype/
│   ├── demo-env                      # Reproducible Node 24 / pnpm 11.25.0 launcher
│   ├── contracts/                    # 7 Solidity 0.8.20 smart contracts
│   │   ├── MockToken.sol             #   18-decimal ERC-20 test tokens
│   │   ├── TraditionalAMM.sol        #   Constant-product x·y=k baseline (0.3% fee)
│   │   ├── BatchAuctionDEX.sol       #   Core v2.2 batch DEX (CoW + O(1) UCP + CEI)
│   │   ├── BatchAuctionDEXReconsideration.sol  # Variant A: whole-order recovery
│   │   ├── BatchAuctionDEXPartialFill.sol      # Variant B: opt-in 2-tier partial fill
│   │   ├── BatchAuctionDEXCombined.sol         # Variant A+B: payout-protected composition
│   │   └── BatchCommitReveal.sol               # Standalone salted minOut commit-reveal escrow
│   ├── test/                         # 5 test suites (21/21 passing on Hardhat 3.22)
│   ├── scripts/                      # Deployment, snapshot reset & trace export scripts
│   ├── verification/                 # Saved traces, 55-book study & Python reference analyzer
│   └── frontend/                     # Dual-view React 19 + Vite 6 + TypeScript + ethers v6 UI
├── docs/                             # Bilingual presentation & defense handbooks (Chinese/EN)
├── LICENSE                           # MIT License
└── README.md
```

---

## Quick Start

### 1. Install & Verify Contracts and Frontend

Requires **Node.js 24** and **pnpm 11.25.0** (for example via `corepack prepare pnpm@11.25.0 --activate` or `npm i -g pnpm@11.25.0`). Set `FTEC5520_NODE_BIN` or `FTEC5520_PNPM` if multiple versions are installed on `PATH`.

```sh
cd prototype
./demo-env install --frozen-lockfile --ignore-scripts
./demo-env test

cd frontend
../demo-env install --frozen-lockfile --ignore-scripts
../demo-env run typecheck
../demo-env run build
```

### 2. Offline Deterministic Replay (No Local Node Required)

Replay mode bundles all 31 Hardhat traces and runs completely offline in any browser:

```sh
cd prototype/frontend
../demo-env run dev
```

Open the printed local URL (typically `http://127.0.0.1:5173/`). To serve the static production build, run `../demo-env run preview`.

### 3. Local Live Chain Execution (3-Terminal Walkthrough)

Open three terminals at the repository root and run in order:

| Terminal | Command | Purpose |
| :--- | :--- | :--- |
| **1 · Keep running** | `cd prototype && ./demo-env run node` | Start local Hardhat EVM (`Chain 31337`) |
| **2 · After node is ready** | `cd prototype && ./demo-env demo:deploy --variants` | Deploy all contracts & capture initial `100 ETH / 200k USDC` snapshot |
| **3 · Keep running** | `cd prototype/frontend && ../demo-env run dev` | Start Vite dev server with same-origin `/rpc`, `/api/reset`, `/api/deploy` proxy |

Switch the top-bar toggle to **Live (Zero-Popup)** to execute real transactions without wallet popups and inspect the **Exact Wei Match** reconciliation badge & **Receipt Audit Drawer**. Use **Reset** to revert cleanly to the initial EVM snapshot.

### 4. Reproduce the 55-Orderbook Rule Study

```sh
cd prototype
./demo-env demo:export-rules
./demo-env demo:export-rules --study
python3 verification/analyze_rule_study.py runtime/rule_study_trace.json verification/rule_study_results.json
```

---

## Documentation & Course Materials

| Resource | Language | Description |
| :--- | :--- | :--- |
| [Prototype Demo Video (Release v1.0.0)](https://github.com/Cynr1cChen/FTEC5520-BatchClear/releases/tag/v1.0.0) | Screen Recording (7m 31s) | Full end-to-end 5-Act Hardhat Live + Replay demonstration video (MP4) |
| [Smart Contracts](prototype/contracts/) & [Tests](prototype/test/) | Solidity / JS | 7 contracts (`0.8.20`) and 21 deterministic Hardhat tests |
| [Verification Traces & Study](prototype/verification/) | JSON / Python | 31 demo traces, 55-book study (236 runs), Py-EVM & rollover evidence |
| [Deep-Dive Principle & Defense Handbook](docs/FTEC5520_项目原理深度学习与答辩通关手册.pdf) | Chinese + EN terms | Full mathematical derivations, protocol mechanics & Q&A preparation |
| [Workbench UI & Click-by-Click Demo Guide](docs/FTEC5520_前端界面讲解与Demo走位排练手册.pdf) | Chinese + EN UI | Visual UI breakdown and `#01–#30` walkthrough script |
| [Bilingual Presentation Speech Script](docs/FTEC5520_课堂Demo演示双语讲稿.pdf) | English + Chinese | Live demo narration synchronized to `#01–#30` |

---

## Honest Scope & Limitations

- **Controlled Study Scope**: The 55 structured order books (2–4 orders/batch, fixed `100 ETH / 200k USDC` initial reserves) measure relative rule trade-offs and theoretical reference-solver bounds rather than mainnet order-flow rates.
- **Gas Overhead & Net Economic Surplus**: Batch escrow + claim introduces ~`3.08×` per-order Gas at `n=50` (excluding deploy and `approve`). Higher matched CoW volume (e.g., `B_partial`) measures trading activity and does not automatically imply positive net economic surplus once user reservation values and Gas fees are accounted for.
- **Standalone Extensions**: `BatchCommitReveal.sol` validates salted `minOut` commitment/reveal/refund unit logic (keeping `trader`, `side`, and `amountIn` public for escrow checks) and is not wired into settlement; Mechanism C models off-chain consent and manual resubmission across batches.

---

## License & AI Acknowledgement

- **License**: Released under the [MIT License](LICENSE).
- **Academic Integrity (CUHK FTEC5520A Course Outline §14 · Approach 3)**: AI coding and drafting assistance (**OpenAI Codex** and **Google Gemini**) was used during engineering, documentation, and visualization. All smart contracts, mathematical derivations, Hardhat tests (`21/21`), empirical rule-study runs (`236`), and `1-wei` `Live ≡ Replay` verifications were independently executed, audited, and validated by Group 9.
