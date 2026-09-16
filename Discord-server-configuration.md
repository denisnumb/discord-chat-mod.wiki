In the mod configuration, you can **connect multiple Discord servers** and set up channels on each server for specific message categories, such as:

- Pinned status message
- Player deaths
- Player achievements
- Server start/stop messages
- Player join/left messages
- Chat messages
- Screenshots sent from Minecraft
- Messages sent with the command `/tellraw @a`
- Messages sent with the command `/say`
- Messages sent with the command `/me`
- Messages about commands executed by players

# Channel Overrides

Each server must have a `guilds.channelOverrides` block defined.

In the `guilds.channelOverrides` section, you can specify a separate channel for each of the message categories described above, or completely disable a specific category.

- If you want messages of a certain category to be routed to a specific channel, specify the channel ID as the value of the corresponding category parameter.

- To disable a specific message category, specify `-1` as the value of the corresponding category parameter.

- If you set the `duplicateMessages` parameter to `true`, messages will continue to be sent to the main channel (with `defaultChannelId`), but will also be sent to the specified additional channels for individual categories.

> [!NOTE]
> If you want to disable the pinned status message, **you don't need to specify `-1` in the `pinnedStatusMessageChannelId`** parameter. Instead, set the `enablePinnedStatusMessage` parameter to `false`.

Below is an example configuration that will only send messages about player deaths and achievements to Discord.

```toml
[[guilds]]
	# The [[guilds]] section is used to define the main and additional channels within a specific discord guild.
	# You can copy this section entirely and define another discord guild in the configuration.
	# In the guildId field you must specify the identifier of the discord guild to which all the channels listed below belong.
	guildId = "11112222333344445555"
	# Discord channel ID for messaging with MineCraft
	# [!] Make sure the bot has access to the channel and all the permissions listed above.
	defaultChannelId = "66667777888899990000"
	# Discord channel ID for logs from Minecraft Server console
	# Leave blank if you don't want to send server logs to this guild.
	serverLogsChannelId = ""
	# Create a pinned message with the current server status and player list
	enablePinnedStatusMessage = false
	# If true, slash commands will be enabled for this guild (/list, /uptime, /tps, /cmd)
	enableSlashCommands = true

	[guilds.channelOverrides]
		# If true, messages will still be sent to the main channel, but will also be duplicated to the specified channels.
		duplicateMessages = false
		# Overrides the default channel for pinned server status message. If empty, uses defaultChannelId.
		pinnedStatusMessageChannelId = ""
		# Overrides the default channel for player death messages. If empty, uses defaultChannelId.
		# Specify "-1" to disable sending death messages to Discord
		deathsChannelId = ""
		# Overrides the default channel for player advancement messages. If empty, uses defaultChannelId.
		# Specify "-1" to disable sending player advancement messages to Discord
		advancementsChannelId = ""
		# Overrides the default channel for server started/closed messages. If empty, uses defaultChannelId.
		# Specify "-1" to disable sending server started/closed messages to Discord
		serverStartStopChannelId = "-1"
		# Overrides the default channel for player join/leave messages. If empty, uses defaultChannelId.
		# Specify "-1" to disable sending player join/leave messages to Discord
		playerJoinLeaveChannelId = "-1"
		# Overrides the default channel for messages from players in Minecraft chat. If empty, uses defaultChannelId.
		# Specify "-1" to disable sending messages from Minecraft players chat to Discord
		playerChatMessagesChannelId = "-1"
		# Overrides the default channel for screenshots sent from Minecraft. If empty, uses defaultChannelId.
		# Specify "-1" to disable sending screenshots from Minecraft to Discord
		screenshotsChannelId = "-1"
		# Overrides the default channel for messages sent using /tellraw @a command. If empty, uses defaultChannelId.
		# Specify "-1" to disable sending messages sent using /tellraw @a command to Discord
		tellrawChannelId = "-1"
		# Overrides the default channel for messages sent using /say command. If empty, uses defaultChannelId.
		# Specify "-1" to disable sending messages send using /say command to Discord
		sayChannelId = "-1"
		# Overrides the default channel for messages sent using /me command. If empty, uses defaultChannelId.
		# Specify "-1" to disable sending messages send using /me command to Discord
		meChannelId = "-1"
		# Overrides the default channel for logged player commands. If empty, uses defaultChannelId.
		# Specify "-1" to disable sending command log messages to Discord
		commandLogChannelId = "-1"
```

> [!NOTE]
> For sending information about the commands executed by players to work, it is necessary to enable the `commandLogEnabled` parameter in the `[logsConfig]` configuration section.
>
> The `commandLogChannelId` parameter is actually needed to disable or override the channel for logging commands on a specific server.

# Slash commands

Each server configuration also has a block for setting up slash commands permissions for that discord server.

By default, the `enableSlashCommands` parameter is enabled and allows the following commands to be used on the specified discord server:

- `/list` — Current number and list of players on the server. In fact, the command displays the contents of the pinned message and can be useful when the pinned message is disabled.
- `/uptime` — Shows the server uptime since the last start
- `/tps` — Shows server TPS (number of ticks per second)
- `/cmd` — Allows user to execute any in-game Minecraft server command. Requires permission settings.
- `/allowed_commands` — Displays a list of commands available to the user to execute via `/cmd`

## Slash command permissions

Permissions for the `/cmd` command are configured in the `guilds.slashCommandPermissions` section of each server's configuration block. 

This section controls **which in-game commands a Discord user is allowed to execute** via `/cmd`, based on their Discord roles.

### How permissions work

- Permissions are defined as `allow` and `deny` lists of Minecraft command names (e.g. `"ban"`, `"kick"`, `"gamemode"`).
- `["*"]` can be used in `allow` to allow all commands. It's commonly combined with `deny` to exclude specific commands from an otherwise full access list.
- **Deny always takes priority over allow.** If a command appears in both lists for the same role, it will be denied.
- Commands not listed in either `allow` or `deny` are **denied by default**.
- Permissions can be set for:
  - **Users with no configured roles** — using the top-level `allow`/`deny` fields directly under `[guilds.slashCommandPermissions]`.
  - **Specific roles** — by adding a subsection named after the role (name or ID).
  - **All users on the server, regardless of role** — by adding a subsection named after the Discord server (guild) ID. This acts as a baseline permission set.

### Permission modes

The `mode` parameter determines how permissions are resolved when a user has multiple roles with configured permissions:

- **`merge`** (default) — Roles are evaluated in order of Discord role priority (hierarchy). For each requested command, the highest-priority role that explicitly allows or denies it determines the result. If none of the user's roles mention the command, it is denied. This mode allows combining a broad baseline (e.g. via the guild-ID section) with narrower overrides on top.
- **`top-role`** — Only the user's single highest-priority Discord role is considered. Permissions from all other roles the user has are ignored entirely, even if a lower-priority role would have allowed a command that the top role doesn't mention.

> [!NOTE]
> Role priority is determined by the position of the role in the Discord server's role hierarchy (higher in the list = higher priority), not by the order roles are listed in the configuration file.

### Examples

#### Example 1: Global baseline + role-specific extension (merge mode)

This example allows everyone to use safe, informational commands, while giving moderators additional access to `kick` and `mute`.

```toml
[guilds.slashCommandPermissions]
    mode = "merge"
    allow = []
    deny = []

    # Baseline for all users on this server, regardless of role
    [guilds.slashCommandPermissions.123456789012345678] # Discord server (guild) ID
        allow = ["list", "seed", "weather"]
        deny = []

    [guilds.slashCommandPermissions.Moderator]
        allow = ["kick", "mute", "tp"]
        deny = []
```

With `mode = "merge"`, a user with the `Moderator` role will have access to `list`, `seed`, `weather` (from the guild baseline) **and** `kick`, `mute`, `tp` (from their role), since `Moderator` doesn't explicitly deny the baseline commands.

#### Example 2: Full access with exceptions

This example gives administrators access to all commands except a few dangerous ones.

```toml
[guilds.slashCommandPermissions.Admin]
    allow = ["*"]
    deny = ["stop", "op", "deop"]
```

Admins can run any server command via `/cmd`, except `stop`, `op`, and `deop`, which remain blocked regardless of the wildcard.

#### Example 3: Conflicting roles in merge mode

```toml
[guilds.slashCommandPermissions]
    mode = "merge"

    [guilds.slashCommandPermissions.Trusted]
        allow = ["gamemode"]
        deny = []

    [guilds.slashCommandPermissions.Restricted]
        allow = []
        deny = ["gamemode"]
```

If a user has both the `Trusted` and `Restricted` roles, the result depends on which role has higher priority in the Discord role hierarchy:
- If `Restricted` is higher priority, `gamemode` is **denied**.
- If `Trusted` is higher priority, `gamemode` is **allowed**.

This is a good illustration of why role hierarchy matters in `merge` mode — configure role order in Discord's server settings accordingly.

#### Example 4: `top-role` mode

```toml
[guilds.slashCommandPermissions]
    mode = "top-role"

    [guilds.slashCommandPermissions.VIP]
        allow = ["fly"]
        deny = []

    [guilds.slashCommandPermissions.Member]
        allow = ["list"]
        deny = []
```

A user with both `VIP` and `Member` roles will only get permissions from whichever role is positioned higher in the Discord hierarchy — even if that role's `allow` list is more limited. If `Member` is higher priority than `VIP`, the user will **not** be able to use `fly`, despite having the `VIP` role.

> [!TIP]
> - Use `/allowed_commands` in Discord to let users check which commands they currently have access to via `/cmd` — this is especially useful for debugging permission overlaps in `merge` mode.
> - Prefer `merge` mode if you want a layered permission system (baseline + role bonuses). Prefer `top-role` mode if you want strictly role-based, non-cumulative permissions (e.g. rank-based systems where lower roles shouldn't add anything on top of a higher role).
> - Keep the guild-ID baseline section minimal — it applies to *everyone*, including users with roles that don't explicitly override it.

# Connecting multiple Discord servers

To connect multiple servers, you must copy the entire `[[guilds]]` section and its contents and place it below in the configuration file.

Next, you can specify the parameters and settings for another server. Below is a fragment of the configuration file connecting two Discord servers:

```toml
[[guilds]]
	guildId = "123456"
	defaultChannelId = "1234"
	serverLogsChannelId = ""
	enablePinnedStatusMessage = true
	enableSlashCommands = true

	[guilds.channelOverrides]
		duplicateMessages = false
		pinnedStatusMessageChannelId = ""
		deathsChannelId = ""
		advancementsChannelId = ""
		serverStartStopChannelId = ""
		playerJoinLeaveChannelId = ""
		playerChatMessagesChannelId = ""
		screenshotsChannelId = ""
		tellrawChannelId = ""
		sayChannelId = ""
		meChannelId = ""
		commandLogChannelId = ""

	[guilds.slashCommandPermissions]
		mode = "top-role"
		allow = []
		deny = []

	[guilds.slashCommandPermissions.Admin]
		allow = ["*"]

	[guilds.slashCommandPermissions.Moderator]
		allow = ["ban", "pardon", "kick"]

[[guilds]]
	guildId = "654321"
	defaultChannelId = "4321"
	serverLogsChannelId = ""
	enablePinnedStatusMessage = true
	enableSlashCommands = false

	[guilds.channelOverrides]
		duplicateMessages = false
		pinnedStatusMessageChannelId = ""
		deathsChannelId = ""
		advancementsChannelId = ""
		serverStartStopChannelId = ""
		playerJoinLeaveChannelId = ""
		playerChatMessagesChannelId = ""
		screenshotsChannelId = ""
		tellrawChannelId = ""
		sayChannelId = ""
		meChannelId = ""
		commandLogChannelId = ""

	[guilds.slashCommandPermissions]
		mode = "merge"
		allow = []
		deny = []
```

---

When connecting multiple Discord servers, it is recommended to configure the server name to be displayed in the message displayed in Minecraft.

You can specify the server name parameter in the `minecraftDiscordMessagesStyle` field of the `[minecraftChatStyle]` section.

Example:
```toml
# Style for displaying Discord messages in game chat
# Parameters: {guild}, {member}, {message}
# Default: "**<#5f78d9>[discord]<#5f78d9/>** <{member}> {message}"
minecraftDiscordMessagesStyle = "<gold>{guild}<gold/> <{member}> {message}"
```

![image](https://github.com/user-attachments/assets/0004a7a2-87ce-480c-a7da-fef61470521b)

---

Discord user messages sent to the main channel of any server will be duplicated to all other connected servers.

You can customize the display name of the duplicate message author using the `discordGuildForwardedMessageUserNameStyle` parameter in the `[discordChatStyle]` section.

Example:
```toml
# The username displayed in Discord when forwarding a message from another guild
# Parameters: {member}, {user}, {guild}
discordGuildForwardedMessageUserNameStyle = "{member} from {guild}"
```

First server chat:

![image](https://github.com/user-attachments/assets/2c5ff3c2-1ca4-4bd2-907c-724b9018e4fa)

Second server chat:

![image](https://github.com/user-attachments/assets/2efcd8ce-5fbf-4e21-8bb0-4a0b8103c7ad)

