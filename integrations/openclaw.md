# ChatGPT-controlled OpenClaw trading-skill integration

## Purpose

This registry stores a reviewed policy candidate for the existing `TRADING-AI-UNIVERSE` engine. It does not contain the trading engine, exchange credentials, project source, or account data.

## Authority model

- **ChatGPT is the sole central controller** and owns all decisions and command issuance.
- **OpenClaw is a subordinate executor** that runs only one exact tool selected by ChatGPT through the authenticated Termux bridge and Gateway `/tools/invoke`.
- OpenClaw agent/model turns, autonomous strategy selection, heartbeat trading, cron trading, and independent sub-agent authority are disabled for this integration.
- `TRADING-AI-UNIVERSE` owns market data, strategy evaluation, the persistent risk ledger, and order authorization.
- The registry is a read-only source of public reviewed metadata. It is not a runtime or permission grant.

## Runtime boundary

The local services are loopback-only:
- Trading API: `http://127.0.0.1:8000`
- OpenClaw Gateway: `http://127.0.0.1:18789`
- Termux bridge MCP: `http://127.0.0.1:8787/mcp`

OpenClaw calls the bridge as `termux_bridge`; ChatGPT invokes exact tool names through the Gateway. The Gateway's local tool policy remains authoritative. Never expose these local services through a public interface or unauthenticated tunnel.

## Implemented Futures permit path

The bridge's `kucoin_place_order` client calls the Trading API `POST /v1/execution/authorize` before any Futures entry. The Trading API independently reads the dedicated account credentials, verifies Classic mode and API scopes, reads current account/positions and live market quality, checks the persistent risk ledger and all configured limits, and issues a short-lived HMAC permit bound to the exact order intent. The bridge verifies the signature, issuer, audience, expiry, nonce, and every order field before submitting a combined Futures TP/SL order.

The Trading API is an authorizer only; the bridge remains the sole KuCoin order writer. Spot and Margin entry and Spot amendment remain blocked pending their own risk gates. Regular Futures order cancellation is separately gated by the bridge live switch and account/API checks.

## Current local activation state

The code path is implemented, but the inspected local environment is deliberately fail-closed:
- Bridge `KUCOIN_LIVE_TRADING_ENABLED=false`.
- Bridge `KUCOIN_MAX_FUTURES_ORDER_SIZE` is unset.
- Trading API `LIVE_TRADING_ENABLED=false`.
- `KUCOIN_CREDENTIALS_FILE` and `KUCOIN_TRADING_ACCOUNT_PROFILE` are unset.
- The risk-policy and equity-baseline confirmation flags are false.
- All required live risk limits are unset.

Therefore no live order is currently authorized. The previous 2.69 USDT demo balance and 1 USDT demo drawdown limit are not silently reused as live-account limits. A dedicated account and explicit reviewed limits are required before the operator enables both independent switches.

## Credential and financial safety

KuCoin credentials remain inside the local trading runtime and bridge. Never put keys, tokens, balances, private account responses, local environment files, or logs into this repository.

Permanent prohibitions: withdrawals, transfers (including internal/sub-account transfers), deposits, wallet movement, Earn, borrowing, repayment, leverage changes, account-mode changes, and API permission changes.

## Activation procedure

1. Fetch only an approved catalog record and verify its immutable source revision and SHA-256.
2. Review the skill and consumer contract locally.
3. Confirm the local OpenClaw Gateway is authenticated and bound to loopback.
4. Configure the bridge using the guarded local tool; verify the Streamable HTTP MCP probe.
5. Enable only the reviewed tool set.
6. Configure a dedicated intended KuCoin account credential file, complete every live risk limit, confirm the initial equity baseline, and verify both local runtime switches remain disabled until those checks are reviewed.
7. Only then enable both switches and confirm `GET /v1/execution/status` reports permit issuance enabled.

A registry record in `discovered` or `under_review` state is not installable. Publishing this file does not install or activate anything.
