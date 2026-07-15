# Commands and announcements

BlokeBot supports built-in channel tools and configurable custom commands.

## Custom commands

A custom command can define:

- reusable response text;
- aliases;
- moderator-only access;
- per-command cooldowns;
- counters and template values;
- automatic announcement delivery.

Aliases remain scoped to the owning channel and resolve through the same command policy as their canonical command.

## Announcements

Commands can be scheduled as announcements. The scheduler uses the configured tick interval, respects command state, and records delivery outcomes through the shared public-chat delivery path.

## Delivery

Public responses enter BlokeBot's durable delivery pipeline. Retry, expiry, and retention are controlled through [Retry and delivery policies](Retry-and-Delivery-Policies); operational outcomes are described in [Runtime health and delivery](Runtime-Health-and-Delivery).
