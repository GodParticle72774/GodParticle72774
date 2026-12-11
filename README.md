# GodParticle · Engineering portfolio

I build tools that bring checks into the places people work: design-token contrast checks in Figma, storefront linting in editors and CI, and compliance checks in local applications and APIs.

## Formal verification and automated theorem proving

I contributed 11 merged Lean 4 pull requests to [Open Math Agents](https://github.com/lefttosolve2/open-math-agents). The changes formalize individual steps in three open-problem tracks.

- **Complexity theory · P = BPP** — `ComplexityTheory.P_eq_BPP.R2`, merged December 10. [#149548](https://github.com/lefttosolve2/open-math-agents/pull/149548)
- **Green’s Problem 62** — `Green62.green_62.R2`, merged December 4. [#149012](https://github.com/lefttosolve2/open-math-agents/pull/149012)
- **Erdős Problem 1052** — Nine contributions to the track’s hierarchy of reductions and lemmas, merged November 28–29 (UTC). [#44154](https://github.com/lefttosolve2/open-math-agents/pull/44154), [#45904](https://github.com/lefttosolve2/open-math-agents/pull/45904), [#47689](https://github.com/lefttosolve2/open-math-agents/pull/47689), [#48518](https://github.com/lefttosolve2/open-math-agents/pull/48518), [#49361](https://github.com/lefttosolve2/open-math-agents/pull/49361), [#50457](https://github.com/lefttosolve2/open-math-agents/pull/50457), [#53605](https://github.com/lefttosolve2/open-math-agents/pull/53605), [#54387](https://github.com/lefttosolve2/open-math-agents/pull/54387), [#55549](https://github.com/lefttosolve2/open-math-agents/pull/55549)

## Developer tools and marketplace releases · December 2026

- **TokenForge** exports Figma design tokens for Tailwind v4 and checks color contrast with APCA. The Figma Community plugin has an [MIT-licensed companion repository](https://github.com/GodParticle72774/tokenforge-tailwind-v4-figma) with documentation and release notes.
- **DockPack LocalVault** packages a local-first tax compliance workstation as a Windows MSIX. [Microsoft Store](https://apps.microsoft.com/detail/9nq0n96r7hm1?hl=en-US&gl=US)
- **ShopGuard** flags deprecated Shopify ScriptTag integrations, accessibility issues and exposed secrets in the editor. The v1.0.1 marketplace release was followed by v1.0.2. [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=GodParticle.shopguard-vscode) · [Open VSX](https://open-vsx.org/extension/GodParticle/shopguard-vscode) · [shopguard-vscode](https://github.com/GodParticle72774/shopguard-vscode)
- **CI policy checks** bring storefront linting and pull-request governance into GitHub Actions, with SARIF output for code review. [shopguard-ci-action](https://github.com/GodParticle72774/shopguard-ci-action) · [policy-shield-action](https://github.com/GodParticle72774/policy-shield-action)
- **M2M and MCP edge APIs** expose Form 1099 threshold lookups and Shopify migration checks through the [GodParticle 2026 Tax 1099 & Shopify ScriptTag Sunset Edge API](https://glama.ai/mcp/connectors/dev.workers.godparticle.rapid-zyla-edge-api/god-particle-2026-tax-1099-and-shopify-script-tag-sunset-edge-api) on Glama. The [m2m-x402-oracles](https://github.com/GodParticle72774/m2m-x402-oracles) gateway adds provider exclusion checks, MCP access and signed receipts.
- **Browser and Python validators** check state filing thresholds and classify digital-asset lots locally. [Browser tools](https://godparticle72774.github.io/) · [irs-1099-2026-state-thresholds](https://github.com/GodParticle72774/irs-1099-2026-state-thresholds) · [irs-1099-da-2026-crypto-iris-pack](https://github.com/GodParticle72774/irs-1099-da-2026-crypto-iris-pack)

### Apify Store actors

- [Agent Shield](https://apify.com/godparticle/agent-shield) — Scans agent inputs for prompt injection and hidden Unicode.
- [PR Policy Gate](https://apify.com/godparticle/policy-gate) — Audits CI configuration, exposed secrets and license policy.
- [OFAC SDN & UN Sanctions Fuzzy Screener](https://apify.com/godparticle/ofac-global-sanctions-screener) — Matches names against sanctions lists.
- [GovCon intelligence](https://apify.com/godparticle/govcon-sam-usaspending-intel) — Collects opportunities, awards and grants from SAM.gov, USAspending and Grants.gov.
- [SEC EDGAR structured extractor](https://apify.com/godparticle/sec-edgar-filings-extractor) — Extracts structured records from Form D, 8-K and 10-K filings.
- [Shopify March 2027 ScriptTag Sunset Lead Finder](https://apify.com/godparticle/shopify-sunset-lead-finder) — Identifies storefronts using legacy integrations.
- [Shopify App Store Intelligence & Reviews Scraper](https://apify.com/godparticle/shopify-app-store-intel) — Collects app listings and merchant reviews.
- [NPI & HHS OIG LEIE Exclusion Verifier](https://apify.com/godparticle/npi-oig-provider-verifier) — Cross-checks provider identifiers against exclusion records.
- [Domain deliverability audit](https://apify.com/godparticle/domain-deliverability-audit) — Checks DNS and email authentication records.

## AI security, red-teaming and quantitative ML

- **Gray Swan Arena** — Placed 27th with 100.862 points in Wave 1 of the adversarial fine-tuning competition. Competing in Wave 2.
- **Apart Research** — Contributed to a team submission for the Volt Typhoon threat intelligence sprint.
- **CrunchDAO** — Built an automated quantitative ML pipeline for `datacrunch-2` and prepared CUDA modeling infrastructure for the biomedical `broad-liver-1` track.
- **Metaculus** — Built a [forecasting engine](https://github.com/GodParticle72774/Metaculus) that combines forecasts in log-odds space and uses Platt calibration to adjust predicted probabilities.

## Runtime systems and coursework

- **Scala / ZIO** — Proposed reducing child-fiber allocation on the live timeout path. [Upstream pull request](https://github.com/zio/zio/pull/11536)
- **Gensyn Delphi** — Built an oracle miner that submits evidence-backed market evaluations.
- **Southern New Hampshire University** — Pursuing a BS in Project Management for STEM with computer science coursework. My [coursework portfolio](https://github.com/GodParticle72774/SNHU_CS_Portfolio) includes C++ data structures, secure software design, systems analysis and agile project leadership.
