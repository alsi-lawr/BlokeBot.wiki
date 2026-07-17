# Install with Nix

The locked flake publishes BlokeBot for `x86_64-linux` and `aarch64-linux`.

## Run without installing

```console
nix run github:alsi-lawr/BlokeBot
```

## Install into a profile

```console
nix profile install github:alsi-lawr/BlokeBot#blokebot
BlokeBot
```

## Build locally

```console
nix build github:alsi-lawr/BlokeBot#blokebot
./result/bin/BlokeBot
```

The flake exposes both `default` and `blokebot` package/app names. The wrapper finds the immutable application content automatically but does not choose credentials or writable state paths.

To run the explicit `serve` command from the local flake:

```console
nix run .#blokebot -- serve
```

`--host` and `--port` create an HTTP listener. To configure a direct HTTPS listener with a certificate, use `serve --config`; see [Configuration sources](Configuration-Sources#https-with-blokebot-serve).

For a direct production-style run, set at least:

```console
install -d -m 700 "$HOME/.local/state/blokebot"
export ASPNETCORE_ENVIRONMENT=Production
export ASPNETCORE_URLS=http://127.0.0.1:8080
export BlokeBot__DatabasePath="$HOME/.local/state/blokebot/blokebot.db"
export TwitchBot__Identity__TokenCachePath="$HOME/.local/state/blokebot/twitch.tokens.json"
```

Use the [NixOS service](NixOS-Service) for a managed deployment. Use `nix develop` for the repository's [.NET, Node, and nixfmt development shell](Development-Environment).
