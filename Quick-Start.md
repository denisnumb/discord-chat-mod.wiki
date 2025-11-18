# Creating a bot

1. [**Create a Discord Bot**](https://discord.com/developers/applications?new_application=true)

2. In the "Bot" tab of your app, enable all `Privileged Gateway Intents`

   ![image](https://github.com/user-attachments/assets/bf485414-6804-4c50-bebe-0b6b2f2e112c)

3. In the "Bot" tab of your app, click "Reset Token" and save your bot's token

   ![image](https://github.com/user-attachments/assets/36a3f230-1cbd-4965-97f8-21dd3491a7fe)

# Adding a bot to the server

1. Go to the "Installation" tab. In the "Guild Install" section, select `bot` from the drop-down list and specify the following permissions:

    - View Channels
    - Send Messages
    - Send Messages in Threads
    - Embed Links
    - Attach Files
    - Pin Messages
    - Read Message History
    - Manage Webhooks

    ![image](https://github.com/user-attachments/assets/fe6e4a5b-9c7e-49c1-85f7-17a3f6e4d620)

2. Follow the link from the "Install Link" block

    ![install link](https://github.com/user-attachments/assets/1f0aef14-29e9-4aed-a4c8-64eb08e1fb2a)

3. Authorize the bot on the server by following the instructions on Discord
4. Enable `Developer Mode` in Discord settings under the "Advanced" tab

# Setting up the mod configuration

1. Run the server with Discord & Chat Images Mod installed to generate `discord_chat_mod-common.toml`-config file.
2. Shut down the server and open `config/discord_chat_mod-common.toml`
3. Enter the bot token you received in step 3 of the Create Bot section in the `discordBotToken` field.
4. If necessary, specify the desired localization in the `modLocale` field. A full list of localization code names can be found here: https://minecraft.wiki/w/Language
5. Scroll to the bottom of the file to the `[[guilds]]` section.

    5.1. Right-click the Discord server you want to connect to the mod. Select "Copy Server ID" and enter it in the `guildId` field.
    * Make sure you have connected the bot to the selected server and given it all the necessary permissions.

    5.2. Create or select an existing channel in which the bot will send messages from MineCraft. Select "Copy Channel ID" and enter the it in the `defaultChannelId` field
    * Make sure that the required bot permissions are not overridden in this channel.
6. Save the configuration file
7. Start the server
