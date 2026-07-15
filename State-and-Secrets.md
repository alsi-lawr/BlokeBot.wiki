# State and secrets

BlokeBot stores application state in SQLite and bot OAuth tokens in a separate cache file. Both belong on durable private storage.

## What to persist

- The SQLite database contains hosted channels, feature configuration, game and points state, delivery state, and operational records.
- The token cache contains Twitch OAuth material needed by the bot runtime.

Back up the database and token cache together when possible. Restrict both to the account running BlokeBot and test restoration before relying on a backup procedure.

## Docker

Mount `/data` through a named volume or writable bind mount:

```console
docker run --volume blokebot-data:/data ...
```

The image runs as its non-root `app` user. A bind-mounted host directory must therefore be writable by that user.

## NixOS

The module creates `/var/lib/blokebot` with mode `0700` and runs the service as the dedicated `blokebot` user. Its systemd unit uses `UMask=0077`.

`services.blokebot.environment` is appropriate only for non-secret values because Nix configuration is world-readable in the store. Put credentials in `services.blokebot.environmentFile`, for example:

```dotenv
TwitchBot__Identity__ClientSecret=private-client-secret
```

The file must remain outside the Nix store and be readable by the service user.

## Secret boundaries

Treat these as sensitive:

- Twitch client secret;
- OAuth token cache;
- production settings files containing credentials;
- database backups containing channel or viewer state.

Do not commit them, bake them into images, place them in Nix expressions, or paste them into diagnostics.
