![MGDS — Maxim Games Discord Server](mgds_logo_long.png#gh-light-mode-only)
![MGDS — Maxim Games Discord Server](mgds_logo_long_black.png#gh-dark-mode-only)

# Maxim Games Discord Server Organization

MGDS is a group of projects that will be useful for the Maxim Games Discord server and other Discord servers that will use them.

## Naming

MGDS project repositories follow the pattern `mgds<type>[_<purpose>]`. The `mgds` prefix marks the repository as part of MGDS, and the next letter identifies the component type:

- `c` — core services, such as `mgdsc`.
- `w` — web applications, such as `mgdsw`.
- `b` — Discord bots, such as `mgdsb_role_chooser` and `mgdsb_minecraft_status`.
- `l` — Crates/Libraries, such as `mgdsl_discord_roles`.

The main core and web repositories use the short names `mgdsc` and `mgdsw`. More specific components add a suffix that describes what they do.

## Repositories

- [`mgdsc`](https://github.com/mgds-org/mgdsc) — the core service. It exposes Minecraft server status, map metadata, and map downloads through an HTTP API.
- [`mgdsb_role_chooser`](https://github.com/mgds-org/mgdsb_role_chooser) — a Discord bot that lets members add or remove game roles using buttons.
- [`mgdsb_minecraft_status`](https://github.com/mgds-org/mgdsb_minecraft_status) A Discord bot for the Maxim Games Discord Server, intended to display Minecraft server status in a Discord channel.

## Hugging Face

[MGDS on Hugging Face](https://huggingface.co/mgds-org) is where we plan to publish lightweight AI models and related tools. The goal is to let MGDS and other communities run these models on their own hardware without relying on cloud APIs. One potential use is automatically tagging community guides.

## Planned projects

- `mgdsw` — the website for browsing Minecraft maps and checking server status.

`mgdsc` checks the Minecraft servers. The website and the status bot read the results from the same API instead of checking the servers themselves.
