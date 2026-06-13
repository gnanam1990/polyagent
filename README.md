# PolyAgent

> A Polymarket copy-trading signal service: subscribe to target wallets and receive enriched, real-time on-chain fills over an authenticated HTTP API.

[![CI](https://github.com/gnanam1990/polyagent/actions/workflows/ci.yml/badge.svg)](https://github.com/gnanam1990/polyagent/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)

## Overview

PolyAgent lets a subscriber track one or more "whale" wallets that trade on Polymarket and follow their activity in near real time. Instead of depending on a centralised Polymarket trades API, it reads `OrderFilled` events directly from Polygon, decodes them, enriches each fill with market metadata from Polymarket's `gamma-api`, and serves the result over an HTTP API. Access is gated by a budget-scoped session verified through Kite Agent Passport. It is aimed at developers building copy-trading or signal tooling on top of prediction-market data.

## Features

- Wallet subscriptions: register, list, and soft-delete the target wallets you want to follow, scoped to your session.
- On-chain fill ingestion: reads V2 `OrderFilled` events for both the CTF and NegRisk exchanges directly from Polygon via `eth_getLogs`, with a hand-rolled ABI decoder (no `web3.py` dependency).
- RPC failover: queries a prioritised list of public Polygon RPC endpoints and falls over on error.
- Market enrichment: looks up market question, outcome, current price, volume, end date, and slug per fill from Polymarket's `gamma-api`, with an in-memory cache.
- Session-based auth: every gated request is verified against Kite Agent Passport via the `kpass` CLI; requests are also checked for active status and remaining budget.
- Request tracing: each response carries an `X-Request-ID` header (reflected if supplied, otherwise generated) and every log line is tagged with the same id (logfmt output).

## Tech stack

- Python 3.11+
- FastAPI / Starlette (HTTP framework and middleware)
- Uvicorn (ASGI server)
- Pydantic v2 (request/response models and validation)
- httpx (async HTTP client for RPC and `gamma-api`)
- aiosqlite (async SQLite, WAL mode)
- eth-utils / eth-hash (keccak hashing for event topic derivation)
- Ruff (lint) and pytest / pytest-asyncio (tests)

## Architecture

A single FastAPI application composed of focused modules:

- `polyagent/main.py` — FastAPI app, routes, request/response models, and the auth dependency.
- `polyagent/passport.py` — session client that shells out to the `kpass` CLI and parses its JSON output into a typed `SessionInfo` (status, budget, expiry).
- `polyagent/polygon.py` — async Polygon RPC client with failover and the V2 `OrderFilled` log decoder.
- `polyagent/polymarket.py` — `gamma-api` client that enriches fills with market metadata.
- `polyagent/db.py` — async SQLite connection helpers and the `subscriptions` schema.
- `polyagent/logging_setup.py` — logfmt formatter and the request-id middleware.

Request flow: a subscriber sends the `X-Kite-Session` header; the auth dependency verifies the session via `kpass`; subscriptions are stored in SQLite; `/signals/recent` fetches on-chain fills for a subscribed wallet from Polygon and enriches them via `gamma-api` before returning them.

## Getting started

### Prerequisites

- Python 3.11 or newer.
- The `kpass` CLI installed and on `PATH` for any auth-gated endpoint. The `/health` endpoint works without it. See the Kite Agent Passport documentation for installation.

### Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Configuration

The service reads the following environment variables:

| Variable              | Default          | Purpose                                            |
| --------------------- | ---------------- | -------------------------------------------------- |
| `POLYAGENT_DB_PATH`   | `./polyagent.db` | Path to the SQLite database file.                  |
| `POLYAGENT_LOG_LEVEL` | `INFO`           | Log level (standard Python logging level names).   |

The Docker Compose file additionally references `KPASS_BIN` and `KPASS_CONFIG_DIR` (both optional) to mount a host `kpass` binary and its config into the container; see `docker-compose.yml` for details.

### Running

Locally:

```bash
uvicorn polyagent.main:app --reload
```

With Docker:

```bash
docker compose up --build
```

The service listens on port `8000`.

## Usage

All endpoints except `/health` require an `X-Kite-Session` header containing a valid Kite Agent Passport session ID. The session must be active and have remaining budget.

| Method | Path                  | Description                                             |
| ------ | --------------------- | ------------------------------------------------------ |
| GET    | `/health`             | Liveness probe. No auth.                               |
| POST   | `/subscribe`          | Register a target wallet to follow.                    |
| GET    | `/subscriptions`      | List active subscriptions for the calling session.     |
| DELETE | `/subscriptions/{id}` | Soft-delete a subscription owned by this session.      |
| GET    | `/signals/recent`     | Recent enriched on-chain fills for a subscribed wallet.|

`/signals/recent` accepts `wallet` (required, a `0x`-prefixed 40-char address), `limit` (1–50, default 10) and `lookback_blocks` (100–100000, default 10000). The caller must hold an active subscription to `wallet`.

Example:

```bash
# Health check (no auth)
curl http://localhost:8000/health

# Subscribe to a wallet
curl -X POST http://localhost:8000/subscribe \
  -H "X-Kite-Session: <session-id>" \
  -H "Content-Type: application/json" \
  -d '{"target_wallet": "0x0000000000000000000000000000000000000000"}'

# Fetch recent fills for a subscribed wallet
curl "http://localhost:8000/signals/recent?wallet=0x0000000000000000000000000000000000000000&limit=10" \
  -H "X-Kite-Session: <session-id>"
```

## Testing

```bash
pip install -r requirements-dev.txt
pytest
ruff check .
```

The test suite covers auth gating, subscription lifecycle, the on-chain `OrderFilled` decoder, the health endpoint, and the signals flow. Tests stub out the `kpass` CLI, Polygon RPC, and `gamma-api`, so no network or subprocess calls are made. CI runs lint and tests against Python 3.11 and 3.13.

## Project structure

```
polyagent/
  main.py            FastAPI app, routes, auth dependency
  passport.py        Kite Agent Passport client (kpass subprocess)
  polygon.py         Polygon RPC client + OrderFilled decoder
  polymarket.py      gamma-api market enrichment
  db.py              aiosqlite connection + schema
  logging_setup.py   logfmt formatter + request-id middleware
tests/               pytest suite (network/subprocess stubbed)
Dockerfile           production image
docker-compose.yml   local container setup
```

Additional background on non-obvious decisions (the `kpass` subprocess approach, the bespoke V2 decoder, RPC endpoint choices) lives in [`CONTEXT.md`](./CONTEXT.md).

## Status

Early-stage (version `0.0.6`). The subscription and on-chain signal flow is implemented and covered by tests. Settlement (on-chain transfers / payouts) is not implemented. Other planned items include WebSocket push for subscriber streams, per-wallet PnL aggregation, and a Postgres migration for multi-tenant load. The auth-gated endpoints depend on an external `kpass` CLI being installed and reachable.

## License

No license specified.
