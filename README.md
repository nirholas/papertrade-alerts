# papertrade-alerts

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-0a8f5b?style=flat-square)](LICENSE)
[![HyperEVM](https://img.shields.io/badge/HyperEVM-chain_999-0a8f5b?style=flat-square)](https://papertrade.xyz)
[![MCP](https://img.shields.io/badge/MCP-streamable_http-0a8f5b?style=flat-square)](https://papertrade-alerts.ninabrekkerese.workers.dev/docs/mcp)
[![Unofficial](https://img.shields.io/badge/community-unofficial-lightgrey?style=flat-square)](#the-papertrade-toolkit)

[Live app](https://papertrade-alerts.ninabrekkerese.workers.dev) · [Docs](https://papertrade-alerts.ninabrekkerese.workers.dev/docs/) · [Issues](https://github.com/nirholas/papertrade-alerts/issues) · [Discussions](https://github.com/nirholas/papertrade-alerts/discussions) · [Papertrade](https://papertrade.xyz) · [Toolkit](#the-papertrade-toolkit)

papertrade-alerts is an unofficial, self-hostable Cloudflare Worker that watches [Papertrade](https://papertrade.xyz) wallets (a real on-chain 1000x perps exchange on HyperEVM, not paper trading). Know before the liquidation: get a Telegram, Discord or signed-webhook message when a position nears its bust price, opens, closes, is liquidated, when a session key is about to expire, or when staking rewards pile up.

> Unofficial, not affiliated with Papertrade. High leverage can lose your whole margin. Alerts are best effort and can be late or missed.

Runs entirely on Cloudflare: one Worker (API + per-minute cron), D1 for state, and a static management UI served by the same Worker. Free-tier friendly for a handful of wallets (see Limits).

The management UI has wallet cards (own and followed), channel cards with a "Send test" button and status chips, protocol alert switches, a recent-alerts feed with per-channel delivery badges, and a failed-deliveries view.

**About the hosted instance.** The `workers.dev` deployment linked below serves the docs and the MCP server, but its D1 database schema has not been applied, so `/healthz` reports `database: not_ready` and creating a subscription fails with `service_initializing` (2026-12-10). The stateless tools (`list_alert_types`, `preview_wallet_alerts`) do not need storage. To get working alerts today, self-host it with the Deploy steps below.

## Quick start

```bash
npm install
cp .dev.vars.example .dev.vars
npm run dev:site          # builds the UI, applies local D1 migrations, serves on :8796
# trigger a poll by hand (the cron fires every minute on its own in production):
curl localhost:8796/cdn-cgi/handler/scheduled
```

Needs Node `^22.20.0 || >=24.5.0` (the `engines` range). `papertrade-sdk` is not on npm and is installed from GitHub (`github:nirholas/papertrade-sdk`) by `npm install`. Open http://localhost:8796, press "Create my subscription", save the token, add a wallet and a channel, then "Send test".

## MCP server and AI connectors

The Worker hosts a stateless MCP server (Streamable HTTP) at `/mcp`: `https://papertrade-alerts.ninabrekkerese.workers.dev/mcp`. Ten tools: `get_service_status`, `list_alert_types`, `preview_wallet_alerts` (live read of any wallet, no account needed), `validate_destination`, `create_subscription`, `add_destination`, `test_destination`, `create_alert_rule`, `list_alert_rules`, `delete_alert_rule`. No tool signs, sends funds or places orders. Destinations are SSRF-guarded (https only, public hosts only), writes are rate limited per client and secrets are never logged.

```bash
claude mcp add --transport http papertrade-alerts https://papertrade-alerts.ninabrekkerese.workers.dev/mcp
codex mcp add papertrade-alerts --url https://papertrade-alerts.ninabrekkerese.workers.dev/mcp
gemini mcp add --transport http papertrade-alerts https://papertrade-alerts.ninabrekkerese.workers.dev/mcp
```

Cursor, VS Code, Windsurf, Zed, Cline, Goose, Continue, Claude Desktop, claude.ai, ChatGPT and the Claude and OpenAI APIs: see [Connect your AI](docs/connect.md).

Discovery: `/.well-known/mcp/server-card.json`, `/.well-known/agent-card.json`, `/.well-known/api-catalog`, `/openapi.json`, `/llms.txt`, `/llms-full.txt`. Registry metadata: `server.json`.

## Documentation

Markdown sources live in `docs/` and are rendered by `npm run build:docs` (part of `build:site`) to `/docs/` with search, a `.md` twin per page, `llms.txt` and `llms-full.txt`.

## Embedding

`/?embed=1` hides the marketing sections and shows only the product. The home page allows framing by `https://papertrade-os.pages.dev` and other `*.pages.dev` origins. "Open in Papertrade OS" links to `https://papertrade-os.pages.dev/?open=alerts`.

## Features

- Wallet alerts: liquidation distance below X% of the bust price, position opened, closed (net PnL and PAPER minted from the settlement row), liquidated, balance change of at least $X, session key expiring within N days, pending staking rewards above $X.
- Protocol alerts: PAPER mint rate crossing a threshold, a market paused or close-only, a followed leaderboard wallet opening a position.
- Channels: Telegram (bot commands /start /watch /follow /unwatch /list /thresholds), Discord webhook, generic webhook signed with HMAC-SHA256. A channel with a missing secret is disabled with a visible reason.
- Engine: batched polling with bounded concurrency, shared 429 `Retry-After` gate, diff against stored state, edge-triggered thresholds with hysteresis, per-position dedupe keys, 60 alerts/hour per account and 20 sends/minute per channel, up to 6 delivery attempts with exponential backoff (30s doubling to 30 min), dead-letter view with one-click retry.
- All protocol math (bust price, mint rate, pending rewards) comes from [papertrade-sdk](https://github.com/nirholas/papertrade-sdk).

## Ownership: management tokens

There are no passwords and no wallet connection. `POST /api/accounts` returns a one-time token `ptal_...`, sent as `Authorization: Bearer ptal_...`. Only its SHA-256 is stored, so it cannot be recovered: save it in a password manager. Anyone with the token can manage that subscription, nobody can see another account. Telegram: messaging `/start` to the bot creates a chat-owned account and replies with a token once; `/start <code>` links a chat to a web account using a 15 minute code from the UI.

## Why D1 and not KV

Alerts need uniqueness (dedupe keys), fan-out to several channels, ordered history for the UI and transactional state updates (alert + deliveries in one batch). KV is eventually consistent and has no queries or constraints. D1 gives all of that, and the working set is tiny.

## Architecture

```
cron (* * * * *) -> runTick
  lease (120s) -> deliver due retries -> read trading state + prices
  -> protocol diff -> poll due wallets (SSE snapshot, concurrency 3, 50s budget)
  -> diffWallet (pure) -> alerts + deliveries (one D1 batch) -> deliver
UI/API (Hono): accounts, watches, channels, alerts, dead letters, Telegram webhook, read-only Papertrade proxy
```

## Environment

| Name | Required | Purpose |
| --- | --- | --- |
| `TELEGRAM_BOT_TOKEN` | for Telegram | Bot token from @BotFather (`wrangler secret put`) |
| `TELEGRAM_WEBHOOK_SECRET` | for Telegram | Random string, verified on every webhook call |
| `TELEGRAM_BOT_USERNAME` | optional | Enables the t.me deep link |
| `ALLOW_INSECURE_WEBHOOKS` | dev only | Allows http/loopback webhook targets |
| `PAPERTRADE_API_URL`, `EXPLORER_URL`, `MAX_WALLETS_PER_TICK` | optional | In `wrangler.toml` `[vars]` |
| `PUBLIC_ORIGIN` | optional | Canonical origin (for example `https://alerts.example.com`) written into the canonical link, Open Graph, JSON-LD, `robots.txt`, `sitemap.xml`, `security.txt` and `/openapi.json`. Unset, the origin the request arrived on is used, so `workers.dev` and a custom domain both work with no config. |

## Deploy

```bash
npx wrangler d1 create papertrade-alerts      # paste the database_id into wrangler.toml
npx wrangler secret put TELEGRAM_BOT_TOKEN    # optional
npx wrangler secret put TELEGRAM_WEBHOOK_SECRET
npm run deploy:site                           # builds UI, runs remote migrations, wrangler deploy
TELEGRAM_BOT_TOKEN=... TELEGRAM_WEBHOOK_SECRET=... npm run telegram:webhook -- https://<your-worker>.workers.dev
```

## Limits

- The Papertrade live endpoint is rate limited per IP. The engine honors `Retry-After`, never counts a 429 as the wallet's fault and retries on the next tick.
- Cloudflare Workers Free allows 50 subrequests per invocation, enough for roughly a dozen wallets per minute. Use Workers Paid (1000 subrequests) for more and raise `MAX_WALLETS_PER_TICK`.
- Per account: 25 wallets, 6 channels.

## Develop

`npm run typecheck`, `npm test` (diff engine runs on recorded real wallet snapshots in `test/fixtures`), `npm run build:site`.

## The Papertrade toolkit

Ten open-source building blocks for [Papertrade](https://papertrade.xyz), the fully on-chain 1000x perps exchange on Hyperliquid HyperEVM. Use them together or on their own.

| Project | What it does |
|---|---|
| [papertrade-ai](https://github.com/nirholas/papertrade-ai) | MCP server and CLI: trade Papertrade from Claude, ChatGPT, Cursor and any MCP client |
| [papertrade-sdk](https://github.com/nirholas/papertrade-sdk) | Typed API client, live account stream, EIP-712 signing and verified settlement math. |
| [papertrade-terminal](https://github.com/nirholas/papertrade-terminal) | Non-custodial web trading terminal with charts, order ticket, funding and swaps. |
| [papertrade-analytics](https://github.com/nirholas/papertrade-analytics) | DefiLlama-style dashboard and JSON API: TVL, volume, OI, PAPER economics. |
| [papertrade-explorer](https://github.com/nirholas/papertrade-explorer) | Linkable wallet pages, decoded transactions and a live leaderboard. |
| [papertrade-liquidations](https://github.com/nirholas/papertrade-liquidations) | Liquidation map and closest-to-bust feed, recomputed with the verified formula. |
| [papertrade-yield](https://github.com/nirholas/papertrade-yield) | PAPER staking dashboard with realized USDC yield and wallet-signed actions. |
| **papertrade-alerts** (this repo) | Know before the liquidation: Telegram, Discord and webhook alerts. |
| [papertrade-copytrade](https://github.com/nirholas/papertrade-copytrade) | Guard-railed copy-trading CLI. Dry run by default. |
| [papertrade-x402](https://github.com/nirholas/papertrade-x402) | Pay-per-call intelligence API for AI agents, paid in USDC on Solana or Base. |

## FAQ

### Is papertrade-alerts official?

No. It is an unofficial community tool, not affiliated with Papertrade. Alerts are best effort and can be late or missed.

### Can it trade for me or close a position before it is liquidated?

No. It only reads and notifies. It never signs, never holds a private key and never places an order.

### Which alerts can I get, and where do they go?

Wallet alerts (liquidation distance below X% of the bust price, position opened, closed or liquidated, balance change, session key expiring, pending staking rewards) and protocol alerts (PAPER mint rate threshold, a market paused or close-only, a followed leaderboard wallet opening a position). Delivery is to Telegram, a Discord webhook, or a generic webhook signed with HMAC-SHA256.

### How fast are alerts?

A Cloudflare Cron Trigger runs every minute and each wallet is polled when due, so expect roughly a minute plus delivery time. Failed deliveries retry up to 6 times with exponential backoff.

### Why did I not get an alert for a position that already existed?

A new watch is seeded silently. Only changes after the first poll alert. Thresholds are edge-triggered with hysteresis, so you get one alert when a position crosses a threshold, not one per minute.

### Do I need an account, a password or a wallet connection?

No. `POST /api/accounts` returns a one-time management token (`ptal_...`) and only its SHA-256 is stored. If you lose it, it cannot be recovered: create a new subscription and re-add your wallets.

### Can an AI assistant use it?

Yes. The Worker hosts a stateless MCP server at `/mcp` with ten tools. `preview_wallet_alerts` reads any wallet with no account. The tools that write only manage the caller's own destinations and rules, and webhook destinations must pass an SSRF guard (https only, public hosts only).

### What does it cost to run?

It runs on one Cloudflare Worker plus D1. The Workers Free plan allows 50 subrequests per invocation, which is enough for roughly a dozen wallets per minute. Use Workers Paid for more and raise `MAX_WALLETS_PER_TICK`.

### What does `service_initializing` mean?

The deployment's D1 schema has not been applied, or its daily D1 quota is used up. Run `npm run db:migrate:remote`. It recovers on its own after the fix, or at midnight UTC if the quota was the cause.

## Contributing and support

- Found a bug or want a feature? [Open an issue](https://github.com/nirholas/papertrade-alerts/issues/new/choose).
- Questions and show-and-tell: [Discussions](https://github.com/nirholas/papertrade-alerts/discussions).
- Pull requests are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). Security reports go through [SECURITY.md](SECURITY.md).
- If this saved you time, a star helps other Papertrade traders and builders find it.

Built by [three.ws](https://three.ws).

Apache-2.0 licensed. Unofficial, not affiliated with Papertrade. High leverage can lose your whole margin.

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
