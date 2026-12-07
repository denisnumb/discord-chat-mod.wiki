Account linking connects a Minecraft account to a Discord account. The same link applies across all Discord servers configured in `[[guilds]]`. Each Discord server can have its own linked role, nickname template, and role mappings.

> [!TIP]
> Read more about configuration settings for an individual Discord server in [Discord server configuration#AccountLinking](https://github.com/denisnumb/discord-chat-mod/wiki/Discord-server-configuration#account-linking). 
> 
> A basic link works with account linking enabled and a configured Discord server.

# Enable account linking

Edit the existing `[accountLinking]` section of **config/discord_chat_mod-common.toml**.

~~~toml
[accountLinking]
    enabled = true
    linkCodeTtlSeconds = 300
    maxMinecraftAccountsPerDiscordUser = 1
    whitelistLinkedPlayers = false
    unlinkOnGuildLeave = true
    roleSyncDirection = "DISCORD_TO_MINECRAFT"
~~~

The example enables linking and keeps the remaining options at their defaults.

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `false` | Enables Minecraft ↔ Discord account linking. |
| `linkCodeTtlSeconds` | `300` | Lifetime of a one-time link code, in seconds. Supported range is 60–3600. |
| `maxMinecraftAccountsPerDiscordUser` | `1` | Maximum Minecraft accounts one Discord user can link. Supported range is 1–10. |
| `whitelistLinkedPlayers` | `false` | Adds players to the Minecraft whitelist when they link and removes them when they unlink. Enable the Minecraft whitelist separately with `/whitelist on`. |
| `unlinkOnGuildLeave` | `true` | Removes links when the Discord user belongs to none of the configured Discord servers. The mod also checks for departures that happened while the bot was offline when it reconnects. |
| `roleSyncDirection` | `"DISCORD_TO_MINECRAFT"` | Selects the source of roles and groups during [full synchronization](#role-synchronization). |

# Link and unlink an account

1. In Minecraft, run `/discord link` to get a one-time code.
2. In a configured Discord server, use `/link` and enter the code in its **code** option.
3. In Minecraft, run `/discord status` to check the link.

Use `/discord unlink` in Minecraft or `/unlink` in Discord to remove a link. If you have several linked Minecraft accounts, use the Discord command's **nickname** option to choose one. Minecraft operators can inspect or remove a player's link with `/discord admin info <player>` and `/discord admin unlink <player>`.

Discord registers `/link` and `/unlink` for account linking even when the guild's regular slash commands are disabled.

<img width="1000" height="127" alt="image" src="https://github.com/user-attachments/assets/ee2b70fe-9efd-47c3-adfe-c8e539135d4d" />

<img width="400" height="106" alt="image" src="https://github.com/user-attachments/assets/6d36c0cc-4600-4ae8-a024-50ff9a69b8d1" />


## Require a link to join a whitelisted server

Enable `whitelistLinkedPlayers` and the Minecraft whitelist. On a dedicated server, a player who is neither linked nor whitelisted receives a link code on the disconnect screen. They can redeem it from Discord and then reconnect. Players you allow manually with `/whitelist add <player>` can join without linking. A linked player removed manually from the whitelist receives the standard whitelist rejection.

# Role synchronization

Role synchronization needs LuckPerms or FTB Ranks. The root `permissionsProvider` setting chooses the provider. `"auto"` prefers LuckPerms when installed, then FTB Ranks. For FTB Ranks, use IDs of ranks that are directly assigned to players. Conditional ranks do not count as memberships for this feature.

Set `roleSyncMapping` separately in each participating Discord server. While the bot is connected, role and group changes propagate in both directions across a user's linked Minecraft accounts and mapped Discord servers.

| Direction | Source during full synchronization | When a Minecraft account is unlinked |
| --- | --- | --- |
| `DISCORD_TO_MINECRAFT` | A mapped role in any participating Discord server supplies the corresponding group. | Mapped groups are removed from the unlinked Minecraft account. |
| `MINECRAFT_TO_DISCORD` | A group on any linked Minecraft account supplies the corresponding Discord role. | Discord roles are reconciled against the remaining linked accounts. |

The primary side matters during reconciliation, for example when Discord reconnects, a player joins, or a member joins or leaves a configured Discord server. A new link initially merges the mapped groups and roles from both sides. A Discord server without mappings is outside role synchronization.

> [!WARNING]
> Anyone who can assign a mapped Discord role or edit a mapped Minecraft group may grant the corresponding privilege across linked accounts and Discord servers. Map only roles and groups you intend to share.
