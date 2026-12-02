# OpenClaw trading-skill integration

## Purpose

This contract describes how OpenClaw may observe the existing local `TRADING-AI-UNIVERSE` service through the candidate skill at `skills/trading-universe-openclaw/SKILL.md`. It does not move the trading engine into this registry and does not create another controller.

## Authority model

- OpenClaw remains the only central controller for the local integration.
- `TRADING-AI-UNIVERSE` remains the owner of market-data adapters, opportunity analysis, risk evaluation, and its own runtime state.
- The registry is a read-only source of reviewed skill metadata and artifacts.
- DeepSeek or any future worker is subordinate to OpenClaw and receives no exchange credentials or authority to change risk policy.

## Runtime boundary

The only documented API origin is `http://127.0.0.1:8000`. The candidate skill permits HTTP GET requests only. It must not bind or expose the API to a LAN, public interface, reverse proxy, or tunnel.

Permitted route groups and the private-account opt-in requirement are defined in `openclaw.contract.json`. All order mutation, paper-ledger mutation, risk-policy mutation, shell execution, arbitrary code execution, and direct KuCoin REST calls are denied.

## Current implementation facts

The local trading API currently documents:
- Public KuCoin Spot market-data routes.
- Public KuCoin Futures market-data routes.
- A read-only opportunity scan.
- Optional signed, read-only KuCoin Futures account and position reads.
- No live order submission route.

The API status response reports the execution engine as backtest-only and live trading as disabled. Therefore this candidate skill is intentionally observation-only. It must never claim that a real or simulated order was submitted.

## Activation procedure

1. Fetch only an approved catalog record from the registry.
2. Verify its immutable source revision and SHA-256 digest.
3. Review the skill content locally and validate every referenced route against the running API's OpenAPI document.
4. Confirm the OpenClaw gateway is loopback-only and authenticated.
5. Confirm the local OpenClaw tool policy allows only the intended local GET requests.
6. Install and enable the skill manually in the local OpenClaw workspace.
7. Test only health and read-only market-data calls. Do not send test orders.

A registry record in `discovered` or `under_review` state is not installable under the consumer contract. Publishing this file does not itself activate anything.

## Credential and financial safety

KuCoin credentials remain inside the local trading runtime. Never put keys, tokens, balances, private account responses, local environment files, or logs into this repository. Withdrawals, transfers, deposits, wallet movement, Earn, borrowing, repayment, leverage changes, account-mode changes, and all order mutations remain prohibited by this skill.

If the operator requests live order execution, stop and report that a verified live execution API is not present in the inspected local implementation. Do not bypass the local API by calling KuCoin directly.
