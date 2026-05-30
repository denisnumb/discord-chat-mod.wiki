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

Each server configuration also has a block for setting up slash commands for that discord server.

By default, the `enableSlashCommands` parameter is enabled and allows the following commands to be used on the specified server:

- `/list` — Current number and list of players on the server.  In fact, the command displays the contents of the pinned message and can be useful when the pinned message is disabled.
- `/uptime` — Shows the server uptime since the last start
- `/tps` — Shows server TPS (number of ticks per second)
- `/cmd` — Allows you to execute any in-game Minecraft server command. Requires permission settings.

To configure the rights to use the `/cmd` command, use the `slashCommandAllowedRoles` configuration parameter, where in the form of a list you can specify the identifiers or names of Discord roles, the owners of which will be able to execute in-game commands.

By default, the list is empty, so the `/cmd` command is not available to everyone on the specified Discord server.


```toml
[[guilds]]
	guildId = "11112222333344445555"
	defaultChannelId = "66667777888899990000"
	enablePinnedStatusMessage = true
	serverLogsChannelId = ""

	[guilds.slashCommands]
		# If true, slash commands will be enabled for this guild (/list, /uptime, /tps, /cmd)
		enableSlashCommands = true
		# List of Discord role IDs or role names that are allowed to use the /cmd slash command.
		# The /cmd command lets users execute Minecraft server commands from Discord.
		# If empty, /cmd is disabled for everyone. /list, /uptime, and /tps are always available.
		# Example: ["Admin", "Moderator"] or ["123456789012345678"]
		slashCommandAllowedRoles = []
```

# Connecting multiple Discord servers

To connect multiple servers, you must copy the entire `[[guilds]]` section and its contents and place it below in the configuration file.

Next, you can specify the parameters and settings for another server. Below is a fragment of the configuration file connecting two Discord servers:

```toml
[[guilds]]
	guildId = "123456"
	defaultChannelId = "1234"
	serverLogsChannelId = ""
	enablePinnedStatusMessage = true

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

	[guilds.slashCommands]
		enableSlashCommands = true
		slashCommandAllowedRoles = ["Admin", "Moderator"]

[[guilds]]
	guildId = "654321"
	defaultChannelId = "4321"
	serverLogsChannelId = ""
	enablePinnedStatusMessage = true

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

	[guilds.slashCommands]
		enableSlashCommands = false
		slashCommandAllowedRoles = []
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

