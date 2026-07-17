# Configuration

This technical section is for the person who runs the BlokeBot server. Most channel owners and moderators do not need these settings.

BlokeBot uses standard ASP.NET Core configuration. Base settings describe the full shape; environment variables and environment-specific files supply deployment values.

## Deep dives

- **[Sources and runtime activation](Configuration-Sources)** - precedence, environment-variable names, and when the Twitch runtime starts.
- **[Core settings](Core-Configuration)** - logging, administrators, cooldowns, scheduling, and database path.
- **[Configure a Twitch developer application](Twitch-Developer-Application)** - create the application, register BlokeBot callbacks, and retrieve its client ID and secret.
- **[Twitch identity and OAuth](Twitch-Identity-and-OAuth)** - dashboard sign-in, bot identity, scopes, redirects, and secrets.
- **[Chat runtime](Chat-Runtime)** - EventSub, IRC, message limits, connection settings, and queue alerts.
- **[Retry and delivery policies](Retry-and-Delivery-Policies)** - reconnect, retry, lifetime, and retention controls.

## Environment-variable form

Replace each `:` in a configuration path with `__`:

```text
TwitchBot:Identity:ClientId
TwitchBot__Identity__ClientId
```

Keep secrets out of Nix expressions, command history, images, and tracked settings. See [State and secrets](State-and-Secrets).
