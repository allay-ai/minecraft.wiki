# Architecture

## How a question flows

1. A player asks. The plugin opens a stream to the backend, `POST /api/v2/chat`, and shows the live status.
2. When the model needs something from the game, the backend sends a tool call.
3. The plugin runs the tool on the server thread and posts the result back.
4. The answer streams into the chat, with buttons.

The protocol is [docs/protocol-v2.md](https://github.com/allay-ai/server/blob/master/docs/protocol-v2.md) in Allay Server. Change both sides together. When a backend has no v2, the plugin falls back to v1.

## Two modules

- **`core`** holds everything that doesn't touch a game platform: the whole flow of a question (`Handler`, the live status, buttons in answers), the commands (`Commands`), chat mode, languages, billing, memory, privacy and consent, quotas, the automation agents' wakes (`Agents`), the tools that need no world (`get_allay_guide`, `allay_settings`, the agents' own), the backend client, settings, items as the model reads them, the game's formulas, players' state on the backend (`PlayerData`) and the sealed files, goals, and the chest and inventory planners. It never imports `org.bukkit` or `net.minecraft`.
- **`spigot`** is the adapter for Spigot, Paper, and their forks. Its entry point `Zygote` builds the core's `Allay` from two pieces: `BukkitPlatform`, which wraps senders, chat lines, the scheduler, and sounds, and `SpigotGame`, the tools that read the world, goals' boss bars, deaths, marks, drafts, automation's work, and the chest windows. It then hands Bukkit's commands and events to the core.

## Porting to Fabric and NeoForge

A mod is a third and fourth adapter next to `spigot`, `fabric/` and `neoforge/`, built from the same version. Each brings:

1. **A `Platform`:** its logger, config folder (`config/allay/` on a dedicated server, the world's save in singleplayer), the jar's resources, a `Scheduler` on the server thread, players as `PlayerAudience`, the console, running a command as a player, vanish if a mod provides it, and `Line` drawn as the game's components (`Legacy` colors work through the game's own legacy parser).
2. **An `Allay.Game`:** its client tools with the same names, schemas, and results as on Bukkit, so the model can't tell where it runs; its tool context, built on the core's `ToolScope`; the buttons that reach into the world (`Clicks.Game`); its windows; `Effects`; and `loader` (`fabric` or `neoforge`) and `side`: `server`, `integrated` for a singleplayer or LAN world, `client` for a mod on a server without Allay.
3. **Its events:** login, join, quit, a change of the game's language, and chat, each to the core's piece that wants it, as `spigot/…/Events.kt` does.

What stays per platform is what touches the world: blocks, items, entities, containers, display entities, boss bars, and recipes. The integrations stay optional: GriefPrevention becomes a claims mod's API if one is there, PlaceholderAPI becomes Text Placeholder API on Fabric, and Plan its Fabric build. A license made in a player's own game becomes Solo (Allay Server 6.12): it answers one player.

## Rules the code keeps

- **Spigot API only**, so one jar runs on Spigot and Paper. The exception is windows (the consent notice and the age question): Paper has its own dialog API instead of Spigot's, so `spigot/src/paper/` draws them there, compiled against paper-api and loaded only on Paper.
- **Threads.** Bukkit calls happen on the server thread; network calls never do.
- **Privacy.** Tools see only the asker and the world around them. Other players reach the model only as the asker's locator bar shows them.
- **Operator tools** are checked three times: the registry offers them only to operators, the backend client refuses them for anyone else, and the tool checks `isOp()` once more. Automation agents never get them.
- **Chest changes** are planned in memory, checked, and written in one tick, or nothing moves.
- **Windows** only show pictures: every click, drag, and hopper move on them is cancelled.
- **Secrets.** The BYOK key and the license never reach the log or the chat.

The full map of files and every rule live in [CLAUDE.md](https://github.com/allay-ai/minecraft/blob/master/CLAUDE.md) in the repository.

**Next:** [Releasing](Releasing)
