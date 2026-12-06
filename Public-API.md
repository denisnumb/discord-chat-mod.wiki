The public API lets other Minecraft mods send messages through the Discord bot configured in Discord & Chat Images. Configure it on the server in **config/discord_chat_mod-common.toml**.

> [!TIP]
> If you are adding an integration to your own mod, see [Public API for developers](https://github.com/denisnumb/discord-chat-mod/wiki/Public-API-for-developers).

# API settings

~~~toml
[api]
    enabled = true
    disabledMods = []
    maxMessagesPerMinutePerMod = 30
    allowEveryoneMentions = false
    logApiMessages = false
~~~

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | Allows other mods to send messages through the API. Turning it off blocks API sends. The regular chat bridge and account linking are configured separately. |
| `disabledMods` | `[]` | Mod IDs whose API sends are blocked, for example `["examplemod"]`. IDs are matched case-insensitively. Use the mod ID from its metadata. |
| `maxMessagesPerMinutePerMod` | `30` | API send limit for each mod in a rolling 60-second window, shared across channels and Discord servers. One send can fan out to several destinations. Set to `0` for no limit. Supported range is 0–10,000. |
| `allowEveryoneMentions` | `false` | Lets API messages notify `@everyone` or `@here` when the sending mod explicitly enables that mention type. Discord's own permissions still apply. API messages have notifications disabled by default. |
| `logApiMessages` | `false` | Logs the sending mod ID, channel key, and delivery result for each API send request. Useful while diagnosing routing or limits. |

# Route messages from a mod to Discord

When a mod registers a custom channel, its key is added to `[guilds.modChannels]` for each configured Discord server. A key combines the mod ID and its channel name, for example `examplemod:moderation`.

1. Install the integration on the Minecraft server and start it once so it can register its channel.
2. In Discord, copy the target channel ID. The bot needs access to the channel and permission to send the content the integration uses.
3. Edit the existing `[guilds.modChannels]` table under the matching `[[guilds]]` entry. Restart the server or run `/reload_discord_chat_mod_config` to apply the change.

~~~toml
[guilds.modChannels]
    "examplemod:moderation" = "123456789012345678"
    "examplemod:announcements" = ""
    "examplemod:debug" = "-1"
~~~

| Value | Effect in this Discord server |
| --- | --- |
| Channel ID as a string | Send to that channel. An invalid or inaccessible channel does not fall back to the public channel. |
| `""` or an omitted key | Use the registered fallback. The mod can choose the guild's default channel or disable the route until a channel is configured. |
| `"-1"` | Disable this route in this Discord server. |

Built-in API routes use the guild's default channel, server logs channel, or the appropriate [channel override](https://github.com/denisnumb/discord-chat-mod/wiki/Discord-server-configuration#channel-overrides). The guild's `duplicateMessages` setting does not copy custom mod routes to the default channel.

## Check why a message did not arrive

- For `BLOCKED_BY_ADMIN`, check `enabled` and `disabledMods`.
- For `RATE_LIMITED`, check the per-mod limit and whether several features share the same sender mod ID.
- For `CHANNEL_DISABLED`, check `"-1"` and the fallback for an empty channel ID.
- For `NOT_CONNECTED` or `NO_GUILDS`, check the Discord connection and configured guilds.
- For `FAILED` or `PARTIALLY_SENT`, enable `logApiMessages` temporarily and inspect the per-destination errors. Check whether each channel exists and whether the bot can post there.
