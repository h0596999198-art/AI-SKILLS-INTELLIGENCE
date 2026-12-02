# ChatGPT-controlled OpenClaw trading-skill integration

## Purpose

This registry stores a reviewed policy candidate for the existing `TRADING-AI-UNIVERSE` engine. It does not contain the trading engine, exchange credentials, project source, or account data.

## Authority model

- **ChatGPT is the sole central controller** and owns all decisions and command issuance.
- **OpenClaw is a subordinate executor** that runs only one exact tool selected by ChatGPT through the authenticated Termux bridge and Gateway `/tools/invoke`.
- OpenClaw agent/model turns, autonomous strategy selection, heartbeat trading, cron trading, and independent sub-agent authority are disabled for this integration.
- `TRADING-AI-UNIVERSE` owns market data, strategy evaluation, risk policy, portfolio state, and execution authorization.
- The registry is a read-only source of public reviewed metadata. It is not a runtime or permission grant.

## Runtime boundary

The local services are loopback-only:
- Trading API: `http://127.0.0.1:8000`
- OpenClaw Gateway: `http://127.0.0.1:18789`
- Termux bridge MCP: `http://127.0.0.1:8787/mcp`

OpenClaw calls the bridge as `termux_bridge`; ChatGPT invokes exact tool names through the Gateway. The Gateway's local tool policy remains authoritative. Never expose these local services through a public interface or unauthenticated tunnel.

## Current implementation facts

The bridge has typed KuCoin Classic Spot/Margin/Futures order tools with local enablement, account-mode checks, market-specific API scopes, credential mode 600, per-market size caps, exact per-action confirmation, and hard withdrawal/transfer permission rejection. The local Trading API has public Spot/Futures market data, opportunity scanning, and a deterministic RiskGate.

**The live execution path is not yet enabled:** the Trading API now issues short-lived HMAC permits for Futures, and the Bridge adapter is being wired to verify those permits before submitting combined TP/SL orders. End-to-end bridge tests and dedicated demo-account configuration are still pending. Therefore:
- Private account and market-data reads may be used for observation when locally enabled.
- Live place/cancel/amend tools remain blocked in this skill.
- No live order may be issued through an alternate path to bypass the RiskGate.
- The 2.69 USDT demo Futures balance and 1 USDT demo drawdown limit are not live-account risk limits.

## Credential and financial safety

KuCoin credentials remain inside the local trading runtime and bridge. Never put keys, tokens, balances, private account responses, local environment files, or logs into this repository.

Permanent prohibitions: withdrawals, transfers (including internal/sub-account transfers), deposits, wallet movement, Earn, borrowing, repayment, leverage changes, and account-mode changes.

## Activation procedure

1. Fetch only an approved catalog record.
2. Verify immutable source revision and SHA-256 digest.
3. Review the skill and consumer contract locally.
4. Confirm the local OpenClaw Gateway is authenticated and bound to loopback.
5. Configure the bridge using the guarded local tool; verify the Streamable HTTP MCP probe.
6. Enable only the approved read-only tool set.
7. Keep order-write tools blocked until Bridge permit-verification tests pass and a dedicated demo credential file, explicit risk limits, initial equity baseline, daily-loss/drawdown controls, and kill-switch state are locally verified.

A registry record in `discovered` or `under_review` state is not installable. Publishing this file does not install or activate anything.
