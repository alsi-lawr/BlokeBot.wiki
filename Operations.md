# Operations

This technical section is for the person who maintains the BlokeBot server. Everyday dashboard problems are covered in [Help and troubleshooting](Help-and-Troubleshooting).

BlokeBot keeps its operational state local and surfaces runtime problems through readiness and alert views.

## Deep dives

- **[State and secrets](State-and-Secrets)** - database, token cache, permissions, persistence, and backups.
- **[NixOS service](NixOS-Service)** - module options, systemd behavior, firewall, and hardening.
- **[Runtime health and delivery](Runtime-Health-and-Delivery)** - readiness, alerts, reconnects, and durable public-chat outcomes.

Installation-specific paths are summarized below.

| Context | SQLite database | OAuth token cache |
|---|---|---|
| Source/default | `blokebot.db` | `blokebot.tokens.json` |
| Docker | `/data/blokebot.db` | `/data/twitch.tokens.json` |
| NixOS | `/var/lib/blokebot/blokebot.db` | `/var/lib/blokebot/twitch.tokens.json` |
