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

# Account linking

The `[guilds.accountLinking]` table configures the linked role, nickname, and role mappings for one Discord server.

> [!TIP]
> First enable linking in the root `[accountLinking]` table. See [Account Linking](https://github.com/denisnumb/discord-chat-mod/wiki/Account-Linking) for global options, the linking process, and the role synchronization direction.

Edit these tables inside the corresponding `[[guilds]]` entry in **config/discord_chat_mod-common.toml**. Place them before the next `[[guilds]]` entry.

~~~toml
[guilds.accountLinking]
    linkedRole = "Linked"
    nicknameSync = true
    nicknameTemplate = "{player} | {user}"

[guilds.accountLinking.roleSyncMapping]
    "123456789012345678" = "vip"
    "Moderator" = "moderator"
~~~

Replace the example IDs and names with roles and groups from your servers.

| Option | Default | Description |
| --- | --- | --- |
| `linkedRole` | `""` | Discord role ID or name assigned to linked members. Leave empty to disable it. The role is removed when the member no longer has a linked Minecraft account. |
| `nicknameSync` | `false` | Updates linked members' nicknames in this Discord server. If several Minecraft accounts are linked, the first link is used. |
| `nicknameTemplate` | `{player}` | `{player}` is the linked Minecraft account name. `{user}` is the Discord user's effective name. The result is limited to 32 characters. |
| `roleSyncMapping` | Empty table | Discord role ID or name → LuckPerms group or FTB Ranks rank ID. An empty table disables role synchronization in this Discord server. |

When the last Minecraft account is unlinked, the mod clears the Discord nickname if it still matches the nickname it generated. It leaves a manually changed nickname in place.

## Discord permissions and role order

- **Manage Roles** is required for `linkedRole` and for writing mapped roles to Discord.
- **Manage Nicknames** is required for `nicknameSync`. Discord prevents a bot from changing the server owner's nickname.
- Put the bot's highest role above the roles it must assign and the members whose nicknames it must manage.
- Prefer role IDs when names are ambiguous. Within one guild, use each mapped role and group once. Roles managed by Discord integrations, including bot and booster roles, can supply a Minecraft group but cannot be assigned or removed by this feature.

> [!TIP]
> Use `linkedRole` to mark members who have linked their accounts. Use `roleSyncMapping` when a Discord role and a Minecraft group should mirror each other. The [global role synchronization settings](https://github.com/denisnumb/discord-chat-mod/wiki/Account-Linking#role-synchronization) determine which side wins on a full sync.

# Slash commands

Each server configuration also has a block for setting up slash commands permissions for that discord server.

By default, the `enableSlashCommands` parameter is enabled and allows the following commands to be used on the specified discord server:

- `/list` — Current number and list of players on the server. In fact, the command displays the contents of the pinned message and can be useful when the pinned message is disabled.
- `/uptime` — Shows the server uptime since the last start
- `/tps` — Shows server TPS (number of ticks per second)
- `/cmd` — Allows user to execute any in-game Minecraft server command. Requires permission settings.
- `/allowed_commands` — Displays a list of commands available to the user to execute via `/cmd`

## Slash command permissions

Each Discord server controls `/cmd` separately through `[guilds.slashCommandPermissions]`. 

Add one table per Discord role that should allow or deny commands. Set `enableSlashCommands = true` in the corresponding `[[guilds]]` entry to make the guild's regular slash commands available.

> [!WARNING]
> `/cmd` runs Minecraft commands through the server command source. Discord roles that can run commands such as `op`, `stop`, or `execute` can affect the whole Minecraft server. Start with a short allowlist and reserve `allow = ["*"]` for trusted administrators.

### How permissions work

- **Role keys:** use the exact Discord role name or its ID. If both are configured for the same role, the ID rule takes precedence. Quoted keys are useful for names containing spaces.
- **Everyone:** use the quoted key `"@everyone"` or the Discord server ID. This rule is checked last. If both keys define it, the first table in the configuration is used.
- **Command names:** use the root command name without the leading slash or arguments, for example `"whitelist"`. Keep names and namespaces as entered; `"list"` and `"minecraft:list"` are distinct keys. A rule for `"whitelist"` covers the whole command, including all its subcommands.
- **Role order:** the mod checks the member's configured roles from highest to lowest in Discord's role hierarchy. The first role that decides the command wins. The order of role tables in the TOML file does not set priority.
- **Within one role:** precedence is explicit `deny` → explicit `allow` → wildcard `deny` → wildcard `allow`. If a role has no matching rule, the mod checks the next role.
- **Default:** if no role decides and `@everyone` has no matching rule, the command is denied.

### Examples

#### Give everyone a few read-only commands

~~~toml
[guilds.slashCommandPermissions."@everyone"]
allow = ["list"]
deny = []
~~~

This baseline lets members check who is online. Add other commands only after checking what each root command can do.

#### Allow a staff role to override the baseline

~~~toml
[guilds.slashCommandPermissions."@everyone"]
allow = ["list"]
deny = []

[guilds.slashCommandPermissions."Moderator"]
allow = ["kick"]
deny = []

[guilds.slashCommandPermissions."Restricted Staff"]
allow = []
deny = ["kick"]
~~~

If **Restricted Staff** is above **Moderator**, a member with both roles cannot run `kick`. They can still run `list` because neither staff role decides it.

#### Allow every command except specific commands

~~~toml
[guilds.slashCommandPermissions."Server Admin"]
allow = ["*"]
deny = ["stop", "op"]
~~~

An exact denial wins over the wildcard in this role. A higher configured role can still decide the command first. If you want one role to decide every command, give it a wildcard in either list. For example, `allow = ["list"]` with `deny = ["*"]` allows `list` and stops lower roles from granting other commands.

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

