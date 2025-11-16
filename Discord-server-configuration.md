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

# Channel Overrides

Each server must have a `guilds.channelOverrides` block defined.

In the `guilds.channelOverrides` section, you can specify a separate channel for each of the message categories described above, or completely disable a specific category.

- If you want messages of a certain category to be routed to a specific channel, specify the channel ID as the value of the corresponding category parameter.

- To disable a specific message category, specify `-1` as the value of the corresponding category parameter.

- If you set the `duplicateMessages` parameter to `true`, messages will continue to be sent to the main channel (with `defaultChannelId`), but will also be sent to the specified additional channels for individual categories.

- If you want to disable the pinned status message, **you don't need to specify `-1` in the `pinnedStatusMessageChannelId`** parameter. Instead, set the `enablePinnedStatusMessage` parameter to `false`.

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
```

# Connecting multiple Discord servers

To connect multiple servers, you must copy the entire `[[guilds]]` section and its contents and place it below in the configuration file.

Next, you can specify the parameters and settings for another server. Below is a fragment of the configuration file connecting two Discord servers:

```toml
[[guilds]]
	guildId = "123456"
	defaultChannelId = "1234"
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

[[guilds]]
	guildId = "654321"
	defaultChannelId = "4321"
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

<img width="993" height="168" alt="image" src="https://github.com/user-attachments/assets/0004a7a2-87ce-480c-a7da-fef61470521b" />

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

<img width="349" height="127" alt="image" src="https://github.com/user-attachments/assets/2c5ff3c2-1ca4-4bd2-907c-724b9018e4fa" />

Second server chat:

<img width="366" height="128" alt="image" src="https://github.com/user-attachments/assets/2efcd8ce-5fbf-4e21-8bb0-4a0b8103c7ad" />

