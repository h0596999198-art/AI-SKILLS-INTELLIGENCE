---
name: trading-universe-control
description: ChatGPT-directed OpenClaw execution contract for the existing TRADING-AI-UNIVERSE service. OpenClaw executes exact commands selected by ChatGPT and never makes independent trading decisions.
---

# Trading Universe — ChatGPT Command / OpenClaw Executor

## Authority and decision ownership

**ChatGPT is the sole central controller.** ChatGPT owns strategy selection, market interpretation, risk decisions, order intent, code-change requests, and every command. OpenClaw is a subordinate execution plane only. It must execute one exact, explicitly named tool call selected by ChatGPT and return the result. It must not reinterpret the request, choose a trade, alter strategy parameters, change risk limits, or start autonomous trading.

Do not use an OpenClaw agent/model turn as a second decision-maker. The supported control path is ChatGPT → authenticated Termux bridge → OpenClaw Gateway single-tool invocation → one named tool → result to ChatGPT.

## Connection boundary

- Trading engine API: `http://127.0.0.1:8000` only.
- OpenClaw Gateway: `http://127.0.0.1:18789` only.
- Termux bridge: `http://127.0.0.1:8787` only.
- Never use LAN addresses, public URLs, tunnels, proxies, or alternate hosts for these local control surfaces.
- Invoke tools only through the authenticated bridge and OpenClaw Gateway tool policy.
- Never call KuCoin REST directly from this skill or bypass the bridge.
- Never read environment files, credential files, OpenClaw tokens, shell history, process environments, or private key material.
- Never copy credentials, account payloads, private logs, or project files into this registry.

## Permitted read-only observation

General health and status:
- Trading API `GET /health`, `GET /v1/status`, `GET /v1/model/status`, `GET /v1/strategies`
- Opportunity scan and monitor status
- KuCoin Spot and Futures public market data: klines, quotes, depth, symbol/contract metadata, funding, and mark price
- Optional private KuCoin Futures account and position reads, only when locally enabled

Bridge read tools (via OpenClaw's configured `termux_bridge` MCP server):
- `termux_bridge__kucoin_api_key_permissions`
- `termux_bridge__kucoin_account_mode`
- `termux_bridge__kucoin_spot_accounts`
- `termux_bridge__kucoin_spot_open_orders`
- `termux_bridge__kucoin_futures_account`
- `termux_bridge__kucoin_futures_positions`
- `termux_bridge__kucoin_get_order`
- `termux_bridge__kucoin_spot_ticker`
- `termux_bridge__kucoin_futures_ticker`

Private account data must remain local. Summarize only the minimum information needed for ChatGPT's decision; never write balances, positions, fills, fees, or account responses into the registry, public logs, or another project.

## Trading write permissions — blocked pending Risk Gate integration

The local `TRADING-AI-UNIVERSE` RiskGate now exposes a Futures authorization endpoint that evaluates the account, market, risk ledger, and exact order intent before issuing a short-lived HMAC permit. The bridge adapter is being wired to verify that permit and submit a combined Futures TP/SL order. The end-to-end bridge tests and dedicated demo-account configuration are not yet complete. Therefore this skill **does not authorize live writes yet**.

Blocked until the Bridge-to-Risk-Gate permit flow passes end-to-end tests and the dedicated demo-account risk policy is explicitly configured:
- `termux_bridge__kucoin_place_order`
- `termux_bridge__kucoin_cancel_order`
- `termux_bridge__kucoin_amend_spot_order`

Do not invoke these tools directly as a workaround. When the live Risk Gate integration is complete, the contract must be updated and tested before these tools are enabled through OpenClaw. ChatGPT will then provide the exact order parameters; OpenClaw still will not select trades or manage strategy autonomously.

## Hard financial prohibitions

These are permanent:
- No withdrawals or transfers, including internal transfers or sub-account transfers.
- No deposits, wallet movement, Earn, borrowing, repayment, leverage changes, or account-mode changes.
- No changes to KuCoin API permissions.
- No disabling size caps, risk checks, kill switches, stale-data guards, or idempotency controls.

The KuCoin bridge independently enforces Classic account mode, market-specific API permissions, credential-file mode 600, positive size caps, explicit per-action confirmation, and rejection of withdrawal/transfer permissions. Margin auto-borrow and auto-repay remain disabled.

## Decision and reporting rules

1. Check Trading API and OpenClaw health before reporting system state.
2. Treat unavailable services, stale market data, missing account state, disabled live trading, missing Risk Gate authorization, or policy denials as hard blockers.
3. Treat opportunity scores as deterministic confluence scores, not probabilities or guarantees.
4. Distinguish public market data, private account data, paper ledger, backtest, and live execution.
5. State symbol, venue, market type, timeframe, observation timestamp, and data warnings.
6. Never invent balances, positions, fills, fees, PnL, stop levels, or execution status.
7. A successful order submission acknowledgement is not proof of fill; reconcile the order and fills separately.

## Prohibited execution surfaces

- No autonomous agent turns, background strategies, heartbeat trading, cron trading, or sub-agent delegation.
- No shell execution, arbitrary code execution, browser automation, unrestricted file writes, or direct KuCoin REST calls through this skill.
- No risk-policy edits or live-mode enablement.
- No claim that an order was submitted or completed unless the exact tool result confirms it.

## Runtime activation

This is a registry candidate, not an installed or activated OpenClaw skill. A local administrator must review the candidate, verify all referenced APIs and the Gateway tool policy, configure the loopback bridge, and explicitly enable the approved capability set. Registry publication does not grant runtime permissions.
