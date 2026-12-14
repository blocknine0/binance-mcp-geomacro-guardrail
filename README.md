# Binance MCP + GeoMacro Risk Gate Guardrail

Pre-trade geopolitical, macro/FX, and critical minerals risk guardrail for AI trading agents running on **Binance Agent OS** (`https://agent.binance.com/mcp/agentic`).

## Why pair GeoMacro with Binance MCP?

Autonomous agents on Binance Agent OS can read order books and place Spot/Futures trades in seconds, but exchange market data alone does not warn an agent about sudden sanctions, tariff shocks, or geopolitical escalations.

Adding `geomacro-risk-gate-mcp` gives your agent an accountless, Ed25519-signed pre-trade verdict (`CONTINUE`, `HOLD`, `BLOCK`) before an order fires.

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

## Pricing (x402 v2 USDC on BNB Smart Chain, Base, Polygon, Arc)

- `FOCUSED`: $0.05 USDC
- `STANDARD`: $0.15 USDC
- `COMPLEX`: $0.25 USDC

Docs: https://geomacro.live/llms-full.txt | npm: `geomacro-risk-gate-mcp`
