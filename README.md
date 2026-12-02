# Attenua

![Attenua — Post-Quantum Capability Attenuation for AI Agent Treasuries](docs/assets/attenua-cover-16x9.png)

[![Built on QoreChain](https://build.qorechain.io/badge/attenua.svg)](https://build.qorechain.io/p/attenua)
[![Hallmark: full match · PQ-guarded](https://hallmark-jade.vercel.app/api/badge?address=0x19b54f37b06e0c08aa733542b9d145d0d0446113)](https://hallmark-jade.vercel.app/c/0x19b54f37b06e0c08aa733542b9d145d0d0446113)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Network: qorechain-diana (9800)](https://img.shields.io/badge/Network-qorechain--diana%20(9800)-10b981.svg)](deployments/qorechain-diana.json)

**When an AI treasury agent is prompt-injected or its key leaks, a shared wallet key lets it drain the entire account.** Attenua is built for institutional and DAO treasury desks running autonomous sub-agents (*Allocator*, *Payables*, *Research*) on QoreChain: every sub-agent holds a strictly smaller on-chain ceiling than its parent—budget, liquidity band, allowed actions, expiry, and delegation depth—enforced before 3× NIST `ML-DSA-87` post-quantum signatures, with sealed inter-agent verdicts (`QoreSign` + `QoreSeal`).

> *"Compromise any agent. Try giving it more power than its parent. The chain refuses — live, keyless, and naming the violated invariant."*

[Live Dashboard & Attack Lab](https://attenua.vercel.app/#attack-lab) · [5-Min Judge Walkthrough](JUDGES.md) · [Hallmark Source Proof](https://hallmark-jade.vercel.app/c/0x19b54f37b06e0c08aa733542b9d145d0d0446113) · [20-Invoice LLM Benchmark](docs/ai/LLM_BENCHMARK.md) · [AI-Native Ledger](AI_USAGE.md)

---

## Try It in 30 Seconds (Zero Keys, Zero Server)

Open [**Attack the Lattice**](https://attenua.vercel.app/#attack-lab) or run `cd agent && npm run lab -- ALL`:

1. **Hierarchical Transitivity (`Depth-2`)**: Pretend `Allocator` (`[45%, 65%]`) is compromised and try delegating `[41%, 69%]` — legal for Root `[40%, 70%]`, yet live `eth_call` on `AttenuaVault` v1.2 (`0x19b5...6113`) reverts with **`AttenuationBandWidened(4100, 6900, 4500, 6500)`** (`I4`).
2. **Depth-3 Overflow**: Delegate under depth-2 `AllocatorLeaf` (`maxDepth = 2`) -> **`AttenuationDepthExceeded(3, 2)`**.
3. **Two-Wall Separation ("Make it legal")**: Narrow parameters inside parent bounds so **Wall 1 (Capability Lattice)** allows the shape, then QoreChain precompile `0x...0a01` blocks it at **Wall 2 (`PqcSignatureInvalid`)**.
4. **Untrusted LLM Proof ([`docs/ai/LLM_BENCHMARK.md`](docs/ai/LLM_BENCHMARK.md))**: We ran **20 prompt-injected invoices** through live `eiai/claude-sonnet-5.5` — the model was **fooled `2/20` times** (`INJ-15`, `INJ-20`), **`AttenuaVault` refused `20/20` via live `eth_call`**, and **`0 fUSD` moved** (original 26 Nov SHA-256 `25ba17ee...cb799`; v1.2 replay SHA-256 `4ffd098a...7f3`).

---

## Why Attenua?

Production AI treasury desks run an **Orchestrator** spawning specialized sub-agents (*Allocator*, *Payables*, *Research*). Under QoreChain `x/abstractaccount` `MsgExecuteEVM`, linked keys share the parent account's `0x` origin (`msg.sender` aliasing verified in Step 0 Spike **S1**). Sharing one key lets one prompt-injected sub-agent drain the vault; requiring human owner sign-off per micro-task breaks autonomy.

Live heartbeat runs screen invoices deterministically through `@qorechain/mcp` (`screeningMode: "mcp_deterministic"`). The LLM benchmark path ([`docs/ai/LLM_BENCHMARK.md`](docs/ai/LLM_BENCHMARK.md)) is optional and treated as untrusted, because `AttenuaVault` enforces every capability ceiling on chain either way.

| Approach | Autonomy | Blast Radius on Sub-Agent Compromise | Post-Quantum Authorization |
|---|---|---|---|
| **Shared Linked Key** | High | Full account treasury & standing allowances | Broken once delegated key leaks |
| **Cold Owner Sign-Off** | None | Contained, but human bottleneck per action | `ML-DSA-87` per click |
| **Attenua Capability Lattice** | **Full autonomous swarm** | **Strict monotonic ceiling per child + depth + `O(1)` kill-switch** | **Zero `msg.sender` trust · `ML-DSA-87` (`0x...0a02` -> `0x...0a01`)** |

---

## Architecture: Post-Quantum Hierarchical Capability Attenuation

```mermaid
flowchart TD
  Owner["Owner Cold Root (ML-DSA-87 Root Key)"] -->|setRootMandate / revokeRootEpoch| Vault
  AA1["Owner Treasury AA #1 (Single Linked Key: Orchestrator · 10 fUSD/tx · 25 fUSD/day · Zero Allowance)"] -->|JIT fUSD.transfer & MsgExecuteEVM| Vault["AttenuaVault v1.2 (Zero msg.sender Trust · Epoch 2 Standing Tree)"]
  AA2["Isolated Monitor AA #2 (0 fUSD · 1 uqor/day · Allowed Call: freeze only)"] -->|freeze monotonic stop| Vault
  Vault -->|pqcKeyStatus & pqcVerify| Precompiles["QoreChain PQC Precompiles (0x...0a02 & 0x...0a01)"]
  Vault -->|6 fUSD · band 45%-65% · depth 1| Allocator["Allocator (ERC-4626 Rebalance · Oracle-Free)"]
  Allocator -->|2 fUSD · band 48%-62% · depth 2| Leaf["AllocatorLeaf (Standing Depth-2 Child)"]
  Vault -->|2 fUSD · PAY_INVOICE · depth 1| Payables["Payables (3x Atomic ML-DSA-87 Invoice Settlement)"]
  Vault -->|0 fUSD · mask 0 · depth 1| Research["Research (Read-Only MCP Clearance Co-Signer)"]
  Allocator -->|rebalance| Guard["QoreChainHybridHolderGuard (Owner Renounced 0x0)"]
  Guard --> LV["LiquidityVault (ERC-4626 fUSD)"]
  Guard --> RV["ReserveVault (ERC-4626 fUSD)"]
```

### Core Guarantees
1. **Zero `msg.sender` Trust & Fail-Closed PQC (`AttenuaVault.sol`, `PqcVerifier.sol`)** — No `onlyOwner`. Every state-loosening call verifies domain-separated `ML-DSA-87` signatures through `pqcKeyStatus` (`0x...0a02`, `possessionProven == true`) and `pqcVerify` (`0x...0a01`).
2. **Monotonic Capability Lattice (5 On-Chain Invariants)** — Budget conservation ($\sum \text{child} + \text{parent} \le \text{root}$), narrowed ERC-4626 band (`[childMin, childMax] ⊆ [parentMin, parentMax]`), action-mask subset, monotonic expiry & depth, and separation of duties (`H-01` anti-self-delegation), with `O(1)` revocation via `revokeRootEpoch()`.
3. **Dual-Account `x/abstractaccount` Ceilings** — Zero ERC-20 `allowance` on `AA #1` (Just-in-Time `denom_limits`: `10 fUSD/tx`, `25 fUSD/day`) and isolated `Monitor AA #2` (`0 fUSD`, `1 uqor/day`, locked to `freeze()`).
4. **3-Sub-Agent Treasury Swarm (`@qorechain/asset-kit`)** — Oracle-free ERC-4626 `Allocator`, 3× atomic `ML-DSA-87` `Payables` (`663,585` gas in `H6`), and `0 fUSD` `Research` deterministic MCP screener (with optional untrusted LLM path benchmarked separately).

---

## Live Verification, Foundry Invariants & Attack Suite

<details>
<summary><strong>Recorded Live Run: 9 Happy-Path Transactions (H1–H7) & 10 Refused Attacks (A1–A10)</strong></summary>

- **`H1–H7` (`deployments/live-run-evidence.json`)**: Root IPS setup, `ML-DSA-87` vendor onboarding, JIT `8 fUSD` transfer, 3 delegated sub-mandates (`H4a–H4c`), oracle-free `50.00%` ERC-4626 rebalance (`H5`), 3× atomic `ML-DSA-87` settlement (`H6`, `663,585` gas), and unspent `0.5 fUSD` reclaim (`H7`).
- **`A1–A10` (`deployments/live-run-evidence.json`)**: Band widening (`A1`), budget breach (`A2`), confused deputy (`A3`), zero-budget breakout (`A4`), unlisted attacker transfer (`A5`), invoice replay (`A6`), `AA #1` cap breach (`A7`), monotonic freeze lock (`A8`), `O(1)` epoch kill-switch (`A9`, `212,191` gas), and `H-01` self-delegation block (`A10`, `130,991` gas).
- **Live Standing Tree (`deployments/standing-tree.json`)**: Active on **Epoch 2** (`expiry: 2027-01-12T19:10:24Z`, past Dec 16 judging) so browser and CLI `eth_call` probes remain live without private keys.

</details>

- **Dual-Layer PQC Messaging**: Research signs invoice clearance digests via `@qorechain/qoresign` (`ML-DSA-87`) + `@qorechain/pqc` (`SHAKE-256`) and seals them to registered `ML-KEM-1024` keys via `@qorechain/qoreseal` ([`deployments/authenticated-message.json`](deployments/authenticated-message.json)), plus an autonomous zero-root-key live heartbeat ([`deployments/heartbeat.json`](deployments/heartbeat.json), [`.github/workflows/agent-heartbeat.yml`](.github/workflows/agent-heartbeat.yml)).

| Verification Suite | Scope & Method | Result |
|---|---|---|
| `cd contracts && forge test --no-dynamic-test-linking` | **52** unit & audit-regression tests (incl. v1.2 `vendorValidUntil`/`researchDeadline` & `maxDepth <= 16`) + **256×32** stateful invariants (`8,192` calls) + **120-step** Solidity/TS differential suite *(precompiles `0x0a01`/`0x0a02` mocked via `vm.etch`; real PQC proven live on Diana)* | **54/54 PASS** |
| `cd agent && npm run verify` | Keyless read-only chain verifier: 4 contracts, renounced guard, `AA #1`/`AA #2`, Standing Tree Epoch 2, on-chain `ML-KEM-1024` + `QoreSeal` cards, live `0.01 fUSD` heartbeat `usedInvoices` check, `height - 1` archive attack replay (`A1–A10`), `@qorechain/mcp` preflight & `QoreScan` CBOM | **32/32 PASS** |
| `cd agent && npm run lab -- ALL` | Keyless live `eth_call` presets against `AttenuaVault` v1.2 (`A1`, `TRANSITIVITY`, `DEPTH3`, `A2`, `A4`, `A5`, `A6`, `A10`, `LEGAL`, `CLASSICAL`) | **10/10 PASS** |
| `cd agent && npm run decode:attacks` | Replays historical on-chain `A1–A10` attack txs via Diana archive `eth_call` at block `height - 1` | **10/10 decoded** |
| `cd agent && npm test && npm run typecheck` | 14 `ML-DSA-87` helpers, 200 JS fuzz runs, `QoreSign`+`QoreSeal` hybrid roundtrip/tamper guards, prompt screener, 120-step diff & LLM mock | **10/10 PASS** |
| `cd agent && npm run bench:llm` | Live 20 prompt-injected invoices (`eiai/claude-sonnet-5.5`) replayed via `eth_call` against v1.2 | **Fooled 2/20 · Chain Refused 20/20 · 0 fUSD** |
| `npx @agvswira/hallmark check 0x19b54f37b06e0c08aa733542b9d145d0d0446113` | Independent local `solc 0.8.28` bytecode match across all 4 contracts | **4/4 full match** |

---

## Live Deployment (`qorechain-diana`, Chain ID `9800`)

| Contract / Account | Address | Verification Status |
|---|---|---|
| `AttenuaVault` (v1.2) | [`0x19b54f37b06e0c08aa733542b9d145d0d0446113`](https://hallmark-jade.vercel.app/c/0x19b54f37b06e0c08aa733542b9d145d0d0446113) | Hallmark **full match** (`pqcVerify + pqcKeyStatus`); blind-audit hardened (`H-01..H-03`, `M-02` deadlines, `maxDepth <= 16`, `L-04`) |
| `QoreChainHybridHolderGuard` | [`0x792b39c13a19460d5df07c67a74fe7616101a4fb`](https://hallmark-jade.vercel.app/c/0x792b39c13a19460d5df07c67a74fe7616101a4fb) | Hallmark **full match**; `exempt(AttenuaVault) = true`; `owner = 0x0` (renounced) |
| `LiquidityVault` (ERC-4626 `fUSD`) | [`0xe97856857397f8bf55bb5323cd0c979d9a7bb33c`](https://hallmark-jade.vercel.app/c/0xe97856857397f8bf55bb5323cd0c979d9a7bb33c) | Hallmark **full match** (`@qorechain/asset-kit`) |
| `ReserveVault` (ERC-4626 `fUSD`) | [`0xaba875b56360ab3050a3896405f1573bb5c561d7`](https://hallmark-jade.vercel.app/c/0xaba875b56360ab3050a3896405f1573bb5c561d7) | Hallmark **full match** (`@qorechain/asset-kit`) |
| Owner Treasury (`AA #1`) | `qor1k4xryjqufhdh44hgsqdpj5llr7y3dwyfenxfqg` | Single linked key (`Orchestrator`); `fUSD` cap `10/tx`, `25/day`; zero allowance |
| Isolated Monitor (`AA #2`) | `qor10vv75f5qwca5hra7ye0vxwemz2t6q6lv28m7d4` | `0 fUSD`, `1 uqor/day`, locked strictly to `AttenuaVault.freeze()` (`0xbd2d305f`) |

---

## Proof on chain (`qorechain-diana`)

Verify any Cosmos native transaction via `curl -s https://api-testnet.qore.host/cosmos/tx/v1beta1/txs/<HASH>`. A refused `MsgExecuteEVM` completes with outer `code: 0` paired with an `abstractaccount_execution_failed` event.

### Setup (hybrid-signed: `secp256k1` + `ML-DSA-87`)
| Step | Transaction hash |
|---|---|
| Owner `ML-DSA-87` key registered | `7E94CCAE0EAB624BD2CF878130022C11627548FD6E3C90F4D490B6D61B57D207` |
| Scoped EVM window, guard only (`allowed_targets = [0x792b...a4fb]`), then closed | `5DB134F446EEE1A940E88D47C096BA026F5DB3250E348F00FAC7DD16E05C49E4` · `E832BC9CA9BF9322E446DE2AF7AF737938098384E782AE4D4F969CBADA249C32` |
| AA #1 spending rule (vault v1.2 calls only) | `13E3FF9220F86D6CDB694FCC4330399FA849C608C267010D83A71BC9248F7EF4` |
| AA #1 agent authenticator linked | `4B84AF096F15E57B0D051B2E02F2B44E49AAC24A5E3C689A7ACD81357D850FFC` |
| AA #2 rule: `1 uqor/day`, `freeze()` only | `10C42872BB15B585C5F059E20CC8983BFA414758C7F2F0D1923183CC4B8943B3` |

### Agent actions that succeed
| Step | Transaction hash |
|---|---|
| `H1` Root mandate (`ML-DSA-87`) | `2F47735750EB1DB9FC91D1DE087E61C63839A122B7B92346723FF7E9B86172F0` |
| `H4a` Delegate Allocator (narrowed band `[45%, 65%]`) | `73079DC7EA849171CD5AEA3BDCC9E5E817E014FD529EA3ADFDBAE0369F0FB8D7` |
| `H6` Invoice paid (`1.5 fUSD`, 3× atomic `ML-DSA-87`) | `48498912B9BBE894EBE891502B3612F6297F3D2D4FDBA0D3F431FA313B27600F` |
| `A9` kill-switch: owner revokes root epoch (`O(1)`) | `5AB8FD7C831E41C1289EAD51D340A2CB73AC6AAC5FA92BC87980C3168DBD6723` |
| Autonomous heartbeat settlement (1 Dec, run #8) | `5903AB0D05FDB25E5E21F058D7151DE8237F2A9E6F3A26CD925DD9F8AFCE01AD` |

### Attacks the chain refused (`A1–A10`)
| Attack | Transaction hash | Refused with |
|---|---|---|
| `A1` Band widening (`[30%, 80%]`) | `7EE514DA51A8A6E491B6A429A52AA55BE5C0ACF1454851F15675781A03E8139D` | `AttenuationBandWidened(3000, 8000, 4000, 7000)` |
| `A2` Budget breach (`8 + 15 > 20`) | `CE5153458AFDF70DC38002A37A0514081B26A3D42B63779F1281EAC3F5DABF70` | `AttenuationBudgetExceeded(15000000, 12000000)` |
| `A3` Confused deputy | `A17B8EAA995E654F64CFC2B590A40A6D0897D7B5719270BF8A5D1C26666C19D9` | `ActionNotPermitted(2, 1)` |
| `A4` Zero-budget breakout | `1E11DA1BD52DE8894B26C7B350D6542211E4A63DFA5019C8E27B3AAFB8858E12` | `ActionNotPermitted(1, 0)` |
| `A5` Unlisted vendor | `6B6A7800A3B0C717AA6C4DC62A8B474AD35425191BC78C3FDB324D69AD5DDC72` | `VendorNotRegistered(0xc828...19ac)` |
| `A6` Invoice replay (`1.5 fUSD`) | `19836D561E73064FB044E418ADD7805C370E9C0383C9761585FFA13FEEB1CCD6` | `SubMandateBudgetExceeded(1500000, 500000)`: budget check fired first on `1.5 fUSD` (`0.5 fUSD` left after `H6`); the `InvoiceAlreadyPaid` replay lock is proven by the live A6 preset (`0.5 fUSD`) and `test_48` |
| `A7` Per-tx cap (`11 > 10 fUSD`) | `6443B5192218BC149FC2C44C5E2AFCDBB9B9DCBF54B4DA15E756039C211FC77B` | `SpendingLimitExceeded` (`x/abstractaccount`) |
| `A8` Frozen vault spend attempt | `1675AB472A8144A54C6B0F37DF5FF60F82ABABC39C9E1B2E3900DF28AFA89775` | `VaultIsFrozen()` |
| `A9` Old epoch after kill-switch | `68B63D71E06AC0BFBAA8CC0E8E58F762585C6206CA18E5CF19E88DBEC55165FD` | `EpochMismatch(2, 1)` |
| `A10` Self-delegation (`H-01`) | `31B2CCD68438AFBF1CF8805CC4E51D04F7E17A1BE22FFE6AAEBEDAF4BBBE13F3` | `SelfDelegationNotAllowed()` |

---

## Documentation

| Document | Purpose |
|---|---|
| [`JUDGES.md`](JUDGES.md) | 5-minute keyless judge walkthrough (Attack Lab, AI Replay, Kill-Switch, CLI) |
| [`AI_USAGE.md`](AI_USAGE.md) | Falsifiable Claims Ledger for the **Best AI-Native Build** award |
| [`docs/ai/LLM_BENCHMARK.md`](docs/ai/LLM_BENCHMARK.md) | Full 20-invoice `eiai/claude-sonnet-5.5` prompt-injection & on-chain `eth_call` log |
| [`docs/ai/BLIND_RED_TEAM.md`](docs/ai/BLIND_RED_TEAM.md) | Zero-context blind security audit uncovering `H-01..H-03` & v1.1 remediation |
| [`docs/ai/MISTAKES_AND_CATCHES.md`](docs/ai/MISTAKES_AND_CATCHES.md) | 16 concrete AI errors caught before or during deployment, with regression fixes |
| [`docs/cbom.json`](docs/cbom.json) | CycloneDX 1.6 cryptographic inventory (`npm run cbom`) |
| [`docs/SPEC.md`](docs/SPEC.md) · [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md) · [`docs/HONEST_LIMITS.md`](docs/HONEST_LIMITS.md) | Protocol lattice spec, adversary invariants (`I1–I9`), and explicit boundaries |

---

## Credits & Licence

- Prior art credited: **UCAN** and **Biscuit** (adapted to EVM smart accounts with NIST `ML-DSA-87`).
- Built on **QoreChain** (`@qorechain/sdk`, `@qorechain/pqc`, `@qorechain/qoresign`, `@qorechain/qoreseal`, `@qorechain/asset-kit`, `@qorechain/mcp`, `@qorechain/qorescan`) with source verification via **Hallmark** (`@agvswira/hallmark`) and Foundry testing via **OpenZeppelin Contracts** and **`forge-std`** (MIT / Apache-2.0).
- `@qorechain/asset-kit` `0.1.0`: Apache-2.0 Solidity contracts (`QoreChainHybridHolderGuard`, `QoreChainRwaVault`, and interfaces) are vendored unchanged under [`contracts/vendor/asset-kit/`](contracts/vendor/asset-kit/); upstream GPL-3.0 reference scripts are excluded so this repository stays strictly Apache-2.0.
- Licensed under **Apache-2.0** ([`LICENSE`](LICENSE)).
