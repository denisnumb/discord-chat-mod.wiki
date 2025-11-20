ℹ️ **In the `[discordChatStyle]` settings section, you can set custom styles for specific categories of messages received in Discord using Markdown processed by Discord.**

# About Configuration

ℹ️ Almost all parameters of the `[discordChatStyle]` section are specified in JSON format with the mandatory presence of at least one of the `content` and `embed` keys.

- The `content` key allows you to specify the text of the message.
- The `embed` key allows you to configure the embed attached to the message.

⚠️ **If invalid JSON or JSON that does not contain any of the specified keys is passed as a parameter configuration, the default value of the parameter will be used.**

## Content

ℹ️ The `content` parameter is specified as a regular string with text.

For example:
```json
{
    "content": "Message text here!"
}
```

![image](https://github.com/user-attachments/assets/d59f3968-c5bb-4059-aa87-6f940c62bd8c)

## Embed

ℹ️ The `embed` parameter is specified as a JSON object with the following possible fields:

| NAME          | TYPE                              | DESCRIPTION                                                                                                                          |
|---------------|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `title`       | **String**                        | Embed title                                                                                                                          |
| `description` | **String**                        | Embed description                                                                                                                    |
| `url`         | **String**                        | Link inserted into the embed title                                                                                                   |
| `color`       | **String**                        | Embed color. Transmitted in [HEX or Name](https://github.com/denisnumb/discord-chat-mod/wiki/Markdown-and-colored-text#colored-text) |
| `author`      | **Json Object**                   | Embed author. See the object parameters in the table below.                                                                          |
| `thumbnail`   | **Json Object**                   | Small image in the upper right corner of the embed. It has one parameter `url` of type **String**                                    |
| `image`       | **Json Object**                   | The large image at the bottom of the embed. It has one parameter, `url`, of type **String**.                                         |
| `fields`      | **Json Array** of **Json Object** | Embed fields list. See field parameters in the table below.                                                                          |
| `footer`      | **Json Object**                   | Embed footer. See the object parameters in the table below.                                                                          |
| `timestamp`   | **String**                        | ISO 8601 Timestamp (YYYY-MM-DDTHH:MM:SSZ)                                                                                            |

- Parameters of the `author` object

| NAME       | TYPE       | DESCRIPTION                               |
|------------|------------|-------------------------------------------|
| `name`     | **String** | Author name                               |
| `url`      | **String** | Link inserted into the author name        |
| `icon_url` | **String** | Image url (For author avatar for example) |

- Parameters of the embed field object

| NAME     | TYPE        | DESCRIPTION                                                    |
|----------|-------------|----------------------------------------------------------------|
| `name`   | **String**  | Field Name                                                     |
| `value`  | **String**  | Field Value                                                    |
| `inline` | **Boolean** | Should this field be displayed in the same row as other fields |

- Parameters of the `footer` object

| NAME       | TYPE       | DESCRIPTION |
|------------|------------|-------------|
| `text`     | **String** | Footer text |
| `icon_url` | **String** | Image url   |

**Example of embed with all possible parameters:**
```json
{
	"embed": {
		"title": "Embed title",
		"description": "Embed description",
		"url": "https://github.com/denisnumb/discord-chat-mod",
		"color": "green",
		"author": {
			"name": "Author name",
			"url": "https://github.com/denisnumb",
			"icon_url": "https://avatars.githubusercontent.com/u/61795655?v=4"
		},
		"thumbnail": {
			"url": "https://static.wikia.nocookie.net/minecraft_gamepedia/images/1/12/Grass_Block_JE2.png/revision/latest?cb=20200830142618"
		},
		"image": {
			"url": "https://ichef.bbci.co.uk/ace/standard/976/cpsprodpb/0e6c/live/5e93e790-1e90-11ef-baa7-25d483663b8e.png"
		},
		"fields": [
			{
				"name": "Field 1",
				"value": "Value 1",
				"inline": false
			},
			{
				"name": "Field 2",
				"value": "Value 2",
				"inline": true
			},
			{
				"name": "Field 3",
				"value": "Value 3",
				"inline": true
			}
		],
		"footer": {
			"text": "Embed footer",
			"icon_url": "https://i.ibb.co/sJRmc5wJ/icon.png"
		},
		"timestamp": "2025-11-18T23:00:00Z"
	}
}
```

<img width="550" height="550" alt="image" src="https://github.com/user-attachments/assets/1c7910b2-b403-413a-8934-3cad08ddf634" />

## Content and Embed

ℹ️ **You can specify both content and embed if needed.**

```json
{
    "content": "Message content",
    "embed": {
        "description": "Message embed"
    }
}
```

<img width="309" height="107" alt="image" src="https://github.com/user-attachments/assets/0cbcea77-9036-4146-a81d-e9eb778a6435" />

# Message styles

ℹ️ **Using the JSON structure described above, you can create Discord messages for the same categories as in game chat, using the variables defined in the comments above each parameter.**

## Global Parameters

ℹ️ Below are some global settings that are not mentioned in the comments for each style, but can be applied in most cases:

- `{player_avatar_url}` — Link to the player's avatar [from Webhook Mode configuration](https://github.com/denisnumb/discord-chat-mod/wiki/Webhook-mode#player-avatar). Available wherever the `{player}` parameter is present.
- `{timestamp}` — Current number of seconds in the system. It's convenient to substitute when using Discord timestamps, for example: `<t:{timestamp}:R>` 
    
    You can configure discord timestamp format you need here: https://r.3v.fi/discord-timestamps/

- `{datetime}` — A string with the current date and time in the format "2025-11-02T10:00:00.000Z". May be useful for embed timestamps.

## Player Message Style

ℹ️ **The parameters `discordPlayerMessageStyle` and `discordPlayerMessageWebhookStyle` are responsible for displaying messages from players in the game.**

As you can guess from the name, the first parameter is applied if you have [webhook mode](https://github.com/denisnumb/discord-chat-mod/wiki/Webhook-mode) disabled, and the second one if it is enabled.

ℹ️ For all types of messages sent on behalf of a player, styles are divided into normal mode and webhook mode, since both modes can be used when working with multiple Discord channels.

This style has 2 parameters:

- `{player}` — Player nickname
- `{message}` — Message text

The default values ​​are as follows:
```toml
discordPlayerMessageStyle = """
{
    "content": "`<{player}>` {message}"
}
"""
discordPlayerMessageWebhookStyle = """
{
    "content": "{message}"
}
"""
```
When sending a message from within the game

<img width="370" height="97" alt="image" src="https://github.com/user-attachments/assets/9c18a0e6-680a-4d09-8b5a-d745c090b606" />

In normal mode, a message will be sent to Discord from the bot, indicating the player's nickname:

<img width="291" height="70" alt="image" src="https://github.com/user-attachments/assets/78468d4e-5809-4866-8cc8-b016a060fcbf" />

And with webhook mode enabled, this message will look like this:

<img width="247" height="68" alt="image" src="https://github.com/user-attachments/assets/2b4c93e9-3242-4eed-86cc-acf609d665d2" />

---

**For example, let's substitute global parameters, connect embed and apply markdown to the normal mode style:**
```toml
discordPlayerMessageStyle = """
{
	"embed": {
		"description": "**{message}**",
		"author": {
			"name": "{player}",
		    "icon_url": "{player_avatar_url}"
		},
		"color": "green"
	}
}
"""
```

<img width="468" height="111" alt="image" src="https://github.com/user-attachments/assets/f4eb4953-15af-4a04-b218-8864b7e30313" />

Result in discord:

<img width="287" height="205" alt="image" src="https://github.com/user-attachments/assets/3851f938-b896-4fba-9de2-4ad3f14e56c3" />


## Death Message Style

ℹ️ **The `discordPlayerDeathMessageStyle` parameter is responsible for generating a Discord message about the death of a player.**

This style has 2 parameters:

- `{player}` — Player nickname
- `{death_message}` — A complete death message for a player, including their nickname, cause of death, who killed them, and the murder weapon. 

ℹ️ Each component of `{death_message}` can be customized with a different style:

- Death messages in the game are composite and always contain the player who died (the `{player}` parameter) and the cause of death (the `{death_cause}` parameter).

- If a player was killed by another player or mob, the cause of death will also include their name (the `{second_entity}` parameter).

- If a player was killed using a custom-named item, its name will also be displayed as the weapon used (the `{item}` parameter).

ℹ️ The `{player}`, `{second_entity}`, and `{item}` parameters are ultimately substituted into the `{death_cause}` cause of death text. Therefore, the styles for each parameter are set separately in the configuration.

For example, you could make the entire cause of death text *italic*, and highlight individual components with different styles:
```toml
discordPlayerDeathCauseStyle = "*{death_cause}*"
discordPlayerDeathNameStyle = "**{player}**"
discordPlayerDeathSecondEntityStyle = "**{second_entity}**"
discordPlayerDeathWeaponStyle = "`{item}`"
```

And use the ready message in the embed:
```toml
# Player death message (configure parameters above)
# Parameters: {player}, {death_message}
discordPlayerDeathMessageStyle = """
{
    "embed": {
        "description": "{death_message}"
    }
}
"""
```

<img width="534" height="145" alt="image" src="https://github.com/user-attachments/assets/5dfd9cd2-c39c-4a66-b795-23ae4d0e4c7e" />

**A question may arise: why is the `{player}` parameter here if the player's name is already in the death message text?**

Answer: For example, to use `{player_avatar_url}`. Or to substitute the player's name in the embed header.

**Let's also use another global parameter `{timestamp}` and look at the result:**
```toml
discordPlayerDeathCauseStyle = "*{death_cause}*"
discordPlayerDeathNameStyle = "He"
discordPlayerDeathSecondEntityStyle = "**{second_entity}**"
discordPlayerDeathWeaponStyle = "`{item}`"
# Player death message (configure parameters above)
# Parameters: {player}, {death_message}
discordPlayerDeathMessageStyle = """
{
    "embed": {
		"author": {
			"name": "{player} died",
			"icon_url": "{player_avatar_url}"
		},
		"description": "{death_message} <t:{timestamp}:R>"
    }
}
```

<img width="407" height="123" alt="image" src="https://github.com/user-attachments/assets/74514420-0ad0-4bd8-8654-0dc038c225b0" />


## Advancement Message Style

ℹ️ **The parameters `discordPlayerAdvancementTaskStyle`, `discordPlayerAdvancementGoalStyle` and `discordPlayerAdvancementChallengeStyle` are responsible for generating achievement messages.**

Each of these styles has the following parameters:

- `{player}` — Player nickname
- `{advancement}` — Advancement name
- `{description}` — Advancement description
- `{icon_url}` — Advancement icon url

And the translatable parameter `{chat.type.advancement.*}`, which provides the achievement completion text, depending on the mod's selected localization. 

Instead of `*`, the achievement type is expected — `task`, `goal`, or `challenge`.

ℹ️ Each achievement type uses its own parameter. Let's look at an example with 'Task'

```toml
# Player has reached the task
# Parameters: {player}, {chat.type.advancement.task}, {advancement}, {description}, {icon_url}
discordPlayerAdvancementGoalStyle = """
{
    "embed": {
        "title": "**{advancement}**",
        "description": "{description}",
        "color": "#F1C40F",
        "author": {
            "name": "{player} {chat.type.advancement.task}",
            "icon_url": "{player_avatar_url}"
        },
        "thumbnail": {
            "url": "{icon_url}"
        },
        "timestamp": "{datetime}"
    }
}
"""
```

<img width="452" height="169" alt="image" src="https://github.com/user-attachments/assets/b52180cb-3211-4712-82e5-0ffd19abb19b" />

ℹ️ The achievement icon will also be displayed for achievements from other mods.

<img width="453" height="175" alt="image" src="https://github.com/user-attachments/assets/cacee81d-ba0d-483e-b480-1b14c35da64d" />

ℹ️ Of course, the icon can be placed anywhere where embed allows it.

```toml
# Player has completed the challenge
# Parameters: {player}, {chat.type.advancement.challenge}, {advancement}, {description}, {icon_url}
discordPlayerAdvancementChallengeStyle = """
{
    "embed": {
		"author": {
			"name": "{advancement}",
			"icon_url": "{icon_url}"
		},
        "description": "{description}",
        "color": "#A700A7",
        "footer": {
            "text": "{player} {chat.type.advancement.challenge}",
            "icon_url": "{player_avatar_url}"
        },
		"timestamp": "{datetime}"
    }
}
"""
```

<img width="456" height="141" alt="image" src="https://github.com/user-attachments/assets/abb9c07f-f230-4dba-8c20-e7d560fef9f6" />


## Screenshot Message Style

ℹ️ **To generate messages containing screenshots of players, two parameters are also used - for webhook mode and normal mode.**

Available parameters:

- `{player}` — Player nickname
- `{screenshot_url}` — Url to screenshot

ℹ️ Since the message is sent with an attached file by default, there's no need to explicitly specify a link.

By default, a webhook message contains no text at all:

```toml
# Screenshot from player (if webhook mode is enabled)
# Parameters: {player}, {screenshot_url}
discordScreenshotMessageWebhookStyle = """
{
    "content": ""
}
```

And the message looks like this:

<img width="631" height="335" alt="image" src="https://github.com/user-attachments/assets/ea4a36e4-8550-4184-a575-db95d64c7708" />

ℹ️ In this case, the parameters make sense if you want to style the message using an embed.

ℹ️ Discord processes messages in such a way that if you specify a link to an attached image in one of the embed fields, it will be moved to the Embed field and will not be attached separately.

```toml
# Screenshot from player
# Parameters: {player}, {screenshot_url}
discordScreenshotMessageStyle = """
{
    "embed": {
		"author": {
			"name": "Screenshot from {player}",
			"icon_url": "{player_avatar_url}"
		},
		"image": {
			"url": "{screenshot_url}"
		}
	}
}
"""
# Screenshot from player (if webhook mode is enabled)
# Parameters: {player}, {screenshot_url}
discordScreenshotMessageWebhookStyle = """
{
    "embed": {
		"image": {
			"url": "{screenshot_url}"
		}
	}
}
"""
```

In Minecraft:

<img width="480" height="367" alt="image" src="https://github.com/user-attachments/assets/04e16592-e517-4f29-a1da-889799bfe515" />

Discord default message mode:

<img width="508" height="317" alt="image" src="https://github.com/user-attachments/assets/fd6f33f7-cd01-4917-911e-78cedd6b37b7" />

Discord webhook mode:

<img width="514" height="286" alt="image" src="https://github.com/user-attachments/assets/0d7a86bf-e5a7-4062-a57e-eb429cb5f3c0" />


## Pinned Status Message Style

## Discord Forwarded Message Style

---

ℹ️ **Some styles were not covered in this guide because their customization is no different from the styles covered.**