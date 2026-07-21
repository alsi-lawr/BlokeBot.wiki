# Server owner guide

This section is for the person who installs and maintains a BlokeBot server. Channel owners and moderators can use the [User guide](User-Guide) instead.

The separate [BlokeBot.Site help site](https://github.com/alsi-lawr/BlokeBot/tree/master/src/BlokeBot.Site) gives an approachable overview at `/server-owners`. The wiki keeps the technical detail.

## Set up a server

1. Choose and start an [installation](Installation).
2. [Configure a Twitch developer application](Twitch-Developer-Application) and register its public callbacks.
3. Publish the dashboard through [HTTPS and a reverse proxy](HTTPS-and-Reverse-Proxy).
4. Keep the [application state private and backed up](State-and-Secrets).
5. Open the dashboard and [connect the bot](Connect-the-Bot).

Custom-bot encryption needs no server-owner configuration. BlokeBot creates and manages its Data Protection keys in private persistent application state.

## Technical reference

- [Docker](Install-with-Docker)
- [Nix](Install-with-Nix)
- [NixOS service](NixOS-Service)
- [Run from source](Run-from-Source)
- [Configuration](Configuration)
- [Configure a Twitch developer application](Twitch-Developer-Application)
- [Operations](Operations)
- [Project status](Project-Status)
