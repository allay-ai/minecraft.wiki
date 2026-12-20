# Integrations

Allay works alone. Each plugin or mod below is optional. With it installed, Allay does more. The plugin for Spigot and Paper and the mods each have their own: [On Fabric](#on-fabric) and [On NeoForge](#on-neoforge) list the mods’.

## GriefPrevention

With [GriefPrevention](https://modrinth.com/plugin/griefprevention), Allay respects claims:

- **Containers** reach Allay, glow, and take part in automation only when the asker could open them: outside a claim, or with container trust in it.
- **Redstone** is read only where the asker may build: outside claims, or with build trust.

Without GriefPrevention, every container counts. Either way, an unopened structure chest never does, since Paper’s anti-xray hides it.

## PlaceholderAPI

With [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi), Allay adds placeholders for TAB, scoreboards, and other plugins:

| Placeholder | What it shows |
|---|---|
| `%allay_chat_mode%` | Whether the player’s chat mode is on, as PlaceholderAPI’s true or false |
| `%allay_thinking%` | Whether Allay is answering the player right now |
| `%allay_goals%` | How many goals the player has |
| `%allay_language%` | The language Allay talks to the player in, like `ru` |

The other way round, `{papi:name}` in any text in `lang/` shows `%name%` for the player the message is about: the reader for most messages, the asker in a question or answer everyone sees. So `{papi:luckperms_prefix}{player}` puts the asker’s rank in front of their name.

Allay fills only the tags the text itself holds: a `%` or a `{papi:…}` in a player’s question or in an answer stays as written. Without PlaceholderAPI the tags show nothing.

## Plan

With [Plan](https://modrinth.com/plugin/plan), Allay adds its own block to Plan’s pages:

- **Each player’s page:** whether chat mode is on (also a column in the players table), the language Allay talks to them in, their goals with progress, how many reminders they have waiting, and since 6.31 their questions by command (also a column), tokens read and written, and average and median answer times.
- **The server’s “Plugins Overview”:** who pays for the model, how many players use chat mode, a pie of chat mode on and off, and since 6.31 the same question, token, and answer time numbers for everyone. With a subscription, its plan, the paid-until date, and how much of the limit is used, as a percentage.

Plan’s labels are in English, since its panel is for admins. Allay never shows a key or a license there. Since 6.31 it shows what the model cost, in US dollars, for the server and each player. Graphs and statistics need Plan 5.9 or newer.

## WorldAPI

With [WorldAPI](https://modrinth.com/plugin/worldapi) 4.5 or newer, Allay shares its numbers at `/api/v1/extensions/allay/` (since 6.31, with WorldAPI 3.4 or newer until 6.32). `GET /api/v1/extensions` lists each path’s parameters and the shape of a leaderboard. It keeps them in `usage.json`, and erasing a player’s data erases theirs.

| Path | What it gives |
|---|---|
| `stats` | All-time questions, by command too (`ask`, `askall`, `askx`), answers, tokens read and written, average and median seconds from asking to the last word, and how many players asked |
| `players` | Players by questions asked, each with the same numbers, with `?limit=1..500` (50 by default) |
| `players/{player}` | One player’s numbers, by UUID or name |
| `leaderboards/{board}` | `questions`, `input_tokens`, or `output_tokens`, shaped as WorldAPI’s own leaderboards, with `?limit=1..500` (50 by default) |

Every path is public. Cost in US dollars shows only to tokens with `players:private`, also as the `cost` board. Each release carries `allay.json`, a Grafana dashboard over these paths: import it and pick an [Infinity](https://grafana.com/grafana/plugins/yesoreyeram-infinity-datasource/) data source whose URL is your WorldAPI’s `/api/v1`.

## bStats

The plugin for Spigot and Paper reports to [bStats](https://bstats.org) (since 6.31): players’ languages and how Allay picked them, hosted or byok and whose API, allay.chat or a backend of your own, and questions, tokens, cost, and answer times. `metrics: false` in `config.yml` or bStats’ own `plugins/bStats/config.yml` turns it off. The mods don’t report.

## Vanish plugins

A player hidden by SuperVanish, PremiumVanish, Essentials, or any plugin that marks them `vanished` stays hidden through Allay. For everyone but themself and operators, they drop out of:

- the online count,
- what Allay sees around a player,
- `/allay locale`.

Their `/askall` or `?` question stays private, with a line telling them why: everyone would read their name.

## On Fabric

The mod works with these mods, each optional:

- **Claims: [Flan](https://modrinth.com/mod/flan), [Open Parties and Claims](https://modrinth.com/mod/open-parties-and-claims), and any claims mod behind [Common Protection API](https://github.com/Patbox/common-protection-api)**, like GOML. They play GriefPrevention’s part: containers need the right to open containers in a claim, redstone the right to build. On a dedicated server the game’s spawn protection counts for building too. [Open Parties and Claims](https://modrinth.com/mod/open-parties-and-claims) counts the same way, through its own check of a hand on the block. Without one, nothing is claimed, and an unopened structure chest still stays closed.
- **[Text Placeholder API](https://modrinth.com/mod/placeholder-api)** plays PlaceholderAPI’s part. Allay adds `%allay:chat_mode%`, `%allay:thinking%`, `%allay:goals%`, and `%allay:language%`, with the same values, chat mode and thinking as `yes` or `no`. `{papi:…}` in `lang/` takes Text Placeholder API’s ids, like `{papi:player:name}`. A name without a colon reads its first `_` as one, so `{papi:player_name}` works too.
- **[Plan](https://modrinth.com/plugin/plan)** for Fabric shows the same block as on Bukkit, since 7.0 with the questions, tokens, cost, and answer times too.
- **[LuckPerms](https://modrinth.com/mod/luckperms)**, or any mod behind fabric-permissions-api, gives Allay’s permissions as on Bukkit. Without one, operators (level 2) get everything and everyone else what the plugin gives by default. The owner of a singleplayer world also links and reloads.
- **[Vanish](https://modrinth.com/mod/vanish)** hides a vanished player through Allay as the vanish plugins do. Without it, nobody is vanished.

## On NeoForge

The mod works with these mods, each optional. What each does matches [On Fabric](#on-fabric):

- **Claims: [Flan](https://modrinth.com/mod/flan) and [Open Parties and Claims](https://modrinth.com/mod/open-parties-and-claims).** Common Protection API has no NeoForge build, so GOML and other mods behind it aren’t seen.
- **[Placeholder API NeoForge](https://modrinth.com/mod/placeholder-api-neoforge)**, the NeoForge port of Text Placeholder API, with the same `%allay:…%` and `{papi:…}`.
- **[LuckPerms](https://modrinth.com/mod/luckperms)**, or any mod behind NeoForge’s own PermissionAPI. NeoForge asks only about permissions named when the server starts: Allay names all of its own and the tiers in `quota.tiers` and `models`, so a tier you add to `config.yml` reaches LuckPerms after a restart. Without a permissions mod, it’s as on Fabric.
- **[Vanishmod](https://modrinth.com/mod/vanishmod)** hides a vanished player through Allay. Without it, nobody is vanished.

Not there yet, since these have no NeoForge build for 26.3 on Modrinth:

- **Plan:** no NeoForge build at all, so Allay’s block in Plan is Bukkit and Fabric only.
- **FTB Chunks:** not on Modrinth, so use Flan or Open Parties and Claims for claims.

**Next:** [FAQ](FAQ)
