# Binance MCP + GeoMacro Risk Gate Guardrail

Pre-trade geopolitical, macro/FX, bilateral corridor, sanctions, and critical minerals risk guardrail for AI trading agents running on **Binance Agent OS** (`https://agent.binance.com/mcp/agentic`).

## Why pair GeoMacro with Binance MCP?

Autonomous agents on Binance Agent OS can read order books and place Spot/Futures trades in seconds, but exchange market data alone does not warn an agent about sudden sanctions, tariff shocks, or geopolitical escalations.

Adding `geomacro-risk-gate-mcp` (`v1.1.0` on npm) gives your agent accountless, Ed25519-signed pre-trade verdicts (`CONTINUE`, `REDUCE_LIMIT`, `REQUIRE_APPROVAL`, `PAUSE`) before an order fires.

## Quickstart (30 seconds)

Copy `.mcp.json` into Claude Desktop, Claude Code, Codex, Cursor, or VS Code:

    {
      "mcpServers": {
        "binance-agentic": {
          "type": "http",
          "url": "https://agent.binance.com/mcp/agentic"
        },
        "geomacro-risk-gate": {
          "command": "npx",
          "args": ["-y", "geomacro-risk-gate-mcp"]
        }
      }
    }

Then include `GUARDRAIL.md` in your agent's system prompt or `CLAUDE.md`.

## Included MCP Tools (`geomacro-risk-gate-mcp@1.1.0`)

- `check_risk_gate`: 3-tier Country Risk Gate (`GEOPOLITICS`, `MACRO_FX`, `CRITICAL_MINERALS`) with multi-currency x402 (`network`, `currency`) or `GEOMACRO_API_KEY`.
- `check_corridor_gate`: Bilateral corridor risk gate (`origin_iso3` -> `destination_iso3`) with chokepoint war-risk bps and OFAC tier.
- `screen_sanctions`: Country, entity name, and HS-code screening against OFAC, FATF AML, and export controls.
- `get_live_risk_finds`: Free live geopolitical, macro/FX, and critical mineral intelligence cards.

## Multi-Currency x402 v2 Pricing (No API Key Required)

- **BNB Smart Chain (`eip155:56`):** **USDT** (`0x55d398326f99059fF775485246999027B3197955`) & **USDC** (`0x8AC76a51cc950d9822D68b83fE1Ad97B32Cd580d`), 18-decimal Permit2 via `https://x402.dexter.cash`
- **Base (`eip155:8453`), Polygon (`eip155:137`), Arbitrum (`eip155:42161`), Optimism (`eip155:10`), Arc (`eip155:5042`):** **USDC**
- **X Layer (`eip155:196`):** **USDT0** & **USDC**
- Tiers: `FOCUSED` ($0.05), `STANDARD` ($0.15), `COMPLEX` ($0.25)

Docs: https://geomacro.live/llms-full.txt | npm: `geomacro-risk-gate-mcp`
