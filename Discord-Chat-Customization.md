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
    "content": "<t:{timestamp}:f> `<{player}>` *{message}*",
	"embed": {
		"thumbnail": {
		    "url": "{player_avatar_url}"
		},
		"color": "green",
		"timestamp": "{datetime}"
	}
}
```

<img width="443" height="195" alt="image" src="https://github.com/user-attachments/assets/aea64fb4-50f6-4a7c-b2d8-11c8dce5f2b5" />

## Death Message Style

## Advancement Message Style

## Screenshot Message Style

## Pinned Status Message Style

## Discord Forwarded Message Style

---

ℹ️ **Some styles were not covered in this guide because their customization is no different from the styles covered.**