# Andrew Brannan | Technical Project Lead & Software Systems Architect

**Mark Andrew Brannan (Andrew) · Northwest Arkansas · GodParticle**

I build tools that help engineers decide whether a change is safe to ship. My storefront and policy checks report failures where developers review code. My Windows software keeps supplier and tax records on the workstation. In forecasting and formal mathematics, I work on a related question: what evidence should a reviewer need before accepting a result?

[![VS Code Marketplace](https://img.shields.io/badge/VS_Code-ShopGuard-22577A)](https://marketplace.visualstudio.com/items?itemName=GodParticle.shopguard-vscode) [![Apify Store](https://img.shields.io/badge/Apify-5_public_Actors-365B46)](https://apify.com/godparticle) [![Microsoft Store](https://img.shields.io/badge/Microsoft_Store-DockPack_LocalVault-454B66)](https://apps.microsoft.com/detail/9NQ0N96R7HM1)

## Shipped software

| Product | What it does | Where to find it |
| --- | --- | --- |
| ShopGuard for editors · v1.0.1 | Zero-dependency static analysis for VS Code and compatible editors, including Cursor, Windsurf and Google Antigravity. Flags legacy e-commerce integrations, accessibility regressions and hardcoded secrets before a pull request. | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=GodParticle.shopguard-vscode) · [Open VSX](https://open-vsx.org/extension/GodParticle/shopguard-vscode) |
| ShopGuard Storefront CI Gate · v1.0.0 | Checks Shopify theme changes for obsolete scripts, missing accessible labels and differences between displayed prices and structured data. Reports findings as SARIF 2.1.0 for GitHub Code Scanning. | [Source](https://github.com/GodParticle72774/shopguard-ci-action) · [GitHub Marketplace](https://github.com/marketplace/actions/shopguard-storefront-ci-gate) |
| Policy Shield PR Gate · v1.0.0 | Checks pull requests for exposed credentials, license-policy violations, unsafe MCP configuration and prompt injection. Redacts sensitive findings before writing SARIF. | [Source](https://github.com/GodParticle72774/policy-shield-action) · [GitHub Marketplace](https://github.com/marketplace/actions/policy-shield-pr-gate) |
| DockPack LocalVault · Windows 10/11 | Local-first MSIX workstation for supply-chain deduction evidence and 1099 workflows across 50 states and DC. Python 3.12, native Windows OCR, a loopback interface and a restrictive content security policy keep document processing on the device. | [Microsoft Store · 9NQ0N96R7HM1](https://apps.microsoft.com/detail/9NQ0N96R7HM1) |

### Compliance and AI safety services

Five Apify Actors expose checks through REST and the Model Context Protocol (MCP). The data sizes below describe published snapshots.

- **Sanctions screening.** Jaro-Winkler name matching across a 43,536-entry OFAC and UN snapshot, with a hash identifying the data used. [OFAC Global Sanctions Screener](https://apify.com/godparticle/ofac-global-sanctions-screener)
- **Provider verification.** Looks up providers in CMS NPPES and checks an 84,224-row HHS OIG exclusions snapshot. [NPI/OIG Provider Verifier](https://apify.com/godparticle/npi-oig-provider-verifier)
- **Domain deliverability.** Checks SPF lookup limits, DMARC policy and RDAP registration data. [Domain Deliverability Audit](https://apify.com/godparticle/domain-deliverability-audit)
- **Agent input safety.** Flags role spoofing, hidden Unicode and unauthorized tool instructions in documents and tool output. [Agent Shield](https://apify.com/godparticle/agent-shield)
- **Pull-request policy.** Evaluates a PR snapshot for missing checks, unreviewed merges, sensitive paths and license risks. [Policy Gate](https://apify.com/godparticle/policy-gate)

## Forecasting, AI evaluation and formal verification

**Forecast calibration.** My MIT-licensed Metaculus engine combines forecasts in log-odds space, supports Platt scaling, and brings FRED observations and market-implied probabilities into the research pipeline. A separate critic gets one round to challenge the forecasts. The public source includes 104 unit tests. [Metaculus forecasting engine](https://github.com/GodParticle72774/Metaculus)

**Lean 4.** I contributed nine merged pull requests formalizing reductions and supporting lemmas for Erdős Problem 1052. One proof rules out a branch of the argument by combining a divisibility bound with a bound on a divisor sum. [Merged Erdős 1052 contributions](https://github.com/lefttosolve2/open-math-agents/pulls?q=is%3Apr+is%3Amerged+author%3AGodParticle72774+Erdos1052) · [Example proof](https://github.com/lefttosolve2/open-math-agents/pull/55549)

**Scala runtime engineering.** My open ZIO proposal reduces child-fiber allocation on the default live timeout path. Its regression tests cover finalization and the change was exercised across JVM, Scala.js and Scala Native. [ZIO PR #11536](https://github.com/zio/zio/pull/11536)

**Adversarial ML.** I participate in Gray Swan Arena safety evaluations and Apart Research work on threat intelligence and agent attribution.

## Education and technical leadership

I’m pursuing a **BS in Project Management for STEM** at Southern New Hampshire University, with Computer Science coursework, a **4.0 GPA** and membership in **Alpha Sigma Lambda**. Expected graduation is **Summer 2027**. My work spans technical project leadership, engineering management, product ownership and software architecture.

My academic portfolio follows decisions from requirements through implementation and review. It includes a C++ course catalog, a software security review for a financial application, DriverPass system design and an agile retrospective from the Scrum Master role. [SNHU Computer Science portfolio](https://github.com/GodParticle72774/SNHU_CS_Portfolio)

**Core stack** · Python, C++, Java, JavaScript/Node.js, SQL, Lean 4, OpenGL, GitHub Actions, SARIF, MSIX, Windows SDK, Docker, PyTorch/CUDA and MCP.
