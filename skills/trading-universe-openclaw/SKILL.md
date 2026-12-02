---
name: trading-universe-control
description: ChatGPT-directed OpenClaw execution contract for the existing TRADING-AI-UNIVERSE service. OpenClaw executes exact commands selected by ChatGPT and never makes independent trading decisions.
---

# Trading Universe — ChatGPT Command / OpenClaw Executor

## Authority

**ChatGPT is the sole central controller.** ChatGPT owns market interpretation, strategy selection, risk decisions, order intent, code changes, and every command. OpenClaw is an execution plane only: it executes one exact tool selected by ChatGPT and returns the result. It must not choose trades, reinterpret strategy, change risk limits, or run autonomous trading.

Do not use OpenClaw agent/model turns as a second decision-maker. Command path: ChatGPT → authenticated Termux bridge → OpenClaw Gateway `/tools/invoke` → one named tool → result to ChatGPT.

## Local connection boundary

- Trading API: `http://127.0.0.1:8000`
- OpenClaw Gateway: `http://127.0.0.1:18789`
- Termux bridge: `http://127.0.0.1:8787`
- Loopback only. No LAN address, public tunnel, proxy, or alternate host.
- Use only the authenticated bridge and OpenClaw Gateway tool policy.
- Never call KuCoin REST directly from this skill.
- Never read environment files, credentials, tokens, shell history, process environments, or private key material.
- Never copy credentials, private account payloads, logs, or project source into this registry.

## Permitted observation

Trading API:
- `GET /health`, `GET /v1/status`, `GET /v1/execution/status`, `GET /v1/model/status`, `GET /v1/strategies`
- Opportunity scan and monitor status
- KuCoin Spot/Futures public klines, quotes, depth, metadata, funding, and mark price
- Optional private KuCoin Futures account and position reads, only when locally enabled

Bridge read tools:
- `termux_bridge__kucoin_api_key_permissions`
- `termux_bridge__kucoin_account_mode`
- `termux_bridge__kucoin_spot_accounts`
- `termux_bridge__kucoin_spot_open_orders`
- `termux_bridge__kucoin_futures_account`
- `termux_bridge__kucoin_futures_positions`
- `termux_bridge__kucoin_get_order`
- `termux_bridge__kucoin_spot_ticker`
- `termux_bridge__kucoin_futures_ticker`

Private account data remains local. Return only the minimum fields needed for ChatGPT's decision; never write balances, positions, fills, fees, or account responses to this registry, public issue comments, telemetry, or another project.

## Live trading writes — blocked

The Trading API contains a live risk-authorization endpoint, but the current GitHub bridge branch does **not** yet call that endpoint before KuCoin order submission. The published `lib/kucoin-trading.mjs` path still submits after local account/permission/size checks; it does not yet verify a short-lived HMAC permit bound to the exact order. Therefore the bridge is not yet safely integrated end to end.

Blocked:
- `termux_bridge__kucoin_place_order`
- `termux_bridge__kucoin_cancel_order`
- `termux_bridge__kucoin_amend_spot_order`

Do not invoke these tools directly or through an alternate path. The Bridge-to-Risk-Gate adapter must be committed to the bridge branch, verified against the Trading API permit contract, and tested for approved, denied, expired, replayed, and mismatched permits before this skill can expand write permissions.

The current local runtime is also fail-closed: Bridge live switch is false, Futures size cap is unset, Trading API live switch is false, dedicated credential path/profile and risk limits are unset, and both risk-policy/equity-baseline confirmations are false.

## Permanent financial prohibitions

Never expose or invoke withdrawals or transfers (including internal/sub-account transfers), deposits, wallet movement, Earn, borrowing, repayment, leverage changes, account-mode changes, or API permission changes. Margin auto-borrow and auto-repay remain false.

Never disable size caps, risk checks, kill switches, stale-data guards, idempotency, or permit verification.

## Reporting rules

1. Check Trading API and Gateway health before reporting runtime state.
2. Treat missing account state, stale data, disabled switches, incomplete risk policy, expired permits, or policy denials as hard blockers.
3. Opportunity scores are deterministic confluence scores, not probabilities or guarantees.
4. Distinguish public data, private account data, paper ledger, backtest, and live execution.
5. Never invent balances, positions, fills, fees, PnL, stop levels, or execution status.
6. A successful order acknowledgement is not proof of fill; reconcile order and fills separately.

## Registry status

This is a `discovered` registry candidate, not an installed or activated skill. Local Gateway registration, MCP probe, permission review, and operator enablement are still required. Registry publication does not grant runtime permissions.
