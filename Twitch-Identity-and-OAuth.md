# Twitch identity and OAuth

BlokeBot uses one Twitch application identity for dashboard sign-in, the host bot, and hosted-channel authorization.

If you have not created that application yet, start with [Configure a Twitch developer application](Twitch-Developer-Application).

## Bot identity

| Setting | Shipped value | Notes |
|---|---|---|
| `TwitchBot:Identity:BotUsername` | Empty | Required when the runtime is active; normalized as a Twitch login |
| `TwitchBot:Identity:ClientId` | Empty | Required when active; not itself secret |
| `TwitchBot:Identity:ClientSecret` | Empty | Required when active; keep secret |
| `TwitchBot:Identity:RedirectUri` | `https://localhost:7107/oauth/callback` | Absolute callback URI registered with Twitch |
| `TwitchBot:Identity:TokenCachePath` | `blokebot.tokens.json` | Put on durable private storage |

Environment form:

```dotenv
TwitchBot__Identity__BotUsername=my-bot
TwitchBot__Identity__ClientId=public-client-id
TwitchBot__Identity__ClientSecret=private-client-secret
TwitchBot__Identity__RedirectUri=https://bot.example.com/oauth/callback
TwitchBot__Identity__TokenCachePath=/srv/blokebot/twitch.tokens.json
```

## Identity scopes

The shipped identity scopes are:

```text
user:read:chat
user:write:chat
user:bot
moderator:read:followers
user:read:moderated_channels
```

Scopes are normalized, sorted, and deduplicated. Scope tokens may contain ASCII letters, digits, `_`, and `:`; empty segments and doubled colons are rejected.

## Dashboard authentication

`TwitchWebAuth` contains only the web-specific callback and cookie settings:

| Setting | Default |
|---|---|
| `TwitchWebAuth:CallbackPath` | `/auth/twitch/callback` |
| `TwitchWebAuth:CookieName` | `BlokeBot.Auth` |

Dashboard OAuth reuses `TwitchBot:Identity:ClientId` and `ClientSecret`; there is no second application secret.

## Hosted-channel authorization

Hosted channels request their own authorization against the same Twitch application. The shipped channel scope is:

```text
TwitchBot:ChannelAuthorization:Scopes:0 = channel:bot
```

A channel may also authorize a custom bot account where feature behavior requires it. Keep every resulting token cache private.
