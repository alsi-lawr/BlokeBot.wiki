# Configuration

This technical section is for the person who runs the BlokeBot server. Most channel owners and moderators do not need these settings.

BlokeBot uses standard ASP.NET Core configuration. Base settings describe the full shape; environment variables and environment-specific files supply deployment values.

## Deep dives

- **[Sources and runtime activation](Configuration-Sources)** - precedence, CLI options, state-path overrides, environment-variable names, and runtime activation.
- **[Core settings](Core-Configuration)** - logging, administrators, cooldowns, and database location.
- **[Configure a Twitch developer application](Twitch-Developer-Application)** - create the application, register BlokeBot callbacks, and retrieve its client ID and secret.
- **[Twitch identity and OAuth](Twitch-Identity-and-OAuth)** - dashboard sign-in, channel connection, bot identities, scopes, and callbacks.
- **[Chat runtime](Chat-Runtime)** - EventSub, IRC, message limits, connection settings, and queue alerts.
- **[Retry and delivery policies](Retry-and-Delivery-Policies)** - reconnect, retry, lifetime, and retention controls.

## Environment-variable form

Replace each `:` in a configuration path with `__`:

```text
TwitchBot:Identity:ClientId
TwitchBot__Identity__ClientId
```

Keep client secrets out of Nix expressions, command history, images, and tracked settings. Custom-bot encryption has no operator settings; its keys are managed automatically in private persistent [application state](State-and-Secrets).
