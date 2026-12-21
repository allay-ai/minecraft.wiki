# FAQ

## Allay doesn’t answer. What now?

Ask as an operator: the hint under the error says what to fix. Then:

1. Run `/allay panel`. It shows whether a key, a subscription, or a self-hosted backend serves the server.
2. With your own key, check that the model can call tools. Allay looks into the game through tools, so a model without them won’t work.
3. With a subscription, check that it’s paid and under its limit. `/allay panel` pays again with the same license.
4. With your own backend, check `server.url`, that the backend runs with `SELFHOSTED=1`, and that `server.token` matches its `PLUGIN_TOKEN`. Allay Server 6.0 refuses a plugin without it.

When the backend restarts or the connection drops, Allay keeps reconnecting for `http.reconnect_seconds` (4 minutes by default). After a few failed tries the asker reads that the Allay server isn’t answering yet, with **[Cancel]**, and the answer comes by itself once it’s back. See [Configuration](Configuration).

## Players get “Allay is set up wrong on this server”

The quota config is wrong: a weight in `quota.tiers` isn’t a number above 0. Admins see what’s wrong when they join. See [Paying for the model](Paying-for-the-model#limits-per-player).

## Can a regular player get items through Allay?

No. Tools that give items or change the world go to operators only, and the plugin checks three times. Automation agents only move a player’s own things between containers they could open, and craft only from real ingredients. The one exception is **[Take the book]**: the written book with Allay’s own long answer, once per book.

## What does Allay know about other players?

Only what the asker’s locator bar shows: a name, a distance, and a direction. Never their coordinates or inventories. Whoever hides from the bar by crouching, a pumpkin, or invisibility is hidden from Allay too, and vanished players stay hidden. See [Integrations](Integrations#vanish-plugins).

## Is my key or license safe?

Neither ever goes to the log or into chat, and `/allay panel` shows a key masked. `license.key` stays out of `config.yml`, so you can share your config when asking for help. Don’t share `license.key` itself: whoever has it uses your subscription. `server.token` is a secret too: blank it before you share the config. The key and the token go only to the backend’s own address, never along a redirect to another one.

## What does Allay keep about players?

Since 6.7 everything lives on the backend, per server. On allay.chat these are encrypted: each player’s conversation for 30 days after their last question; what it remembers, places included, their settings, time zone, goals, and deaths until they delete them or a year after their last question; records of questions for 30 days, to fix errors. Not encrypted, for 2 years: the numbers of their questions, their agreement, and their name, UUID, and operator status for the backend’s admin panel unless they turn on full privacy (`/allay privacy full on`), which leaves only a pseudonym. Encrypted backups keep all of it up to 12 months, and every question goes through OpenRouter in the USA to the AI provider that writes the answer. The server itself keeps no player data, only sealed lists of who agreed (`consented.bin`) and who said they’re too young (`ages.bin`). Other servers never see any of it. `/allay privacy` tells a player the same, `/allay privacy export` gives them a 24-hour download link, and `/allay privacy erase` erases it. An admin does the same for a player on request with `/allay privacy export|erase <player>`. Allay 6.6 and older kept settings, notes, goals, and deaths in files on the server. The backend’s [Security and privacy](https://github.com/allay-ai/server/wiki/Security-and-privacy) page has the details.

## Can players say no?

Yes. Before a player’s first question, Allay shows what it sends and keeps, and where, in a window, and asks them to agree. Until they do, nothing about them reaches the backend and Allay doesn’t answer them. Allay looks up a joining player only when they’re on `consented.bin`. Since 6.7 the backend keeps the hash of the notice with the agreement, and a player is asked again, with what changed, when the notice or the privacy policy changes. First a player from the EU, the EEA, or the US (or from a country Allay doesn’t know) says their age in neutral bands. It must reach their country’s age of consent (the GDPR’s 13 to 16, 14 in Spain, COPPA’s 13 in the US, 16 when unknown), or Allay answers nothing, sends nothing, and asks again a year later. `/allay privacy withdraw` takes the agreement back and, since 6.7, erases what it covered. Players who didn’t agree reach the AI only as “Player 1”, “Player 2” when another player’s question mentions them. The backend keeps the agreement per server (Allay Server 6.1 and newer), so each player is asked once. `/allay privacy withdraw` takes it back. On allay.chat, the notice names the GDPR and Spain’s LOPDGDD and links the [privacy policy](https://allay.chat/privacy/). With your own backend it says that you keep the data. On a copy of allay.chat on another domain (since Allay 7.0) it promises nothing allay.chat promises: it says that whoever runs that backend keeps the data and answers for it. Link your policy in `privacy.policy_url`. `privacy.consent: false` turns the notice off with a backend of your own only, for servers that ask their players another way.

## A player gets the wrong language

Run `/allay locale <player>` to see why. Players behind a proxy or a relay get the relay’s country. The player can pick their own with `/allay language`. See [Languages](Languages).

## Why doesn’t the agent use my furnace?

It must be within `automation.radius` (32 blocks), in plain sight from where you stand or a step aside, and in a place you could open. When something doesn’t fit, the agent says why. See [Automation agents](Automation-agents#what-agents-may-touch).

## Does Allay run on Spigot?

Yes. It builds against the Spigot API, so it runs on Spigot, Paper, and their forks. Furnace experience goes to the player only on Paper. On Spigot it stays in the furnace.

## Where does Allay keep its data?

In `plugins/Allay/`: `config.yml`, `lang/`, `license.key`, `quota.json`, `server-id`, `geoip/`, `ages.bin` (players who said they’re too young, and when, sealed like the next one), `consented.bin` (the UUIDs of players who agreed, sealed with AES-256-GCM under a key derived from the license or `server.token`), and `pending.bin` (sealed the same way) when a shutdown couldn’t send players’ changes to the backend. Players’ settings, time zones, goals, memories with places, and deaths live on the backend since 6.7. `players.json`, `timezones.json`, `notes/`, `goals/`, `deaths/`, and `exports/` from 6.6 aren’t read anymore.
