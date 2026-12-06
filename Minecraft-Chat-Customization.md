In the `[minecraftChatStyle]` configuration section, you can set custom styles for certain message categories using Markdown and colored text. 

> [!TIP]
> You can read about applying styles to text at [[markdown and colored text]]

To enable applying specified styles to messages, you must set the parameter

```toml
enableMinecraftChatCustomization = true
```
> [!WARNING]  
> **When enabling chat customization, make sure you don't have any other mods installed with the same functionality.**
> 
> **Otherwise, it may cause errors and crash the game.**

# Time parameters

For each message type, the comments to the configuration parameter specify dynamic parameters that will be inserted into the message when generated.

Below are three general parameters that you can apply to any message type:

- `{HH}` — the number of UTC hours at the time the message was sent
- `{MM}` — the number of UTC minutes at the time the message was sent
- `{SS}` — the number of UTC seconds at the time the message was sent

You can substitute these parameters into the message type template like this:
```toml
minecraftPlayerMessageStyle = "[{HH}:{MM}:{SS}] <{player}> {message}"
```
To ultimately get the following result in the game:

<img width="741" height="88" alt="image" src="https://github.com/user-attachments/assets/f0d84b62-bf40-4924-95e7-8a59e19e1ad2" />

---

My local time is 21 hour because my time zone is UTC+5.

You can specify the offset from UTC using the `utcOffsetHours` parameter, located at the beginning of the configuration.

By default, it's `0`, which corresponds to an offset of 0 hours from UTC. In my case, I should set it to `5` to get an offset of 5 hours:
```
utcOffsetHours = 5
```
Result:

<img width="838" height="135" alt="image" src="https://github.com/user-attachments/assets/33e0e512-a33c-41f1-be71-b09623a1ad99" />

# Player parameters

For all message types where the `{player}` parameter is available, the following parameters are also available:

- `{x}`, `{y}`, `{z}` — The player's coordinates at the time the message was sent
- `{dimension}` — The name of the dimension the player is in (Overworld, Nether, End, or dimensions from other mods)
- `{prefix}`, `{suffix}` — the player's prefix and suffix from the permissions mod (Luckperms or FTB Ranks).

Message template example:
```toml
minecraftPlayerMessageStyle = "<grey>[{dimension} ({x}, {y}, {z})]<grey/> <{player}> {message}"
```

<img width="536" height="113" alt="image" src="https://github.com/user-attachments/assets/3b07b332-8596-4412-b914-a6d82a6147b7" />


---

> [!NOTE]
> **By default, each message category is set to a value that matches the game's default style. Below are some example styles for different message types.**

# minecraftChatLinkColor

The `minecraftChatLinkColor` parameter controls the color in which links are displayed in the game.

ℹ️ *This template applies whether chat customization is enabled or not*

The default value is `#00b7ff`.
```toml
minecraftChatLinkColor = "#00b7ff"
```
<img width="642" height="40" alt="image" src="https://github.com/user-attachments/assets/e0d4f111-a72c-4f8f-8b92-7197341fe09e" />

You can choose any other color from the presets ([Colored Text](https://github.com/denisnumb/discord-chat-mod/wiki/Markdown-and-colored-text#colored-text)) or specify a hex value. Below are examples of the colors `red`, `green`, `blue`, and `#785fc9`

<img width="643" height="194" alt="image" src="https://github.com/user-attachments/assets/94c0cc10-2706-4f62-94dd-5440b3a6f607" />

# minecraftDiscordMessagesStyle

The `minecraftDiscordMessagesStyle` parameter controls the style in which Discord user messages are displayed in the game chat.

ℹ️ *This template applies whether chat customization is enabled or not*

Available options:

- `{guild}` — The name of the Discord server from which the message came
- `{member}` — Nickname of the server member from whom the message was received
- `{message}` — Message text

Examples of message templates and their display in the game:
```md
**<#5f78d9>[discord]<#5f78d9/>** <{member}> {message}

{member} *from guild* <red>{guild}<red/> >> <grey>*{message}*<grey/>

[<green>{HH}<green/>:<green>{MM}<green/>:<green>{SS}<green/>] [**{guild}**] <*{member}*> {message}
```

<img width="751" height="252" alt="image" src="https://github.com/user-attachments/assets/5f4b03d6-1549-483a-a4e6-73052ef25929" />

# minecraftPlayerMessageStyle

The `minecraftPlayerMessageStyle` parameter is responsible for the style of displaying messages from players in the game chat.

Available options:

- `{player}` — Player name
- `{message}` — Message text

Examples of message templates and their display in the game:
```md
<{player}> <red>{message}<red/>

<aqua>**{player}**<aqua/> >> <grey>*{message}*<grey/>

*\"{message}\"* << **{player}** at __{HH}:{MM}__
```

![image](https://github.com/user-attachments/assets/75997881-3376-4d3a-be85-e6edcd39e5cb)

<img width="996" height="71" alt="image" src="https://github.com/user-attachments/assets/0cbf2057-d14d-4dd0-ba63-454fd4f3b4d6" />

<img width="998" height="84" alt="image" src="https://github.com/user-attachments/assets/60ca3d21-441a-45d9-9884-735ad3960910" />

# Death Messages

- Death messages in the game are composite and always contain the player who died (the `{player}` parameter) and the cause of death (the `{death_cause}` parameter).

- If a player was killed by another player or mob, the cause of death will also include their name (the `{second_entity}` parameter).

- If a player was killed using a custom-named item, its name will also be displayed as the weapon used (the `{item}` parameter).

ℹ️ The `{player}`, `{second_entity}`, and `{item}` parameters are ultimately substituted into the `{death_cause}` cause of death text. Therefore, the styles for each parameter are set separately in the configuration.

For example, you can make the entire cause of death text gray and *italicized*
```toml
minecraftPlayerDeathCauseStyle = "<grey>*{death_cause}*<grey/>"
minecraftPlayerDeathNameStyle = "{player}"
minecraftPlayerDeathSecondEntityNameStyle = "{second_entity}"
minecraftPlayerDeathWeaponStyle = "{item}"
```
<img width="588" height="68" alt="image" src="https://github.com/user-attachments/assets/5929c78a-55a9-4de2-af96-888867d6a223" />

And apply different styles to individual parameters, for example:
- Display a dead player in **bold** and green
- Display the killer in **bold** and red
- Display the murder weapon in underlined

```toml
minecraftPlayerDeathCauseStyle = "<grey>*{death_cause}*<grey/>"
minecraftPlayerDeathNameStyle = "<green>**{player}**<green/>"
minecraftPlayerDeathSecondEntityNameStyle = "<red>**{second_entity}**<red/>"
minecraftPlayerDeathWeaponStyle = "__{item}__"
```
Result:

![image](https://github.com/user-attachments/assets/ac01a799-bc2d-4db9-8338-2e40be23a59b)

![image](https://github.com/user-attachments/assets/b18ad40e-04a3-47d3-845f-aec080b3c084)

![image](https://github.com/user-attachments/assets/7759f50c-625e-4ee7-925f-863e2f54591e)


# Translatable parameters

Some message templates have translatable parameters whose text is substituted depending on the selected game localization.

For example, for game login and logout messages, these are `{multiplayer.player.joined}` and `{multiplayer.player.left}`.

Their use is optional, and you can define your own text instead.

For example, instead of
```toml
minecraftPlayerJoinedStyle = "<yellow>{player} {multiplayer.player.joined}<yellow/>"
```
You can define your text:
```toml
minecraftPlayerJoinedStyle = "<green>{player} has joined our server! Enjoy the game!<green/>"
```

**ℹ️ The remaining message types are configured using the same principles as the example messages above.**
