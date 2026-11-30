# Maxim Games Discord Server Organization

MGDS is a group of projects that will be useful for the Maxim Games Discord server and other Discord servers that will use them.

## Repositories

- [`mgdsc`](https://github.com/mgds-org/mgdsc) — the core service. It exposes Minecraft server status, map metadata, and map downloads through an HTTP API.
- [`mgds_role_chooser`](https://github.com/mgds-org/mgds_role_chooser) — a Discord bot that lets members add or remove game roles using buttons.

## Planned projects

- `mgdsw` — the website for browsing Minecraft maps and checking server status.
- A Discord bot that shows Minecraft server status in a channel.

`mgdsc` checks the Minecraft servers. The website and the status bot read the results from the same API instead of checking the servers themselves.
