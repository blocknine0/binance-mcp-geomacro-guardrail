# Pre-Trade Risk Guardrail Rules (Binance Agent OS + GeoMacro)

Before placing any Spot, Margin, or Futures order through `binance-agentic`:

1. Call `check_risk_gate` from `geomacro-risk-gate` for the relevant jurisdiction (`country_iso3`, e.g. `USA`, `CHN`, `TWN`, `RUS`, `IRN`, `DEU`) and category (`GEOPOLITICS`, `MACRO_FX`, or `CRITICAL_MINERALS`).
2. Use `FOCUSED` ($0.05 USDC) for quick directional checks, `STANDARD` ($0.15 USDC) for normal order sizing, or `COMPLEX` ($0.25 USDC) for leveraged/cross-corridor trades.
3. Act on the signed verdict:
  - `CONTINUE`: Proceed with Binance MCP order placement within user-approved limits.
  - `HOLD`: Pause execution, reduce position size, or ask for explicit human confirmation.
  - `BLOCK`: Do not place the order; log the Ed25519-signed GeoMacro brief instead.
