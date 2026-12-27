# GodParticle · Deterministic 2027 Compliance & Developer Tools

**100% Deterministic · Zero LLM · Zero Cloud Upload · Pay Once for 2027 Ruleset.**

Check a sample locally in your browser at **[godparticle.dev](https://godparticle.dev/)** or connect an offline-first validator to your MCP client. Every browser playground enforces `Content-Security-Policy: connect-src 'none'` so your inputs never leave the tab:

- **[Chrome 164 ECDSA P-256 CA Chain Gate](https://godparticle.dev/playgrounds/chrome-p256-chain.html)** (Mar 15, 2027 CA distrust · pure-JS ASN.1 DER)
- **[Roth Catch-Up 2027 Audit](https://godparticle.dev/playgrounds/roth-catchup-2027.html)** (IRS Notice 2026-66 / T.D. 10033 · `$155k` FICA / `$11,750` age 60–63)
- **[GitHub + npm Q1 2027 Auth Cutover](https://godparticle.dev/playgrounds/gha-npm-oidc-2027.html)** (Jan 5 token expiry · Feb 1 OAuth `#` ban · Feb 28 npm OIDC · Apr 1 `ubuntu-22.04` EOS)
- Classic previews: [CertAirlock-100](https://godparticle.dev/playgrounds/cert-airlock-100/) · [EN 16931 E-Invoice XML](https://godparticle.dev/playgrounds/einvoice/) · [TY 2026 1099 / IRIS](https://godparticle.dev/playgrounds/ec01/)

## Live Local MCP Servers & PyPI Packages (PEP 740 Provenance)

| Task | PyPI release | Official MCP Registry |
| --- | --- | --- |
| CA/B SC-081v3 100d/47d TLS, ACME ARI & CycloneDX 1.6 CBOM | [cert-airlock-100 1.1.0](https://pypi.org/project/cert-airlock-100/1.1.0/) | [Registry definition](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.GodParticle72774%2Fcert-airlock-100/versions/1.1.0) |
| EN 16931, XRechnung 3.0.2, ZUGFeRD, PL KSeF FA(3) & SK Peppol 2027 | [gp-einvoice-mcp 1.1.0](https://pypi.org/project/gp-einvoice-mcp/1.1.0/) | [Registry definition](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.GodParticle72774%2Fgp-einvoice-mcp/versions/1.1.0) |
| TY 2026 1099-NEC/IRIS thresholds & 2027 state PFML checks | [ec01-1099-mcp 1.2.0](https://pypi.org/project/ec01-1099-mcp/1.2.0/) | [Registry definition](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.GodParticle72774%2Fec01-1099-mcp/versions/1.2.0) |
| TY 2026 Form W-2 / W-3 OBBBA Code TT, TP, TTOC & TA checks | [w2-obbba-mcp 1.0.1](https://pypi.org/project/w2-obbba-mcp/1.0.1/) | [Registry definition](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.GodParticle72774%2Fw2-obbba-mcp/versions/1.0.1) |

All four servers, [gp-agent-chassis 1.0.1](https://pypi.org/project/gp-agent-chassis/1.0.1/), and [w2-obbba-2026 1.0.1](https://pypi.org/project/w2-obbba-2026/1.0.1/) ship with PEP 740 GitHub Actions OIDC provenance. Also available: [irs-1099-2026 1.0.0](https://pypi.org/project/irs-1099-2026/1.0.0/).

## Standalone Offline Commercial Packs & Team Suites

Every paid offline pack runs 100% locally on Python 3.10+ standard library with zero cloud uploads, zero API keys, and unlimited batch JSON/SARIF 2.1.0 exports:

- **$19 Individual Offline Packs:** [SkillHQ](https://skillhq.dev/skills/godparticle72774/ifrs18-esef-2027-validator-pack) (IFRS 18 ESEF 2027, IRS 1099, DE XRechnung, CA/B SC-081) · [Agensi Storefront](https://www.agensi.io/creators/godparticle)
- **$149 Pro Pass (All 10 Offline 2027 Packs — Single Developer):** [Instant Download on Payhip](https://payhip.com/b/kwZar)
- **$299 5-Seat / Multi-Client Team Pack (Corporate-Card Friendly Under $500):** [Polar MoR (Global VAT + All Hub License Keys)](https://buy.polar.sh/polar_cl_R9mWjGaIgxE4mZVwkOIZgGTtsJwEElGrzOvmp4DKuj0) · [Payhip 10-Pack Suite](https://payhip.com/b/zBwAQ)

## Hosted APIs, Agent Discovery & Skills

- **[api.godparticle.dev](https://api.godparticle.dev/.well-known/mcp.json)** ([m2m-x402-oracles 2.0.0](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.GodParticle72774%2Fm2m-x402-oracles/versions/2.0.0)): Streamable HTTP MCP 2026-07-28 gateway with Ed25519 clearance receipts, x402 USDC on Base, and Polar credits.
- **[Nine Apify Server Actors](https://apify.com/godparticle)** exposing authenticated Standby `/mcp` endpoints. See the [machine-readable MCP catalog](https://godparticle.dev/.well-known/mcp-catalog.json) and [llms.txt](https://godparticle.dev/llms.txt).
- **[compliance-agent-skills](https://github.com/GodParticle72774/compliance-agent-skills)**: MIT-licensed skills for `skills.sh` and Gemini CLI (`gemini-extension.json`).

## Editors, CI Actions & Desktop Tools

- **ShopGuard 1.3.0** catches deprecated Shopify scripts and accessibility issues in [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=GodParticle.shopguard-vscode), [Open VSX](https://open-vsx.org/extension/GodParticle/shopguard-vscode), and the [npm CLI](https://registry.npmjs.org/shopguard-cli/1.2.0).
- **GitHub Marketplace Actions:** [ShopGuard CI](https://github.com/GodParticle72774/shopguard-ci-action) · [Policy Shield](https://github.com/GodParticle72774/policy-shield-action) · [1099 IRIS CI](https://github.com/GodParticle72774/irs-iris-1099-ci-action).
- **Desktop & Godot:** [DockPack LocalVault 0.1.1.0](https://apps.microsoft.com/detail/9NQ0N96R7HM1) (Windows offline app) · [Camera QA](https://godparticle72774.itch.io/godparticle-camera-qa-occlusion-pro-godot-43-48) · [Touch Gesture Recorder](https://godparticle72774.itch.io/godparticle-godot-touch-gesture-recorder-pro).

Support: `support@godparticle.dev` · All tools are deterministic engineering validators provided as-is (not legal, tax, accounting, or financial advice).
