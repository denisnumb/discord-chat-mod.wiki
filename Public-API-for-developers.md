Use the Discord & Chat Images public API to send messages, embeds, and files to Discord through the server administrator's existing bot. The API also exposes bot connection events and read-only Minecraft ↔ Discord account links.

> [!TIP]
> See [Public API for administrators](https://github.com/denisnumb/discord-chat-mod/wiki/Public-API) for channel assignments, rate limits, and mention settings.

# Add the API dependency

The server needs a Discord & Chat Images build that provides the public API. The API artifact is shared across the supported loaders and Minecraft versions. It targets Java 17 and exposes no Minecraft or JDA classes.

**Gradle (Groovy DSL)**

~~~groovy
repositories {
    mavenCentral()
}

dependencies {
    compileOnly("io.github.denisnumb:discord_chat_mod-api:1.0.0")
}
~~~

For local testing, add the full Discord & Chat Images mod to the development server's runtime using your loader's development setup. The API JAR is a compile-time dependency. The installed mod supplies the API classes and implementation at runtime. Keep the API JAR out of your published mod's bundled dependencies.

# Initialize the integration

This Fabric entry-point example checks for the mod before loading a separate class that uses the API. Replace `examplemod` with your mod's ID. On NeoForge or Forge, make the equivalent check with your loader's `ModList.get().isLoaded("discord_chat_mod")` during server-side initialization.

~~~java
package examplemod;

import net.fabricmc.api.DedicatedServerModInitializer;
import net.fabricmc.loader.api.FabricLoader;

public final class ExampleModServer implements DedicatedServerModInitializer {
    @Override
    public void onInitializeServer() {
        if (FabricLoader.getInstance().isModLoaded("discord_chat_mod")) {
            ExampleDiscordIntegration.init();
        }
    }
}
~~~

Register the entry point under `entrypoints.server` in `fabric.mod.json`. Keep API-dependent types out of the fields and method signatures of the entry point.

~~~java
package examplemod;

import com.denisnumb.discord_chat_mod.api.*;

final class ExampleDiscordIntegration {
    private static volatile Route moderation;

    private record Route(ModHandle mod, ChannelKey channel) {}

    static void init() {
        DiscordChatApi.whenAvailable(api -> {
            ModHandle mod = api.forMod("examplemod");
            ChannelKey channel = mod.registerChannel(
                    "moderation",
                    ChannelFallback.DISABLED,
                    "Moderation events from ExampleMod"
            );
            moderation = new Route(mod, channel);
        });
    }

    static void sendModerationNotice(String playerName) {
        Route route = moderation;
        if (route == null || !route.mod().isChannelEnabled(route.channel())) {
            return;
        }

        DiscordMessage message = DiscordMessage.text(
                "Moderation notice for " + DiscordText.escapeMarkdown(playerName)
        );
        route.mod().send(route.channel(), message).thenAccept(result -> {
            if (result.status() != SendStatus.SENT) {
                System.out.println("Discord moderation delivery: " + result.status());
            }
        });
    }
}
~~~

Call `sendModerationNotice` from your server-side mod code when the event occurs. When the API is optional, keep that call inside the code path that has already checked for Discord & Chat Images.

`whenAvailable` handles mod initialization order. It runs once the API exists. API availability and bot connection are separate states. Use `ModHandle.isConnected()` or subscribe to connection changes if you need to react when the bot becomes ready.

## Choose a channel

- **Built-in routes:** use `Channels.DEFAULT` for the guild's main channel, `Channels.SERVER_LOGS` for its configured console log channel, or `Channels.CHAT`, `JOIN_LEAVE`, `DEATHS`, `ADVANCEMENTS`, `SERVER_START_STOP`, and `COMMAND_LOG` for the corresponding channel categories.
- **Custom routes:** call `registerChannel(name, fallback, description)` during initialization. The administrator receives a `<modId>:<name>` key under `[guilds.modChannels]`. Names use lowercase letters, digits, underscores, and hyphens, with a length of 1–64 characters.
- **Fallback:** choose `DISABLED` for moderation and other staff-only traffic. Choose `DEFAULT_CHANNEL` for public announcements meant to reach the main channel before a custom destination is set. A custom route does not participate in `duplicateMessages`.

One `send` uses the route in every configured guild. `isChannelEnabled` is a cheap preflight check for skipping expensive payload construction. Delivery can still fail due to write permissions or a connection change.

# Create a message

The following example assumes a `ModHandle mod` and a registered `ChannelKey channel`. It uses the same API imports as the integration above, plus `java.time.Instant` and `java.nio.charset.StandardCharsets`.

~~~java
Embed embed = Embed.builder()
        .title("Moderation event")
        .description("A report was reviewed.")
        .color(0x5865F2)
        .field("Outcome", "Closed", true)
        .timestamp(Instant.now())
        .build();

DiscordMessage message = DiscordMessage.builder()
        .content("Review completed.")
        .embed(embed)
        .file("result.txt", "Status: closed".getBytes(StandardCharsets.UTF_8))
        .sender(Sender.custom("ExampleMod", null))
        .build();

mod.send(channel, message);
~~~

- **Sender:** `Sender.server()` is the default and sends text as supplied. `Sender.player(uuid, name)` uses the configured player message style and respects supported vanish integrations. `Sender.custom(name, avatarUrl)` also uses the player text style and can set a webhook name and avatar when webhook mode is enabled. Embeds and files are added separately.
- **Mentions:** notifications are disabled by default. To notify a known user, use `DiscordText.userMention(id)` in the text and `AllowedMentions.of(MentionType.USERS)` on the message builder. Use `DiscordText.escapeMarkdown` for player-written text. Everyone and here notifications also require administrator opt-in.
- **Limits:** a message can contain up to 2,000 text characters, 10 embeds, and 10 files. Embed text is limited to 6,000 characters in total. Discord's upload limits still apply.

## Handle delivery results and connection changes

`send` returns `CompletableFuture<SendResult>`. Inspect `status()` and `deliveries()` in the completion callback. A result can contain several destinations, including several channels in one guild. `PARTIALLY_SENT` means at least one delivery succeeded and at least one failed. A disabled destination can coexist with an overall `SENT` result. Messages sent while the bot is disconnected receive `NOT_CONNECTED` and are not queued.

~~~java
Registration connection = mod.addConnectionListener(state ->
        System.out.println("Discord connection: " + state)
);

// When the component using this listener is stopped:
connection.unregister();
~~~

> [!WARNING]
> Keep sends asynchronous. If a completion callback or listener needs to access Minecraft world state, schedule that work on the Minecraft server thread.

# Read and observe linked accounts

`mod.accounts()` reads the server's link storage and works while Discord is disconnected. `isEnabled()` reports whether account linking is enabled and storage is loaded. These methods read or observe links. Players and administrators manage links through the normal account-linking commands.

The example assumes a `UUID playerUuid` and a `ModHandle mod`.

~~~java
LinkedAccounts accounts = mod.accounts();
accounts.getByPlayer(playerUuid).ifPresent(link ->
        System.out.println("Linked Discord user: " + link.discordUserId())
);

Registration changes = accounts.addListener(new LinkListener() {
    @Override
    public void onLinked(LinkedAccount link) {
        System.out.println("Linked " + link.playerName());
    }

    @Override
    public void onUnlinked(LinkedAccount link, UnlinkReason reason) {
        System.out.println("Unlinked " + link.playerName() + ": " + reason);
    }
});

// When the component using this listener is stopped:
changes.unregister();
~~~

Use `getByDiscordId(discordUserId)` to look up all Minecraft accounts linked to one Discord account. See [Account Linking](https://github.com/denisnumb/discord-chat-mod/wiki/Account-Linking) for server configuration and player commands.
