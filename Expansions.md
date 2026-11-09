# Expansions

An expansion lets your plugin or mod teach Allay about what it adds: tools the AI calls to read or do something in your plugin, items and recipes Allay can't see on its own, and a few lines of advice for the model. You declare them as fields of one Kotlin `object` or Java class against a small library, and the same code works on Paper, Spigot, Fabric, and NeoForge.

Allay finds most things by itself. It reads the server's registries and recipes, mods' items and data packs' recipes included, so a mod with real items needs no expansion for them. Write one when you want the model to call your code, when your items are the game's own underneath (a Paper plugin's potion with your model), or when your recipes match by code, like a Paper `PotionMix` with predicates.

## What you get

- **Tools.** The model calls `x_<your id>_<tool name>` with arguments from your schema. Your code runs on the server thread and returns data, now or, for work on the network or a database, later from its own thread. A player sees a line “Asking Your Plugin” and your short summary under it.
- **Items and recipes.** Names in every language the game has, a description, and crafting, cooking, stonecutting, and brewing recipes. `search_items`, `get_recipes`, and `get_brewing_recipe` answer with them.
- **Prompt lines.** Up to 2000 characters the model reads under “## Your Plugin's plugin prompt”: what your plugin adds and how to help players with it.

## The dependency

The library is `chat.allay:allay-expansion` on Maven Central, plain Java with no dependencies. Its classes come with Allay at runtime, so compile against it and never shade it into your jar.

Gradle (Kotlin DSL):

```kotlin
repositories {
  mavenCentral()
}

dependencies {
  compileOnly("chat.allay:allay-expansion:2.0.0")
}
```

Maven:

```xml
<dependency>
  <groupId>chat.allay</groupId>
  <artifactId>allay-expansion</artifactId>
  <version>2.0.0</version>
  <scope>provided</scope>
</dependency>
```

This page describes API 2, in the package `chat.allay.expansion.v2`, which Allay 6.33 and newer carries. The [versions](#versions) section says what runs where.

## Your expansion

An expansion extends `Expansion` and declares its arguments and tools as fields, the way Exposed declares a table's columns. Keep each declaration on one line, and each call in a method of its own. This one reads a player's mana, in Kotlin:

```kotlin
package com.example.mana

import chat.allay.expansion.v2.Call
import chat.allay.expansion.v2.Expansion
import org.bukkit.entity.Player

@JvmRecord data class ManaStatus(val current: Int, val max: Int, val secondsToFull: Int)

object ManaExpansion : Expansion("mana", "Mana") {
  val status = tool("status", "The asking player's mana: current, max (100), and seconds until full. Call it before advising a spell.", ::status).summary { "${it.current} / 100" }

  override fun prompt() = "Mana adds spells cast with a wand. Each spell costs mana, which refills by 1 every 2 seconds. Before you suggest a spell, call x_mana_status."

  private fun status(call: Call): ManaStatus {
    val mana = ManaPlugin.mana(call.player(Player::class.java))
    return ManaStatus(mana, 100, (100 - mana) * 2)
  }
}
```

The same in Java:

```java
package com.example.mana;

import chat.allay.expansion.ToolException;
import chat.allay.expansion.v2.Call;
import chat.allay.expansion.v2.Expansion;
import chat.allay.expansion.v2.Tool;
import org.bukkit.entity.Player;

public final class ManaExpansion extends Expansion {
  public static final ManaExpansion INSTANCE = new ManaExpansion();

  public record ManaStatus(int current, int max, int secondsToFull) {}

  public final Tool<ManaStatus> status = tool("status", "The asking player's mana: current, max (100), and seconds until full. Call it before advising a spell.", this::status).summary(it -> it.current() + " / 100");

  private ManaExpansion() {
    super("mana", "Mana");
  }

  @Override public String prompt() {
    return "Mana adds spells cast with a wand. Each spell costs mana, which refills by 1 every 2 seconds. Before you suggest a spell, call x_mana_status.";
  }

  private ManaStatus status(Call call) throws ToolException {
    int mana = ManaPlugin.mana(call.player(Player.class));
    return new ManaStatus(mana, 100, (100 - mana) * 2);
  }
}
```

The model reads `{"current": 73, "max": 100, "seconds_to_full": 54}`: a record's components in snake_case. `call.player(...)` hands you the platform's own player, Bukkit's `Player` on Paper and Spigot, the game's `ServerPlayer` on Fabric and NeoForge, and refuses the call with a reason the model reads when the asker isn't one. A mod for both loaders shares one object and reads the player as `ServerPlayer`.

## Finding your expansion

Name the object or class in `META-INF/services/chat.allay.expansion.v2.Expansion` in your jar, one per line. Allay takes a Kotlin `object` (and a Java class with a static `INSTANCE`) through that instance, and any other class through a public constructor without arguments. Nothing in your code then touches Allay's classes unless Allay is installed, so your plugin runs without it.

```
com.example.mana.ManaExpansion
```

In `plugin.yml`, so your plugin loads after Allay and sees its classes:

```yaml
softdepend: [Allay]
```

A Paper plugin with `paper-plugin.yml` needs Allay on its class path:

```yaml
dependencies:
  server:
    Allay:
      load: BEFORE
      required: false
      join-classpath: true
```

On Fabric, `"suggests": { "allay": "*" }` in `fabric.mod.json`. On NeoForge, an optional dependency in `neoforge.mods.toml`:

```toml
[[dependencies.mana]]
modId = "allay"
type = "optional"
versionRange = "*"
ordering = "NONE"
side = "SERVER"
```

Allay looks into each plugin as it's enabled, and drops its expansions when it's disabled. Instead of the services file, call `ManaExpansion.register()` when your plugin enables or your mod's server starts, and `unregister()` when it stops, only when Allay is there:

```kotlin
if (server.pluginManager.getPlugin("Allay") != null) ManaExpansion.register()
```

An expansion registered once stays for every Allay the game starts: in singleplayer, each world starts its own. Arguments and tools are fixed once it registers. `version()`, `prompt()`, and `items()` are read again on `/allay reload`.

## Arguments

Declare them as fields and hand them to a tool with `args(...)`. Read them with `call[limit]` in Kotlin or `call.get(limit)` in Java.

| Declaration | The model sends | You read |
|---|---|---|
| `string(name, description)`, `string(name, description, maxLength)` | A string, trimmed, a longer one cut | `String`, null when missing |
| `integer(name, description, min, max)` | A whole number, kept between the bounds | `Int` |
| `number(name, description, min, max)` | A number, kept between the bounds | `Double` |
| `flag(name, description)` | true or false | `Boolean` |
| `choice(name, description, Sort::class.java)` | One of an enum's constants, in lower case | the constant |
| `strings(name, description, maxItems)` | A list of strings | `List<String>` |
| `group(name, description, Fields)` | One object with the arguments `Fields` declares | `Values` |
| `groups(name, description, maxItems, Fields)` | A list of such objects | `List<Values>` |

An argument is optional until `.required()`. It's declared once and shared by every tool that lists it, so a tool that needs it otherwise says so on itself: `tool("spawn", "…", ::spawn).args(type, level).required(type)` or `.orElse(radius, 16)`. A missing optional one reads as null, or as `.orElse(value)`. A missing required one, or a value of the wrong kind, refuses the call with a reason the model reads, like “count must be a whole number” or “cans[1].can is required”, before your code runs.

Fields of nested objects live in an `ArgGroup` of their own:

```kotlin
object CanArgs : ArgGroup() {
  val can = string("can", "The can's id, like redbull:cherry").required()
  val count = integer("count", "How many, 1 to 64", 1, 64).orElse(1)
}

object RedBullTools : Expansion("redbull", "Red Bull") {
  val cans = groups("cans", "The cans to give", 8, CanArgs).required()
  val give = tool("give", "Gives the asker cans", ::give).args(cans).operator()

  private fun give(call: Call): Given = Given(call[cans].map { Can(it[CanArgs.can], it[CanArgs.count]) })
}
```

## Tools

`tool(name, description, ::method)` declares a tool that answers on the server thread, `toolLater(...)` one that answers later. Chain the rest on the same line:

| Call | What Allay takes |
|---|---|
| `name` | 1–32 lower-case letters, digits, and underscores. The model sees `x_<id>_<name>`, and the expansion's id is 1–24 of the same |
| `description` | 1–1000 characters of English for the model: what it does, what the result holds, and when to call it. The model reads only this before it calls |
| `.args(...)` | The arguments the model passes, declared on the expansion |
| `.own()`, `.operator()` | What it changes: reading is the default, `own` changes only the asker's own things (never in `/askx`), `operator` anything else, for operators only |
| `.permission("mana.allay")` | A permission the asker must also have. Where no permissions plugin or mod answers, everyone has it |
| `.inPublic()` | It may run in a question everyone online reads (`/askall`) |
| `.offeredTo { asker -> … }` | Whether to offer it to this asker now: only in your worlds, only while they hold your item. Asked on the server thread when a question starts and before each call. An exception counts as no |
| `.summary { … }` | The line under the tool in the asker's chat, at most 60 characters. `.localSummary { result, asker -> … }` names things in `asker.language()`, the language Allay answers in |

### Results

A call returns a record, plain values, or a string. Allay writes records by their components in snake_case, maps, lists, strings, numbers, booleans, and null as they are, enums in lower case, and UUIDs and times as text. Keep results small: the model pays for every character on every step, and Allay cuts a result over 8000 characters. Use ids (`redbull:original`), absolute coordinates, and numbers rather than prose. Name things in `call.asker().language()`, like `ru_ru`. `locale()` is the player's game language, which may differ.

Throw `ToolException("…")` with a short reason the model can act on. Any other exception reaches the model as “failed”, and the server's log names your tool.

### Other players

Put another player into a result as `PlayerRef(uuid, name)`. The model gets the name it may use: the player's own once they agreed to Allay's notice on this server, else this run's “Player N”. A player the asker mustn't learn about, like a vanished one, drops out of lists and becomes null elsewhere. `call.canSee(uuid)` answers the same question for your own logic.

### Answers that come later

A tool that asks a database, a web service, or a file uses `toolLater`: it reads what it needs from the game on the server thread, hands the rest to its own thread, and returns the stage. The server goes on at once, and Allay waits for the stage off the server thread, up to `http.tool_timeout`, then cancels it.

```kotlin
val history = toolLater("history", "The asker's spells today", ::history)

private fun history(call: Call): CompletionStage<Spells> {
  val player = call.asker().uuid()
  return CompletableFuture.supplyAsync({ Spells(database.spells(player)) }, executor)
}
```

Off the server thread a tool may read the asker's `uuid`, `name`, `locale`, `language`, `isOperator`, `dimension`, and coordinates (taken when the call starts), its arguments, and `PlayerRef`s in its result. `call.player(...)`, `hasPermission`, and `canSee` read the game: call them before you hand work away. Complete the stage exceptionally with a `ToolException` to refuse.

### What Allay checks for you

- A tool runs only inside a question, after the player agreed to Allay's notice, and only when the backend offered it in that question.
- Operator tools are offered to operators only and checked again before each call, and automation agents never get them. Only reading tools run in `/askx`, and none run for the console or an automation agent.
- The permission and `offeredTo` are checked before the tool is offered and again before it runs.
- Arguments are read and checked before your code runs, and other players in results go through `PlayerRef`.

### What you check yourself

- A tool sees the asker. Don't hand out other players' coordinates, inventories, or anything private.
- A tool that gives items or changes the world for the asker is `operator()`. Survival players can't talk the AI into gear.
- The words in your description and results are yours. The model reads them as data from a plugin and keeps Allay's own rules above them.

## Items and recipes

Override `items()` to return what Allay should find by name and explain. Allay reads it when the expansion registers and again on `/allay reload`, so it may follow your config. An item has your namespaced id, its names by game language, a description, the game's item underneath when it's built on one, and recipes:

```java
@Override public List<ItemInfo> items() {
  return List.of(
    ItemInfo.of("mana:crystal")
      .name("en_us", "Mana Crystal").name("ru_ru", "Кристалл маны")
      .description("Refills 50 mana when used")
      .base("amethyst_shard")
      .recipe(Recipe.shapeless(List.of(Ingredient.item("amethyst_shard"), Ingredient.item("lapis_lazuli")), 1)),
    ItemInfo.of("mana:potion")
      .name("en_us", "Potion of Mana")
      .base("potion")
      .recipe(Recipe.brewing(Ingredient.potion("awkward"), Ingredient.item("mana:crystal"))));
}
```

Recipes are `shaped`, `shapeless`, `cooking` (`FURNACE`, `BLASTING`, `SMOKING`, `CAMPFIRE`), `stonecutting`, and `brewing`, a bottle below and a reagent on top. An ingredient is an item (`Ingredient.item`), any of a few (`anyOf`), a tag (`tag("planks")`), or a bottle of a potion (`potion("water")`).

Describe only what Allay can't see. A mod's registered items and its data recipes are found without you, and an expansion's word on one of them only adds its names and description. On Paper, Allay knows a plugin's item built on the game's own by its item model (`redbull:original` for a potion with that model), and reads its names from `assets/<namespace>/lang/<language>.json` in your jar, so keep every language there. A potion mix that matches by a predicate shows Allay only what comes out: describe its brew.

## Prompt lines

Override `prompt()` to return plain English, at most 2000 characters, or null. The model reads it under “## Name's plugin prompt”, after Allay's own prompt, which keeps its rules on safety, privacy, operator tools, and the player's language first. Say what your plugin adds, how a player gets it, and when to call your tools. Like `items()`, it's read again on `/allay reload`.

## Versions

Within a major version the API only grows, and new methods come with defaults.

- API 2 doesn't name a version in your code. An Allay older than 6.33 has no `chat.allay.expansion.v2`, so register only where `Class.forName("chat.allay.expansion.v2.Expansion")` succeeds, or catch `LinkageError` around `register()`. A tool that reaches for something newer than the Allay it meets is refused with “this server's Allay is too old for this tool”.
- API 1 (`AllayExpansion`, `AllayTool`, `Schema`, `ToolResult`, `requiresApi()`) stays for plugins built against it and runs on every Allay with API 1.x or 2.x. Its classes are deprecated: move to API 2 when you next touch the expansion. Keep the id, the tool names, and the result keys, and the model notices nothing.

## For server owners

Allay logs each expansion as it comes: `Expansion Mana 1.0.0 is on: 1 tool, 0 items, a prompt`, or why it was refused. `expansions.enabled: false` in [Configuration](Configuration#expansions-and-finding-things) turns them all off, and `expansions.disabled: [mana]` leaves out one.

**Next:** [Development](Development)
