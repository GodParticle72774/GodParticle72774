# Mark Andrew Brannan (Andrew)

**Systems Architect · Technical Product Lead**

I build compliance tools that check sensitive records locally and hosted services that issue signed receipts. I lead product delivery from rule design and test fixtures through packaging for editors, CI and MCP clients.

Computer Science senior at Southern New Hampshire University (SNHU) · Project Management for STEM · 4.0 GPA · Alpha Sigma Lambda · Expected graduation Summer 2027

[Portfolio](https://godparticle72774.github.io/) · [MCP discovery](https://godparticle72774.github.io/.well-known/mcp-catalog.json) · [PyPI](https://pypi.org/project/gp-agent-chassis/) · [Open VSX](https://open-vsx.org/extension/GodParticle/shopguard-vscode) · [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=GodParticle.shopguard-vscode) · [Apify Store](https://apify.com/godparticle)

## Flagship production systems

| System | What it does | Access |
| --- | --- | --- |
| M2M x402 compliance gateway | Cloudflare Workers v2.0.0 serves MCP 2026-07-28 over Streamable HTTP. Provider and storefront checks return Ed25519 receipts with x402 on Base or Polar metering. | [Discovery](https://m2m-x402-oracles.godparticle.workers.dev/.well-known/mcp.json) · [Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.GodParticle72774%2Fm2m-x402-oracles/versions/2.0.0) |
| Tax and compliance suite | [gp-agent-chassis](https://pypi.org/project/gp-agent-chassis/) provides shared infrastructure. [w2-obbba-2026](https://pypi.org/project/w2-obbba-2026/) checks wage records. Two registered servers expose W-2 and 1099 checks. | [w2-obbba-mcp](https://pypi.org/project/w2-obbba-mcp/) · [ec01-1099-mcp](https://pypi.org/project/ec01-1099-mcp/) |
| ShopGuard IDE and CI | Checks Shopify Liquid for deprecated integrations, accessibility issues and exposed secrets. CI reports findings in SARIF. | [Open VSX 1.1.0](https://open-vsx.org/extension/GodParticle/shopguard-vscode) · [VS Code](https://marketplace.visualstudio.com/items?itemName=GodParticle.shopguard-vscode) · [GitHub Action](https://github.com/GodParticle72774/shopguard-ci-action) |
| DockPack LocalVault | Windows MSIX for offline 1099 and supplier compliance checks. No telemetry. | Microsoft Store · `9NQ0N96R7HM1` |
| Apify compliance and intelligence | Nine Server Actors cover policy, public records and commerce. Each exposes OpenAPI 3.1 and an MCP endpoint on Standby. | [Store](https://apify.com/godparticle) · [Endpoint catalog](https://godparticle72774.github.io/.well-known/mcp-catalog.json) |
| Browser, design and game tools | Frostline tracks refrigerant leaks in Chrome and Edge. TokenForge exports Figma design tokens to Tailwind v4. Touch Gesture Recorder captures input for Godot. | [Frostline privacy](https://github.com/GodParticle72774/frostline-privacy) · [TokenForge on Figma Community — companion docs](https://github.com/GodParticle72774/tokenforge-tailwind-v4-figma) · [Godot tool](https://godparticle72774.itch.io/godparticle-godot-touch-gesture-recorder-pro) |

## Engineering principles and standards

- Keep browser validation zero-egress. Send data to hosted services only through explicit client requests.
- Version statutory rules and schemas. Test threshold boundaries against fixed examples.
- Use SHA-256 for artifact integrity and track signature migration against [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final).
- Prefer MIT and other permissive dependencies. Automate tests, manifest checks and package preflight before release.

## Architecture snapshot

```text
IDE extensions and MCP clients
  ├─ Official MCP Registry ─┬─ PyPI → W-2 and 1099 servers → gp-agent-chassis
  │                         └─ Cloudflare Worker → metered checks → signed receipts
  └─ Apify Store → Standby Actors → /mcp
```

Install the local servers with `python -m pip install w2-obbba-mcp==1.0.0 ec01-1099-mcp==1.0.0`.

## Core technical stack

| Area | Technologies |
| --- | --- |
| Languages | Python, TypeScript, JavaScript, C++, GDScript |
| Protocols and cloud | MCP, JSON-RPC, OpenAPI 3.1, x402, Cloudflare Workers, Apify |
| Tooling and distribution | GitHub Actions, SARIF, PyPI, VS Code, Open VSX, MSIX |
