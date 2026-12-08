<p align="center">
  <img src="banner.png" alt="Telpora — Localhost, live on the internet." width="100%">
</p>

<p align="center">
  <a href="https://github.com/telpora/telpora/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-c4e58a?style=flat-square&labelColor=101010" alt="License: AGPL-3.0"></a>
  <a href="https://github.com/telpora/telpora"><img src="https://img.shields.io/github/stars/telpora/telpora?style=flat-square&labelColor=101010&color=c4e58a" alt="GitHub stars"></a>
  <img src="https://img.shields.io/badge/Built_with-Rust-c4e58a?style=flat-square&labelColor=101010" alt="Built with Rust">
  <img src="https://img.shields.io/badge/Self--hosted-%240-c4e58a?style=flat-square&labelColor=101010" alt="Self-hosted, $0">
</p>

<p align="center">
  <b>Localhost infrastructure for webhooks, previews, and AI.</b><br>
  Expose HTTP, WebSockets, SSE, and raw TCP over TLS 1.3 from a single Rust binary —
  with a local request inspector, Always-200 offline webhook inbox, and MCP bridge.
</p>

<p align="center">
  Stripe · GitHub · Shopify · Slack · Linear · Cursor · Claude · Docker · Rust
</p>

---

### Get Telpora

**macOS — CLI**

```bash
brew install telpora/tap/telpora
telpora login && telpora http 3000
```

**macOS — Desktop app (Tauri v2)**

```bash
brew install --cask telpora/tap/telpora
```

Apple Silicon & Intel, macOS 13+. Homebrew clears Gatekeeper automatically.

**Self-host the server — Docker**

```bash
docker run -d --name telpora-server --restart unless-stopped \
  -p 80:80 -p 443:443 -v telpora_data:/data \
  -e TELPORA_BASE_DOMAIN=tunnel.yourdomain.com \
  ghcr.io/telpora/server:latest
```

Single Rust binary, embedded SQLite, automatic ACME TLS. Runs on a $4 Linux VPS — no external database.

**Zero-install — OpenSSH**

```bash
ssh -R 80:localhost:3000 ssh.telpora.com
```

No binary needed. Add your SSH key in Telpora Cloud first.

### What you get

|  |  |
| --- | --- |
| **Live Inspector**<br>Every request on `127.0.0.1:4040`. Decode signed webhooks, diff responses, replay with zero cloud body logging. | **Offline Webhook Inbox**<br>Always-200 capture, even when you are offline — then auto-replay. Up to 90-day retention on Cloud. |
| **Breakpoints & Mocks**<br>Pause a request mid-flight, edit it, or answer with a mock. | **Path Routing**<br>One hostname, many targets — `/api/*`, `/ws/*`, and your frontend behind a single clean domain. |
| **MCP & AI**<br>Tunnels, traffic, and inbox for Claude Code, Cursor, and other agents. | **CI Tunnels**<br>Ephemeral tunnels in GitHub Actions: `telpora ci expose 3000 --ttl 30m`. |

### Two ways to run

**Self-hosted — AGPL-3.0 · $0.** Deploy `telpora-server` on your own VPS for full data sovereignty. One public repo: **[telpora/telpora](https://github.com/telpora/telpora)**.

**Telpora Cloud — Free, Pro & Team.** Zero infrastructure to maintain. Global Anycast edge, custom domains with automatic TLS, workspaces, and SAML / OIDC SSO.

---

<p align="center">
  <a href="https://telpora.com">Website</a> ·
  <a href="https://get.telpora.com">Download</a> ·
  <a href="https://app.telpora.com">Cloud</a> ·
  <a href="https://status.telpora.com">Status</a>
</p>
