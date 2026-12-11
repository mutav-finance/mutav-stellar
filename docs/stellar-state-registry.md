# Stellar state registry

**Status: parked, 2026-12-11.** MUTAV's protocol work runs on Solana, in [`mutav-protocol-solana`](https://github.com/mutav-finance/mutav-protocol-solana). The Stellar line is not maintained. This document records where it stood when it was parked, so the open issues could be closed without losing anything. To pick the line back up, start here and reopen the issues you need.

## What exists

| | State at parking |
|---|---|
| Repo | `mutav-stellar`, last commit `9c031ce` (2026-12-05), 47 commits since 2026-04-19 |
| Contracts | `contracts/stage1/reserve_vault` and `contracts/stage2/fund` (Soroban, Rust) |
| Audit | Not audited. Internal review only (the 2026-05-27 global audit, issue #49) |
| SDK | `@mutav-finance/mutav-stellar` 0.1.0, never published to npm |
| Deployment | Testnet only: `CBEUN2QV…JQ6R` (see [`pre-launch-checklist.md`](./pre-launch-checklist.md)). Nothing on mainnet |
| Pre-launch checklist | 26 items, none checked |
| Architecture | [`docs/architecture/`](./architecture/) 01–07: overview, actors and trust, contract, off-chain integrations, operational layer, flows, deployment topology |
| Consumers | `mutav-app` was to run the operator runtime as Convex Actions and host the investor dApp in `apps/fund/`. Neither was built |

Still open elsewhere, on purpose: `mutav-app#469` and `mutav-app#478` (the invoice poller that reads Stellar payments) stay open, because they concern code in `mutav-app` and not this line.

## Issues closed with this registry

All were closed as *not planned* on 2026-12-11, each with a link here. Reopen any of them to resume it.

### mutav-stellar (37)

**Stage 2 Fund contract: open findings**, from the 2026-05-27 global audit. These must be fixed before any Fund deployment beyond testnet.

| # | Title |
|---|---|
| [28](https://github.com/mutav-finance/mutav-stellar/issues/28) | `sweep_usdc` must enforce the ready-redemption USDC reserve |
| [30](https://github.com/mutav-finance/mutav-stellar/issues/30) | `cover_default` needs a per-call cap, a per-epoch cap and a two-step timelock |
| [32](https://github.com/mutav-finance/mutav-stellar/issues/32) | `set_classic_wallet` needs a two-step proposal and timelock |
| [33](https://github.com/mutav-finance/mutav-stellar/issues/33) | `record_offchain_payout` needs a whitelist and a rate limit |
| [108](https://github.com/mutav-finance/mutav-stellar/issues/108) | Oracle key-compromise threat cluster: Fund audit scope and an oracle-pause capability |
| [54](https://github.com/mutav-finance/mutav-stellar/issues/54) | Upgrade and migration policy for Fund: propose, delay, execute |
| [49](https://github.com/mutav-finance/mutav-stellar/issues/49) | Global audit 2026-05-27: index and summary |

**SDK and scripts**

| # | Title |
|---|---|
| [113](https://github.com/mutav-finance/mutav-stellar/issues/113) | Transaction builder for `reserve_vault.withdraw` |
| [84](https://github.com/mutav-finance/mutav-stellar/issues/84) | Typed event decoders for Fund contract events |
| [37](https://github.com/mutav-finance/mutav-stellar/issues/37) | Nominal types module at `src/core/types.ts` |
| [86](https://github.com/mutav-finance/mutav-stellar/issues/86) | Address registry and SDK default `contractId` resolution |
| [68](https://github.com/mutav-finance/mutav-stellar/issues/68) | Read-only CLIs: fund state, investor, redemption queue |
| [70](https://github.com/mutav-finance/mutav-stellar/issues/70) | Admin operations CLI (testnet) |
| [82](https://github.com/mutav-finance/mutav-stellar/issues/82) | Soroban SDK v27 bump |

**Testing, CI and release**

| # | Title |
|---|---|
| [39](https://github.com/mutav-finance/mutav-stellar/issues/39) | Test strategy umbrella: CI lane, auth-required, sparse setters, property invariants |
| [73](https://github.com/mutav-finance/mutav-stellar/issues/73) | Integration tests against the deployed testnet Fund |
| [42](https://github.com/mutav-finance/mutav-stellar/issues/42) | CI and supply-chain hardening |
| [52](https://github.com/mutav-finance/mutav-stellar/issues/52) | SDK versioning, release process and cross-repo CI gate |
| [85](https://github.com/mutav-finance/mutav-stellar/issues/85) | Wasm artifact upload and checksums in CI |
| [88](https://github.com/mutav-finance/mutav-stellar/issues/88) | Tag-driven release workflow, SLSA attestation and CHANGELOG |

**Docs and runbooks**

| # | Title |
|---|---|
| [19](https://github.com/mutav-finance/mutav-stellar/issues/19) | Runbook: `cover_default` |
| [41](https://github.com/mutav-finance/mutav-stellar/issues/41) | Operator-key runbook |
| [89](https://github.com/mutav-finance/mutav-stellar/issues/89) | Runbook: `sweep_usdc` |
| [90](https://github.com/mutav-finance/mutav-stellar/issues/90) | Runbook: pause and unpause |
| [91](https://github.com/mutav-finance/mutav-stellar/issues/91) | Runbook: admin two-step handover |
| [92](https://github.com/mutav-finance/mutav-stellar/issues/92) | Runbook: vulnerability disclosure response |
| [45](https://github.com/mutav-finance/mutav-stellar/issues/45) | `cover_default` sequence diagram |
| [46](https://github.com/mutav-finance/mutav-stellar/issues/46) | Threat model (audit prep) |
| [48](https://github.com/mutav-finance/mutav-stellar/issues/48) | Rustdoc coverage, module overview, SPDX |
| [72](https://github.com/mutav-finance/mutav-stellar/issues/72) | Testnet walkthrough from a clean repo |
| [79](https://github.com/mutav-finance/mutav-stellar/issues/79) | Informed protocol review pass (whitepaper §13) |

**Planning stories** (the July 2026 story layer)

| # | Title |
|---|---|
| [101](https://github.com/mutav-finance/mutav-stellar/issues/101) | Phase A: testnet and operability (Fund contract) |
| [102](https://github.com/mutav-finance/mutav-stellar/issues/102) | Admin and operator hardening, power caps |
| [103](https://github.com/mutav-finance/mutav-stellar/issues/103) | Operational runbooks |
| [104](https://github.com/mutav-finance/mutav-stellar/issues/104) | Docs and audit prep |
| [105](https://github.com/mutav-finance/mutav-stellar/issues/105) | SDK and types |
| [106](https://github.com/mutav-finance/mutav-stellar/issues/106) | CI, release, tests and security |

### mutav-app (16)

**Stage 2 operator runtime** (Convex Actions that were to replace the `mutav-stellar` daemons)

| # | Title |
|---|---|
| [141](https://github.com/mutav-finance/mutav-app/issues/141) | On-ramp Action: Horizon polling → `receive_payment` |
| [142](https://github.com/mutav-finance/mutav-app/issues/142) | Off-ramp Workflow: weekly redemption cycle |
| [144](https://github.com/mutav-finance/mutav-app/issues/144) | Heartbeat cron: contract instance TTL renewal |
| [146](https://github.com/mutav-finance/mutav-app/issues/146) | TTL watchdog cron: per-investor balance TTL renewal |
| [163](https://github.com/mutav-finance/mutav-app/issues/163) | DR and backup posture for operator-runtime state |
| [164](https://github.com/mutav-finance/mutav-app/issues/164) | Observability stack for Convex Actions |
| [165](https://github.com/mutav-finance/mutav-app/issues/165) | Operator-runtime runbooks for six Convex Actions |
| [235](https://github.com/mutav-finance/mutav-app/issues/235) | Story: operator runtime and reliability (stage 2) |

**Stage 2 investor dApp**

| # | Title |
|---|---|
| [162](https://github.com/mutav-finance/mutav-app/issues/162) | `apps/fund` investor dApp: deposit, request, cancel, reclaim |
| [236](https://github.com/mutav-finance/mutav-app/issues/236) | Story: investor dApp (stage 2) |
| [359](https://github.com/mutav-finance/mutav-app/issues/359) | pt-BR investor pages ship English; fund adopts AppShell |

**Transparency on Stellar**

| # | Title |
|---|---|
| [351](https://github.com/mutav-finance/mutav-app/issues/351) | Vault-idle balance does not reconcile with the linked testnet explorer |
| [352](https://github.com/mutav-finance/mutav-app/issues/352) | "Verify on the Stellar network" link returns Contract not found |

**Money and Stellar plumbing**

| # | Title |
|---|---|
| [77](https://github.com/mutav-finance/mutav-app/issues/77) | Per-agency Horizon polling for Etherfuse proxies |
| [84](https://github.com/mutav-finance/mutav-app/issues/84) | Outbound idempotency keys for Etherfuse and Stellar submits |
| [358](https://github.com/mutav-finance/mutav-app/issues/358) | Money: Cents brand, currency field, rounding policy, BRL↔stroop boundary |

### mutav (4)

| # | Title |
|---|---|
| [155](https://github.com/mutav-finance/mutav/issues/155) | EPIC 2: Stage 1 contract |
| [156](https://github.com/mutav-finance/mutav/issues/156) | EPIC 3: Stage 2 contract |
| [166](https://github.com/mutav-finance/mutav/issues/166) | EPIC 8: Protocol SDK and infra |
| [124](https://github.com/mutav-finance/mutav/issues/124) | Audit Fund share-accounting precision: integer division rounding to zero |

## Lessons that carried over to Solana

Several Stellar findings have counterparts in the Solana design: two-step, time-locked admin changes; caps on claim payouts per call and per period; keeping operator and admin authority apart; and share-accounting rounding. If the Stellar line resumes, check `mutav-protocol-solana`'s ADRs and audit reports before redoing this work.
