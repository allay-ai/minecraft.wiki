# Commands and permissions

## Asking

| Command | Permission | What it does |
|---|---|---|
| `/ask <question>` | `allay.ask` | Asks Allay, and only you see the answer |
| `/askall <question>` | `allay.askall` | Asks in front of everyone: every player online sees the question and the answer |
| `/askx <what to do>` | `allay.askx` | Turns a request into commands and runs them as you, minus `blocked_commands` |

## `/allay` for players

| Command | Permission | What it does |
|---|---|---|
| `/allay` | `allay.ask` | Opens the settings window: chat mode and its tip, your time zone and language, memory, starting over, full privacy, and “My data”. Admins also get reload, the subscription, and, while nothing is paid, the payment link |
| `/allay chat [on\|off]` | `allay.chat` | Chat mode: what you write in chat goes to Allay. Without `on` or `off`, it switches |
| `/allay hints [on\|off]` | `allay.chat` | The tip about chat mode under answers |
| `/allay language [code\|auto]` | none | Picks the language Allay speaks to you, or `auto` to have it picked again. With no code, it opens a window to choose in. `/allay lang` works too |
| `/allay cancel` | `allay.ask` | Stops the question it’s working on. With none, it hides the way trail and the marks |
| `/allay new` | `allay.ask` | Starts the conversation over, but what Allay remembers about you stays |
| `/allay memory` | `allay.ask` | Opens the window of what Allay remembers about you: each memory with its place, the way there, and a button to forget it, plus buttons to add one (with your place, if you like) or forget all (Allay 6.9, a list in chat before). Since 6.28 (with Allay Server 6.27) pinned ones come first, tags filter the list, and a memory can be pinned and edited. The window runs `/allay memory add\|here <text>`, `show\|forget\|pin\|unpin\|edit <id>`, `tag <tag>`, and `clear`, which you can type too |
| `/allay privacy` | none | Opens the window of what Allay keeps about you on this server and for how long, with full privacy as a switch and buttons to download it, take your agreement back, or erase it all, each after a confirmation (Allay 6.9, text in chat before) |
| `/allay privacy export` | none | A link to download everything Allay keeps about you, good for 24 hours and shown only to you (Allay 6.7 with Allay Server 6.9) |
| `/allay privacy agree` | none | Agrees to the notice Allay shows before your first question (Allay Server 6.1 and newer). The notice’s **I agree** button runs it. Since 6.7 a player asked again after the notice changed agrees the same way |
| `/allay privacy review` | none | Opens the window with the age question or the notice again, after Escape closed it (Allay 6.8). The line Allay leaves in chat runs it |
| `/allay privacy age <band>` | none | The answer to “How old are you?”, which a player from the EU, the EEA, or the US, or from an unknown country, gets before the notice (Allay 6.7, everyone before 6.8): `under13`, `13`, `14-15`, `16-17`, or `18`. Its buttons run it. The band must reach the age of consent of the player’s country (13 to 16 in the EU, 14 in Spain, 13 in the US, 16 when unknown). Too young: Allay answers nothing, sends nothing, and asks again a year later |
| `/allay privacy withdraw` | none | Takes your agreement back, after a confirmation (Allay 6.9): Allay stops answering you, your agents stop, and since 6.7 (with Allay Server 6.9) what the agreement covered is erased: memories, places, deaths, settings, and the conversation. `/allay privacy erase` removes the rest |
| `/allay privacy full [on\|off]` | none | Full privacy: the backend’s admin panel knows you by a pseudonym instead of your name, UUID, and skin (Allay Server 6.5 and newer). Memories and the conversation work as before. Without `on` or `off` it says whether it’s on. The `/allay` window has the same switch |
| `/allay privacy erase` | none | Erases everything Allay keeps about you on this server, after a confirmation: memories, the conversation, your agents’ threads. Your questions stay only as anonymous numbers. Your agreement goes too, so Allay asks again |

Buttons in answers run `/allay do <id>`. An id works only for the player who got the button, and only for an hour, so typing it gets nobody anything.

## `/allay` for admins

| Command | Permission | What it does |
|---|---|---|
| `/allay panel` | `allay.admin` or `allay.panel.view` | Since 7.0, everything an operator needs in a chest. On `allay.chat`: the plan or the trial, the limit in percent, **Change the plan**, **Top up the limit**, **Restore a purchase**, and **Open the server control panel**. With your own key: the key, masked, the model, and what the key spent. On your own backend: whether it answers and its version, the models and the plugin’s limits, **Reload**, and **Open the Allay panel**. Payment links come in a window only you see. The console gets the same lines and a link. See [Paying for the model](Paying-for-the-model#the-panel) |
| `/allay reload` | `allay.reload` | Reloads the settings and the languages |
| `/allay status` | `allay.admin` | Who pays for the model, in a window for a player (Allay 6.9): your key, masked, or the subscription with its plan, paid-until date, and limit |
| `/allay link` | `allay.admin` | A link to the server’s pay page on `allay.chat`, by card or in Telegram Stars, valid for 24 hours (Allay Server 7.0; before it a one-time link to the Telegram bot) |
| `/allay locale [player]` | `allay.admin` | Which language a player reads Allay in, and why: their IP’s country, their game’s language, or the default |
| `/allay privacy export <player\|uuid>` | `allay.admin` | For a player who asks: a link to everything Allay keeps about them, good for 24 hours and shown only to you, to hand to them (Allay 6.7 with Allay Server 6.9, before it a file in `exports/`) |
| `/allay privacy erase <player\|uuid>` | `allay.admin` | For a player who asks to be forgotten: erases it all, as their own `/allay privacy erase` does. Only players this server has seen, or a UUID |
| `/allay chathistory reset` | `allay.admin` | Erases everything Allay keeps of this server’s chat for the chat history, the last 72 hours of every player, after `confirm`. The chat itself stays. Allay 6.38 with Allay Server 6.34 |
| `/allay init` | `allay.admin` | On a self-hosted backend (Allay Server 5.7+), a one-time link to its web admin panel, where you create the first account. Once the panel has one (Allay Server 5.10+), a link that sets a new password for a forgotten one. Either link works once, for 30 minutes, and goes only to you |

## Permissions

| Permission | Default | What it allows |
|---|---|---|
| `allay.ask` | everyone | `/ask` and `/allay`'s memory, windows, and cancel |
| `allay.askall` | everyone | `/askall` and `?` in chat mode |
| `allay.chat` | everyone | Chat mode and its tip |
| `allay.automation` | everyone | [Automation agents](Automation-agents) at all |
| `allay.automation.chests`, `.furnaces`, `.brewing`, `.crafting` | everyone | Each kind of agent, which also needs `allay.automation` |
| `allay.build` | everyone | [Builds](Builds): the preview and the builder |
| `allay.build.<tier>` | nobody | A tier of `building.tiers`, the first one held in the file’s order |
| `allay.build.unlimited` | operators | Builds past every tier’s size limits |
| `allay.askx` | operators | `/askx` and `!` in chat mode |
| `allay.askall.nocooldown` | operators | Asking everyone without the cooldown |
| `allay.reload` | operators | `/allay reload` |
| `allay.notify.updates` | operators | What’s new after an update, once, at the next join (Allay 6.39). The owner of a singleplayer or LAN world has it too. See [Installation](Installation#after-an-update) |
| `allay.admin` | operators | `/allay panel` with its purchases, `/allay status`, `link`, `locale`, and `init`, notes about the subscription, and the hint under an error that a payment or `config.yml` fixes |
| `allay.panel.view` | operators | `/allay panel` without purchases: the chest, and the server control panel read-only (Allay 7.0) |
| `allay.quota.<tier>` | nobody | A tier of `quota.tiers`, see [Paying for the model](Paying-for-the-model#limits-per-player) |
| `allay.model.<tier>` | nobody | A model of `models`, see [Paying for the model](Paying-for-the-model#limits-per-player) |

Tools that give items or change the world don’t need a permission: they go to operators only, by `isOp()`.

**Next:** [Configuration](Configuration)
