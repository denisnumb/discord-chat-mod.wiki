The mod supports Markdown styles and colored text when sending chat messages.

ℹ️ _To apply styles, the mod only needs to be installed on the server side. However, installing the client-side mod also provides the ability to preview the styles of the input message and color input hints._

_An example of a preview with the mod installed on the game client_

![image](https://github.com/user-attachments/assets/eacc4d45-9a84-4776-ba9c-7644e2c2160b)

# Colored Text

- To apply colored text, use tags in the format `<color>` or `<#hex>`

- The preset colors are the names of colors available in Minecraft, a full list of which can be found here: https://minecraft.wiki/w/Formatting_codes

  - All colors from the range `§0 - §f` are available: from `<black>` to `<white>`

---

## Color tags

**There are 3 modes for applying color to text:**

**1. Specify a `<color>` label before the text and all text after it will be applied the specified color:**

<img width="681" height="122" alt="image" src="https://github.com/user-attachments/assets/464fbd07-4877-4ca9-b1fb-ceca7ba0822f" />

---

**2. Specify a color tag with a closing `<color/>` tag and only the first word after the tag will have the specified color applied.**

<img width="634" height="44" alt="image" src="https://github.com/user-attachments/assets/017935e7-d987-46c4-9d3c-514449ac9e06" />

---

**3. Use a color tag with an open and closed tag to apply color only to the desired portion of text.**

<img width="700" height="40" alt="image" src="https://github.com/user-attachments/assets/8f5e3cfc-69ba-4e67-9b04-fe170e2c2d82" />

---

- Hex color example

<img width="861" height="63" alt="image" src="https://github.com/user-attachments/assets/9de196ac-c1f5-4eb3-8f8f-8a4d38cb13bf" />

---

ℹ️ If you specify a color label with a different color after a color label with an open tag, the text color will be overridden.

![image](https://github.com/user-attachments/assets/ca6dc643-56e0-487d-878b-0cf716c1b258)

![image](https://github.com/user-attachments/assets/a5d4b7a4-2aeb-438f-970b-6abc9404e351)

# Markdown Styles

The mod supports all major Markdown styles in the same form as Discord supports them.

- `*text*` or `_text_` for *italic*

<img width="364" height="167" alt="image" src="https://github.com/user-attachments/assets/2958ac7a-382c-45e8-995d-a0fdb3b4977e" />

- `**text**` for **bold**

<img width="284" height="157" alt="image" src="https://github.com/user-attachments/assets/4051e1ef-b355-4b08-8342-8446db611d9f" />

- `__text__` for __underlined__

<img width="370" height="173" alt="image" src="https://github.com/user-attachments/assets/e0e81184-0fcd-4cc4-9676-2ab34f1f4b0c" />

- `~~text~~` for ~~strikethrough~~

<img width="414" height="169" alt="image" src="https://github.com/user-attachments/assets/32ad9b35-def8-4036-9140-cfa1d4caaa3f" />

- `||text||` for discord spoiler

<img width="453" height="191" alt="image" src="https://github.com/user-attachments/assets/7ac06378-76c5-4bb5-b410-496cb8d00203" />

- `[link name](url)` for [hyperlink](https://github.com/denisnumb/discord-chat-mod)

<img width="1108" height="179" alt="image" src="https://github.com/user-attachments/assets/86a74669-a6b5-444c-8cc8-d645a8db57de" />

---

Of course, Markdown can be combined with colored text.

<img width="739" height="166" alt="image" src="https://github.com/user-attachments/assets/94c59d06-b0fc-4ded-a90f-e2cfde985a03" />

