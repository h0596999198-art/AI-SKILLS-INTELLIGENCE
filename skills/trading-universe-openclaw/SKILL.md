---
name: trading-universe-control
description: Read-only OpenClaw skill for observing the local TRADING-AI-UNIVERSE engine and KuCoin market data. It does not place or manage orders.
---

# Trading Universe — OpenClaw Control Skill

## Authority

OpenClaw is the sole controller for this integration. This skill is a read-only observation interface to the existing local `TRADING-AI-UNIVERSE` API. It is not an exchange execution adapter and must not create a second agent controller.

## Connection boundary

- Use only the local API base URL `http://127.0.0.1:8000`.
- Never use a LAN address, public URL, tunnel, proxy, or alternate host.
- Use HTTP `GET` only. Do not send POST, PUT, PATCH, or DELETE requests.
- If the API is unreachable, report it as unavailable. Do not start services, change configuration, or try another host without an explicit operator instruction.
- Do not read environment files, credential files, OpenClaw auth tokens, shell history, process environments, or private key material.
- Never copy credentials, account payloads, private logs, or project files into this registry.

## Permitted read-only endpoints

General health and status:
- `GET /health`
- `GET /v1/status`
- `GET /v1/model/status`
- `GET /v1/strategies`

KuCoin Spot public market data:
- `GET /v1/market-data/kucoin-spot/health`
- `GET /v1/market-data/kucoin-spot/klines`
- `GET /v1/market-data/kucoin-spot/quote`
- `GET /v1/market-data/kucoin-spot/depth`
- `GET /v1/market-data/kucoin-spot/symbol`

KuCoin Futures public market data:
- `GET /v1/market-data/kucoin-futures/health`
- `GET /v1/market-data/kucoin-futures/klines`
- `GET /v1/market-data/kucoin-futures/quote`
- `GET /v1/market-data/kucoin-futures/depth`
- `GET /v1/market-data/kucoin-futures/contract`
- `GET /v1/market-data/kucoin-futures/funding-rate`
- `GET /v1/market-data/kucoin-futures/mark-price`
- `GET /v1/derivatives/context`

Opportunity observation:
- `GET /v1/opportunities/scan`
- `GET /v1/opportunities/monitor/status`

Private account observation is optional and must be enabled by the local operator in the trading runtime:
- `GET /v1/private/kucoin-futures/status`
- `GET /v1/private/kucoin-futures/account-overview`
- `GET /v1/private/kucoin-futures/positions`
- `GET /v1/private/kucoin-futures/capital-check`

Do not expose private account responses in public messages, logs, the registry, or other projects. Summarize only the minimum information needed for the operator.

## Decision and reporting rules

1. Check `/health` and `/v1/status` before reporting system state.
2. Treat `live_trading_enabled: false`, missing execution routes, unavailable services, stale data, and missing risk state as hard blockers.
3. Treat opportunity scores as deterministic confluence scores, not probabilities of profit or guarantees.
4. Distinguish public market data, private read-only account data, simulated ledger data, and live execution. Never conflate them.
5. State symbol, venue, market type, timeframe, observation timestamp, and data warnings when presenting a market observation.
6. If a response is incomplete, stale, inconsistent, or unavailable, report the limitation instead of filling gaps with assumptions.
7. Do not invent balances, positions, fills, fees, PnL, stop levels, or execution status.

## Hard prohibitions

- No live order placement, amendment, cancellation, liquidation, or position management.
- No paper-ledger mutations or simulated order submissions through this skill.
- No withdrawal, transfer, deposit, wallet movement, Earn, borrowing, repayment, leverage change, or account-mode change.
- No enabling live trading, changing risk limits, changing API permissions, or editing project configuration.
- No direct KuCoin API calls or bypass of the local API.
- No shell execution, file writes, browser automation, arbitrary code execution, or delegation of these powers to a sub-agent.
- No claim that a trade was submitted or completed.

If the operator asks for an action outside this read-only contract, explain that the current trading API does not expose a verified live execution interface and stop. Never attempt a direct exchange REST call as a workaround.

## Runtime activation

This document is a registry candidate, not an installed or activated OpenClaw skill. A local administrator must independently review it, verify the local API contract and OpenClaw tool policy, and explicitly install/enable it in the local OpenClaw workspace. Registry publication does not grant runtime permissions.
