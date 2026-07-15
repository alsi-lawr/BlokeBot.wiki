# Hosted channels and access

A BlokeBot installation can manage multiple Twitch channels from one dashboard.

## Channel lifecycle

Administrators can add, remove, and select hosted channels. Each channel has its own enabled feature set and runtime state, so commands, guessing, points, and other tools can be introduced independently.

## Roles

- **Bot administrators** control installation-wide administration.
- **Channel operators and trusted moderators** receive channel-scoped access according to configured policy.
- **Channel creation access** controls who may add new hosted channels.

Dashboard users authenticate with Twitch. Authorization decisions remain server-side and channel-scoped.

## Bot authorization

The host bot uses the installation's Twitch identity. Hosted channels authorize the permissions they need against that application and may optionally connect a custom bot account for supported behavior.

The dashboard reports readiness and authorization state rather than pretending unavailable Twitch capabilities are active. OAuth settings are documented in [Twitch identity and OAuth](Twitch-Identity-and-OAuth).
