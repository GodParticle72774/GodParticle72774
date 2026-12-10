# M.A.B. (`GodParticle`) · Systems Architect & Compliance Engineering

**M.A.B. · Northwest Arkansas · `GodParticle72774`**

I design and ship local-first desktop workstations, IDE & CI static-analysis gates, machine-to-machine `x402`/MCP compliance oracles, statutory tax/crypto validation engines, and quantitative ML pipelines.

[![Interactive Validators](https://img.shields.io/badge/Live%20Validators-godparticle72774.github.io-10B981)](https://godparticle72774.github.io/)
[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-DockPack%20LocalVault-0078D4)](https://apps.microsoft.com/detail/9NQ0N96R7HM1)
[![VS Code Marketplace](https://img.shields.io/badge/VS%20Code-ShopGuard%20v1.0.2-007ACC)](https://marketplace.visualstudio.com/items?itemName=GodParticle.shopguard-vscode)
[![Open VSX](https://img.shields.io/badge/Open%20VSX-ShopGuard%20v1.0.2-A60EE5)](https://open-vsx.org/extension/GodParticle/shopguard-vscode)
[![GitHub Marketplace](https://img.shields.io/badge/GitHub%20Marketplace-2%20Actions%20v1.1.0-24292F)](https://github.com/marketplace/actions/shopguard-storefront-ci-gate)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-m2m--x402--oracles%20v1.0.0-1F6FEB)](https://registry.modelcontextprotocol.io/v0.1/servers?search=m2m-x402-oracles)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-9%20Live%20PPE%20Actors-00A86B)](https://apify.com/godparticle)

---

## 1. Desktop & IDE Engineering

| Product | Version & Status | Highlights | Links |
| :--- | :--- | :--- | :--- |
| **DockPack LocalVault** | `v0.1.1.0` · Certified on Microsoft Store | Zero-egress Windows 10/11 MSIX workstation for TY2026 51-jurisdiction Form 1099 compliance & supply-chain deduction evidence (Python 3.12, native Windows OCR, loopback UI, restrictive CSP). | [Microsoft Store (`9NQ0N96R7HM1`)](https://apps.microsoft.com/detail/9NQ0N96R7HM1) · [Pro License (`$79/mo`)](https://buy.polar.sh/polar_cl_a1jlff6ONZVin6Xe6QEdwNbVvlDva3SGYkKlK3AjXec) |
| **ShopGuard** | `v1.0.2` · Live on VS Code & Open VSX | Zero-dependency, zero-egress Shopify Liquid/HTML/JS linter for VS Code, Cursor, Windsurf & Antigravity: catches all 38 deprecated March 2027 `ScriptTag` apps, March 2027 Lemon Squeezy shutdown calls, WCAG 2.1 AA defects, and hardcoded API secrets. | [Source (`shopguard-vscode`)](https://github.com/GodParticle72774/shopguard-vscode) · [VS Code](https://marketplace.visualstudio.com/items?itemName=GodParticle.shopguard-vscode) · [Open VSX](https://open-vsx.org/extension/GodParticle/shopguard-vscode) · [Pro (`$19/mo`)](https://buy.polar.sh/polar_cl_SiC0WSswTPE6iMBmcb4iJEU5Q0h7LzfCLCPuV14vphh) |

## 2. CI/CD & DevSecOps GitHub Actions

| GitHub Action | Release | What It Enforces | Links |
| :--- | :--- | :--- | :--- |
| **ShopGuard Storefront CI Gate** | `v1.1.0` · Live | Automated PR static gate for Shopify theme `ScriptTag` deprecation, Lemon Squeezy sunset URLs, WCAG 2.1 AA accessibility regressions, and price/structured-data consistency with SARIF v2.1.0 Code Scanning upload. | [Repo (`shopguard-ci-action`)](https://github.com/GodParticle72774/shopguard-ci-action) · [GitHub Marketplace](https://github.com/marketplace/actions/shopguard-storefront-ci-gate) |
| **Policy Shield PR Gate** | `v1.1.0` · Live | Automated PR DevSecOps gate checking exposed credentials, license policy violations, unsafe MCP server configurations, and prompt-injection payloads with redacted SARIF v2.1.0 output. | [Repo (`policy-shield-action`)](https://github.com/GodParticle72774/policy-shield-action) · [GitHub Marketplace](https://github.com/marketplace/actions/policy-shield-pr-gate) |

## 3. Edge Oracles, MCP & Agentic Protocols (`x402`)

- **[`m2m-x402-oracles`](https://github.com/GodParticle72774/m2m-x402-oracles)** · Live Cloudflare Workers edge gateway ([`/llms.txt`](https://m2m-x402-oracles.godparticle.workers.dev/llms.txt)) providing machine-to-machine **Base Mainnet USDC `x402`** strict-402 compliance oracles (84,224-row HHS OIG LEIE + CMS NPPES provider verifier & 38-app Shopify ScriptTag sunset auditor), Streamable HTTP MCP endpoints, and Ed25519 cryptographic receipts. Published live in the [Official MCP Registry (`io.github.GodParticle72774/m2m-x402-oracles@1.0.0`)](https://registry.modelcontextprotocol.io/v0.1/servers?search=m2m-x402-oracles) and indexed on [Glama](https://glama.ai/mcp/connectors/io.github.GodParticle72774/m2m-x402-oracles).
- **`rapid-zyla-edge-api`** · Live Cloudflare Workers compliance API gateway ([`/llms.txt`](https://rapid-zyla-edge-api.godparticle.workers.dev/llms.txt)) syndicated across **RapidAPI Hub**, **Zyla API Hub** (Public APIs `16338` — US Tax 2026 Form 1099 State Thresholds & `16339` — Shopify Checkout & ScriptTag Sunset Audit), and the [Postman Public Network](https://www.postman.com/godparticle72774-8039174/godparticle-2026-compliance-apis/overview).

## 4. Statutory Tax & Crypto Compliance Engines (TY2026 / IRS IRIS)

| Engine | Scope & Verification | Source & Instant Digital Packs |
| :--- | :--- | :--- |
| **TY2026 51-State 1099-NEC / 1099-K Threshold Validator** | Enforces the TY2026 OBBBA `$2,000` federal threshold cliff, sub-`$2,000` state filing rules (`$600`–`$1,500`), Combined Federal/State Filing (CF/SF) dead-zone detection, and IRS IRIS transition validation. | [MIT Repo (`irs-1099-2026-state-thresholds`)](https://github.com/GodParticle72774/irs-1099-2026-state-thresholds) · [Full 51-State Pack (`$49` Polar)](https://buy.polar.sh/polar_cl_gsz9TMlxqXOV3wIUFpUNJKu8BcwPqm9dpYkft0GjCxO) |
| **TY2026 IRS Form 1099-DA Crypto & IRIS Validator** | Zero-dependency Python 4-bucket cost-basis lot-splitter (FIFO/HIFO/SpecID), `$10,000` qualifying stablecoin / `$600` PDAP & NFT de minimis cliffs, DTIF/TIN masking, and IRS Pub 5719 / SARIF validation. | [MIT Repo (`irs-1099-da-2026-crypto-iris-pack`)](https://github.com/GodParticle72774/irs-1099-da-2026-crypto-iris-pack) · [Full 40-Vector Pack (`$59` Polar)](https://buy.polar.sh/polar_cl_n4bVIJnOf8g3nLCsKUeEy60m3lHwzQAmL2IRG1QN5ur) |

## 5. Cloud Data & Compliance Actors (9 Live Apify Store PPE Actors)

All 9 Pay-Per-Event (PPE) actors are live on [**Apify Store (`apify.com/godparticle`)**](https://apify.com/godparticle) with REST, OpenAPI 3.1, and MCP interfaces:

1. [**`govcon-sam-usaspending-intel`**](https://apify.com/godparticle/govcon-sam-usaspending-intel) — Zero-proxy US federal contract opportunities (SAM.gov), historical awards (USAspending.gov), and Grants.gov funding intelligence.
2. [**`sec-edgar-filings-extractor`**](https://apify.com/godparticle/sec-edgar-filings-extractor) — Official SEC EDGAR 10-K, 10-Q, 8-K, Form 4, and XBRL filing metadata & structured extraction.
3. [**`shopify-app-store-intel`**](https://apify.com/godparticle/shopify-app-store-intel) — Shopify App Store intelligence covering pricing tiers, review velocity, categories, and developer footprint.
4. [**`shopify-sunset-lead-finder`**](https://apify.com/godparticle/shopify-sunset-lead-finder) — Deterministic detection of March 2027 deprecated `ScriptTag` exposure across storefronts.
5. [**`npi-oig-provider-verifier`**](https://apify.com/godparticle/npi-oig-provider-verifier) — Live CMS NPPES v2.1 lookup cross-checked against an 84,224-row HHS OIG LEIE exclusions snapshot.
6. [**`ofac-global-sanctions-screener`**](https://apify.com/godparticle/ofac-global-sanctions-screener) — Deterministic Jaro-Winkler fuzzy screening across 43,536 US OFAC SDN/ALT & UN Consolidated entries.
7. [**`domain-deliverability-audit`**](https://apify.com/godparticle/domain-deliverability-audit) — DoH MX, recursive RFC 7208 SPF, DMARC, DKIM, BIMI, MTA-STS, and IANA RDAP email security audit.
8. [**`policy-gate`**](https://apify.com/godparticle/policy-gate) — Pull-request governance evaluator checking required status checks, sensitive paths, and license policies.
9. [**`agent-shield`**](https://apify.com/godparticle/agent-shield) — AI agent input firewall flagging prompt injection, role spoofing, hidden Unicode, and unsafe tool instructions.

## 6. Quantitative ML, Forecasting & AI Safety Research

- **AI Safety & Adversarial ML:** **Gray Swan Arena Adversarial Fine-Tuning Top-30 Wave 1 finalist**, plus ongoing research in adversarial evaluation, threat intelligence, and autonomous agent safety.
- **Quantitative & Biomedical ML (CrunchDAO):** Active `datacrunch-2` live quantitative ML pipeline and local **RTX 5060 Ti CUDA (`PyTorch` / `cu128`)** modeling infrastructure prepared for `broad-liver-1`.
- **Decentralized Evidence Oracles (Gensyn Delphi):** Qualified multi-market oracle miner submitting verified, evidence-backed evaluations across active prediction markets.
- **Forecasting, Formal Verification & Runtime Systems:**
  - **Probabilistic Forecasting:** MIT-licensed [`Metaculus`](https://github.com/GodParticle72774/Metaculus) log-odds ensemble & Platt-calibrated forecasting engine (`104` unit tests).
  - **Lean 4 Formalization:** 9 merged pull requests formalizing reductions and lemmas for Erdős Problem 1052 ([merged PRs](https://github.com/lefttosolve2/open-math-agents/pulls?q=is%3Apr+is%3Amerged+author%3AGodParticle72774+Erdos1052)).
  - **Scala Async Runtime:** Open upstream performance PR reducing child-fiber allocation on the default live timeout path ([`zio/zio#11536`](https://github.com/zio/zio/pull/11536)).
- **Academic CS & Leadership:** Pursuing a **BS in Project Management for STEM** with Computer Science coursework (**4.0 GPA**, **Alpha Sigma Lambda**, expected Summer 2027) — see [**`SNHU_CS_Portfolio`**](https://github.com/GodParticle72774/SNHU_CS_Portfolio) for C++ data structures, secure software design, systems analysis, and Agile leadership artifacts.

---

**Core Stack:** Python · JavaScript/Node.js · Cloudflare Workers · C++ · Scala · SQL · Lean 4 · PyTorch/CUDA · MCP / `x402` · GitHub Actions / SARIF · Windows MSIX / WinRT · Docker

*Signed: **M.A.B. (`GodParticle`)***
