# TianBot-core

[简体中文](README_ZH.md) · **English**

TianBot-core brings Carpet-style fake players to **Folia 26.2+** (only support folia or its forks). Each bot is a Minecraft `ServerPlayer` with a simulated network connection. You can control it with `/player`, replay JSON scripts, or integrate it into another Bukkit plugin.

## Quick start

Install the shaded `-all.jar` in your server's `plugins/` directory and start the server. You need `tianbot.admin` to run these commands. Server operators have it by default.

Run each line separately to spawn a bot, make it visible, and have it jump every 20 ticks.

```text
/player AlexBot spawn
/player AlexBot ghostmode false
/player AlexBot jump interval 20
/player botlist visible
```

Use `/player AlexBot stop` to clear its actions and `/player AlexBot kill` to log it out.

**Bots spawn in ghost mode by default.** A ghost stays out of the server's `PlayerList`. Set `bot.default-ghostmode` to `false` in [config.yml](src/main/resources/config.yml) to make new bots visible by default.

## Features

- Schedule bot actions on the appropriate Folia region or entity thread.
- Automate movement, combat, item use, riding, chat, and more with repeatable scripts.
- Distinguish bots by a configurable display name prefix (default `[假人]`).
- Store custom properties in SQLite and access them even while a bot is offline.
- Integrate with AuthMe for automatic bot registration and login when installed.
- Filter accidental kicks from libraries such as PacketEvents that may reject simulated channels.
- Save ghost players periodically and repair invalid movement speeds on spawn.
- Unregister commands and reset static state when the plugin unloads.

## Build and deploy

| Requirement | Version |
| --- | --- |
| Server | Lophine 26.3 (`26.3-R0.1-SNAPSHOT`) |
| Java toolchain | JDK 25 |
| Gradle | 9.4.1 via the included wrapper |

The plugin checks for `io.papermc.paper.threadedregions.RegionizedServerInitEvent` at startup and disables itself if the class is missing. It uses Lophine's Mojang mappings directly, so no reobfuscation step is required.

Before building, publish the following dependencies to your local Maven repository with `publishToMavenLocal` in their respective source projects.

1. ComfreyWeight's `fun.bm.comfreyweight.userdev` plugin, version `1.0.1`.
2. Lophine's `lophine-api` and `dev-bundle` from the `dev/26.3` branch.

From the TianBot-core repository root, run the following on Windows. On Linux or macOS, replace `.\gradlew.bat` with `./gradlew`.

```powershell
.\gradlew.bat build
.\gradlew.bat shadowJar
```

Copy `build/libs/TianBot-core-26.3-release-1.1-all.jar` to the server's `plugins/` directory. This JAR includes the SQLite JDBC driver.

For local testing, `.\gradlew.bat deploy` builds the shaded JAR and copies it to `D:/minecraft/server/26.3/plugins`. Override `foliaBotTestServerPlugins` in `gradle.properties` to change the destination.

## Commands

Replace `<bot>` with a bot name. Tab completion suggests online bots. The plugin registers `/player` without aliases. If another plugin already owns that command, check the server log for a registration warning.

### Bot management

| Command | Effect |
| --- | --- |
| `/player <bot> spawn` | Spawn a bot using the configured visibility. |
| `/player <bot> ghostmode true` | Hide the bot. Use `false` to show it again. |
| `/player <bot> stop` | Stop all actions and clear the queue. |
| `/player <bot> kill` | Log the bot out, save its data, and trigger the quit event. |
| `/player botlist` | Show each bot's world, coordinates, and time online. Append `ghost` or `visible` to filter the list. |

### Actions

Use `/player <bot> <action> [mode]` for `use`, `jump`, `attack`, `drop`, `dropStack`, and `swapHands`. The mode can be `once` (default), `continuous`, or `interval <ticks>`.

For the remaining commands, append the syntax below to `/player <bot>`.

| Syntax | Effect |
| --- | --- |
| `mount [anything]` | Ride a nearby minecart, boat, or horse. Add `anything` to allow any entity. |
| `dismount` | Get off the mount. |
| `sneak` / `unsneak` | Start or stop sneaking. |
| `sprint` / `unsprint` | Start or stop sprinting. |
| `look <direction>` | Face `north`, `south`, `east`, `west`, `up`, or `down`. |
| `look at <x> <y> <z>` | Face a position. |
| `look <yaw> <pitch>` | Set absolute rotation. |
| `turn <rotation>` | Rotate relative to the current view. Also accepts `left`, `right`, or `back`. |
| `move [direction]` | Move `forward`, `backward`, `left`, or `right`. Omit the direction to stop moving. |
| `chat <message>` | Broadcast a message or run a command if the text starts with `/`. |

## JSON scripts

Pass a JSON object to `/player <bot> script <JSON>` on one line. For example, this script makes the bot jump, walk forward for 20 ticks, and stop. It repeats the sequence three times.

```json
{
  "loops": 3,
  "steps": [
    { "action": "jump" },
    { "action": "move", "dir": "forward" },
    { "action": "wait", "ticks": 20 },
    { "action": "move", "dir": "stop" }
  ]
}
```

`steps` lists the actions in order. `loops` defaults to `1`. Set it to `-1` to repeat indefinitely. Invalid JSON produces a parse error. Run `/player <bot> stop` to cancel playback.

| Action | Fields |
| --- | --- |
| `attack`, `use`, `jump`, `swapHands`, `drop`, `dropStack` | `mode` accepts `once` (default), `continuous`, or `interval`. Supply `ticks` for `interval`. |
| `wait` | `ticks` (required) |
| `move` | Set `dir` to a movement direction or `stop`, or supply numeric `forward` and `strafe` components. |
| `look` | Supply a direction in `target`, an `at` object with `x`, `y`, `z`, or both `yaw` and `pitch`. |
| `turn` | Supply both `yaw` and `pitch` as relative angles. |
| `sneak`, `unsneak`, `sprint`, `unsprint`, `dismount` | No additional fields. |
| `mount` | Set `any` to `true` to allow any entity. |
| `say` | `message` (required). The equivalent command uses `chat`. |
| `stopCurrent` | Stop current actions while keeping the remaining queue. |

## Developer API

Use a `compileOnly` dependency on TianBot-core. The [public API](src/main/java/xyz/ororigin/tianbot/api) uses JDK and Bukkit types and hides Minecraft server internals. Load services through Bukkit's Services Manager after TianBot-core starts.

### TianBotApi

```java
TianBotApi api = Bukkit.getServicesManager().load(TianBotApi.class);
if (api == null) return;

api.spawnBot("bot1").thenCompose(bot -> bot.attack());
api.spawnBot("bot2", "127.0.0.1", 25565, true); // Explicit ghost mode
```

Once the bot is online, use `api.getBot("bot1")` to obtain an `Optional<BotHandle>` or `api.getBots()` to list bots. Use `api.setVisible("bot1", true)` to show a bot, `api.runScript("bot1", json)` to start a script, and `api.stopBot("bot1")` to log it out.

### BotHandle

Action methods return a `CompletableFuture` that completes exceptionally if the bot is unavailable or the action fails. The following calls are independent examples.

```java
BotHandle bot = api.getBot("bot1").orElseThrow();

bot.attack();              // Attack once
bot.attackContinuous();    // Keep attacking
bot.attackInterval(10);    // Attack every 10 ticks
bot.use();                 // Right-click
bot.jump();
bot.sneak();
bot.unsneak();
bot.sprint();
bot.unsprint();
bot.mount();
bot.dismount();
bot.lookAt(0, 64, 0);
bot.moveForward();
bot.sleep(20);             // Pause the queue for 20 ticks
bot.say("hello");
bot.runScript("{\"loops\":2,\"steps\":[{\"action\":\"jump\"}]}");
bot.stopActions();         // Clear the entire queue
bot.stopCurrentActions();  // Keep queued actions
```

### BotPropertyApi

Keys must match `[a-z0-9_]+`. The names `uuid`, `bot_name`, and `name` are reserved. Supported values are `String`, `UUID`, `byte`, `short`, `int`, `long`, `boolean`, `float`, and `double`.

```java
BotPropertyApi props = api.properties();
props.register(BotProperty.of("home_world", String.class, "overworld"));

props.setProperty("bot1", "home_world", "nether")
     .thenCompose(ignored -> props.getProperty("bot1", "home_world"))
     .thenAccept(value -> value.ifPresent(System.out::println));
```

Single-property reads and writes accept a UUID or a name. Name lookups derive an offline player UUID, so you can access offline bots. Use `getProperties(name)` to read all values, `setProperties(uuid, values)` for batch writes, and `deleteProperty(name, key)` to remove a value. Use `findPlayersByProperty(key, value)` for reverse lookups. Check a registration with `registered(key)` and remove it with `unregister(key)`.

### Events

Bukkit dispatches join and quit events on the bot's region thread. The quit event fires after logout and before the manager removes the bot.

```java
@EventHandler
public void onBotJoin(BotJoinEvent event) {
    BotHandle bot = event.getBot();
}

@EventHandler
public void onBotQuit(BotQuitEvent event) {
    BotHandle bot = event.getBot();
}
```

## Configuration

The following defaults come from [config.yml](src/main/resources/config.yml). The plugin also creates `plugins/Tianbot-core/messages.yml` on first startup. Edit that file to customize the default Chinese messages.

```yaml
bot:
  default-ghostmode: true       # Applies to spawn and spawnBot(name)
  name-prefix: "[假人]"
  auto-save-interval-seconds: 300  # Set to 0 or less to disable periodic ghost saves

database:
  file: bots.db

authme:
  enabled: true
  auto-register: true
  password: "TianBot_AutoRegister"

script:
  max-burst-per-tick: 128       # Limit on immediate actions per tick

prevent-kicking:
  mode: ON_SPAWNING
  spawn-protection-ticks: 20
  ignore-reasons:
    - "failed to inject into a channel"
    - "login timeout"
    - "登录超时"
```

An explicit `ghost` argument to `spawnBot` overrides `default-ghostmode`. For kick protection, `ON_SPAWNING` covers the initial protection window, `NEVER` disables mode-based protection, and `ALWAYS` also blocks manual `/kick` commands. Reason keywords match case-insensitively and can suppress kicks outside the spawn window.

## Storage and player saves

- **Properties.** SQLite uses write-ahead logging and the `bot_properties` and `bot_custom_properties` tables. A single worker (`TianBot-Sqlite`) handles asynchronous writes. If initialization fails, the plugin keeps running. Reads return empty results and writes fail.
- **Visible bots.** The server saves these through its normal player save process.
- **Ghost bots.** The plugin staggers periodic saves around the configured interval (five minutes by default). It also attempts to save on plugin disable and server shutdown.
- **Player data.** Saves include statistics and advancements. Failed saves log a warning without interrupting the tick. On spawn, the plugin resets nonpositive movement speeds to the default and logs a warning.

## Source layout

Under [src/main/java/xyz/ororigin/tianbot](src/main/java/xyz/ororigin/tianbot) you will find the following components.

| Path | Responsibility |
| --- | --- |
| `TianBotPlugin.java` | Startup, Folia detection, and service registration |
| `api/` and `api/event/` | Public interfaces and bot events |
| `service/` | Bot and property service implementations |
| `bot/` and `bot/fakes/` | Bot lifecycle, visibility, and simulated connections |
| `bot/action/` | Action queue, action modules, and JSON script parser |
| `command/` | Brigadier commands and argument completion |
| `data/` | SQLite storage and property registry |
| `utils/` | Localization, compatibility, and thread scheduling |

## License and maintenance

TianBot-core is available under the [MIT License](LICENSE). Updates may be infrequent. Feel free to fork, modify, and redistribute the project under the license terms.

> This README was written with AI assistance and may contain omissions.
