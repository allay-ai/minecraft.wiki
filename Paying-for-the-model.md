# Paying for the model

Every answer costs a little: providers charge for the AI model by the word. Your server pays one of three ways. `provider.mode` in `config.yml` picks between the first two.

## Your own key (`byok`)

Bring a key from [OpenRouter](https://openrouter.ai) or any other OpenAI-compatible API, and you pay the provider directly.

1. Fill in `provider` in `plugins/Allay/config.yml`:
   ```yaml
   provider:
     mode: byok
     byok:
       base_url: "https://openrouter.ai/api/v1"   # any OpenAI-compatible API
       api_key: "sk-or-v1-…"
       model: ""             # empty: the backend's default; it must be able to call tools
       search_model: ""      # empty: no web search; on OpenRouter, say, "perplexity/sonar"
   ```
2. Run `/allay reload`.
3. Run `/allay panel`. Its chest shows the API, the models, the key with all but its ends hidden, and what the key spent this month and in all, in US dollars, as the server counted it.

Allay looks into the game through tools, so a model that can’t call them won’t work. When a question fails, the note under it tells an operator what to change.

On `allay.chat` your own key costs nothing extra, up to 20 questions a minute and 2000 a day per server. Since 6.0 `allay.chat` still wants to know which server asks: on the first question Allay gets a free license as the server’s identity and keeps it in `license.key`. It pays for nothing, and **Open the server control panel** in `/allay panel` uses it. A key from before 5.0 in `http.custom_headers` (`X-OpenRouter-Token`) keeps working as your own OpenRouter key.

## A subscription (`hosted`, the default)

The backend answers on its own key and models, and you pay by card on `allay.chat` or in Telegram Stars.

### The trial

On `allay.chat` a new server tries Allay for free before it pays: its first question starts a small trial budget for 7 days, enough for about 20 questions. Nothing to set up: install Allay and ask. `/allay panel` shows the trial’s bar like a plan’s, and when it ends. A server that already tried Allay from the same address shares that trial’s remainder and end instead of starting a new one, so reinstalling doesn’t bring a new trial. A new server under the same name and MOTD as one that had a trial gets no trial at all, since anyone can copy those from a server list. If that’s a mistake, ask support for a trial of your own.

When the trial is spent or over, players read that it ended, and admins get **[Subscribe]** under it. When very many servers try Allay at once, a new trial may wait: players then read when to look in again, in hours, and admins get the same button. Since 7.0 Allay sends the server’s `max-players` with its name and MOTD, which helps `allay.chat` recognise it.

### The panel

Since 7.0 everything about paying lives in one chest: run `/allay panel`. A server without a license gets one first, saved in `plugins/Allay/license.key`. The chest shows the plan or the trial, the date it’s paid until, and the limit as a bar in percent, with “+N %” for a bonus from your last plan and for top-ups. Under them sit **Choose a plan** (or **Change the plan**), **Top up the limit**, **Restore a purchase**, and **Open the server control panel**, the server’s own page on `allay.chat`.

No tile sells anything itself. Each brings a window with **Open** and **Copy**, shown only to you and never written to the log:

- **By card**: the link opens the server control panel with your pick, and Polar takes the payment. You need no Telegram.
- **Telegram Stars**: the link opens Telegram’s payment form at once, without a talk with the bot. Whoever pays becomes the server’s payer in Allay’s bot.

A plan sold both ways asks how to pay, the way you paid last first. For an operator in Russia or Belarus by IP only Stars show, since Polar takes no buyers there. Only the country’s two letters reach `allay.chat`. A link into the server control panel works once and for 10 minutes. After you sign in, a bookmark opens it for 7 days.

`allay.panel.view` sees the chest without the tiles that buy, and opens the server control panel read-only. The console gets the same lines and the panel’s link.

The server control panel is your server’s page in the browser, in English, Russian, or Spanish. It shows the plan and what the last day, week, and month used, usage by day, players with their bans, the license’s servers, the license with every way to buy, and who has the panel open. With `allay.admin` you block and unblock players on this server and clear a player’s conversation with Allay. Nobody there reads what players asked or what Allay answered. More in the backend’s wiki: [The server control panel](https://github.com/allay-ai/server/wiki/Admin-panel-and-settings#the-server-control-panel).

### Paying

1. Run `/allay panel` and press **Choose a plan**.
2. Pick a plan, then the card or Stars:

   | Plan | Price | Period |
   |---|---|---|
   | Week | 150 ⭐ | 7 days |
   | Month | 500 ⭐ or €7 by card | 30 days, renews by itself |
   | Year | 5000 ⭐ or €70 by card | 365 days for the price of 10 months: the whole year’s limit from day one, up to two months’ worth in each 30 days. By card it renews every year |
   | Advanced month | 1200 ⭐ or €19 by card | 30 days, renews by itself |
   | Advanced year | 10 000 ⭐ or €190 by card | 365 days, the whole year’s limit from day one, up to two months’ worth in each 30 days. By card it renews every year |

   Basic plans answer on the backend’s everyday model. Advanced plans think deeper on a stronger one, so the same money buys fewer questions ([Basic and Advanced](https://github.com/allay-ai/server/wiki/Who-pays-for-the-model#basic-and-advanced)).

   A card subscription stops in Polar’s portal, which the server control panel links to. Lost `license.key`? On the new server, **Restore a purchase** opens restoring in the server control panel: a card subscription moves by the payer’s email and the order’s ID from Polar’s customer portal (the invoice number doesn’t work), Stars through Allay’s bot.

3. Within moments `/allay panel` shows the plan, the date it’s paid until, and how much of this period’s limit is used.

### Changing the plan and topping up

While a plan runs, **Change the plan** lists the others with what the switch gives: “+N % to its limit from what’s left of yours” and the new limit against today’s. The new plan starts today, and what’s left of the old one becomes a bonus on top of it ([Allay Server’s rules](https://github.com/allay-ai/server/wiki/Who-pays-for-the-model#switching-plans)).

**Top up the limit** sells a one-off top-up for the running plan’s tier, each shown as “+N % to the limit”. It’s spent after the plan’s own limit, only while the plan runs, for up to 365 days, and doesn’t extend the plan.

Each plan has a usage limit per period. Allay checks the subscription every 5 minutes and tells operators online:

- when a payment comes in;
- when the limit passes 80% and 100%;
- three days before a subscription that doesn’t renew runs out, with a **[Renew]** button.

Allay remembers which of these notes operators already got in `subscription.json` in its folder, so a restart doesn’t repeat them.

When the subscription lapses, players get a short, friendly note instead of an answer, and operators also get a button that opens `/allay panel`. Paying again keeps the same license.

For 30 minutes after a payment link Allay checks every 20 seconds instead of every 5 minutes (since 7.0), so you hear of the payment within moments. Questions work again as soon as the payment lands, whatever the check says.

### When the limit runs low

Since 7.0 `allay.chat` tells the plugin after every answer how much of the limit is used. From 80% on, admins (and the owner of a singleplayer world) see a gray line under their answer, “Allay’s limit on this server is running out”, or “Allay’s trial … is running out” during the trial, with a green **[Subscribe]** that opens `/allay panel`. Each admin sees it at most once an hour; `ui.quota_tip_minutes` in `config.yml` changes that, and `0` turns it off. Players never see it.

### A network of servers

Behind BungeeCord or Velocity, one subscription can serve the whole network: copy the same `license.key` into Allay’s folder on every server (`plugins/Allay/`, or `config/allay/` for the mods). They share the plan’s limit, and `allay.chat` takes up to its per-license number of servers. Give each a `server.name` so the admin panel tells them apart. A server that should pay on its own gets a license of its own: delete its `license.key` and run `/allay panel` there.

⚠️ **Keep `license.key` to yourself.** Whoever has it uses your subscription. Allay writes it readable and writable only by the user the server runs as (`rw-------`), so other users on the machine can’t read it. Back it up with the server, but don’t share it or commit it to a public repository. It never goes into the log, and `config.yml` doesn’t hold it, so you can share your config when asking for help.

### Solo, for your own world

With the Fabric or NeoForge mod in your own game, a singleplayer world or a LAN world you host, `/allay panel` works without cheats and makes a Solo license. It answers you alone, with a smaller limit for a smaller price:

| Plan | Stars | Period |
|---|---|---|
| Solo week | 50 ⭐ | 7 days |
| Solo month | 150 ⭐ or €3 by card | 30 days, renews by itself |
| Solo year | 1500 ⭐ or €25 by card | 365 days, the whole year’s limit from day one, at most two months’ worth in each 30 days. By card it renews every year |
| Solo Advanced month | 400 ⭐ or €7 by card | 30 days, renews by itself |
| Solo Advanced year | 4000 ⭐ or €65 by card | 365 days, the whole year’s limit from day one, at most two months’ worth in each 30 days. By card it renews every year |

The license lives in `config/allay/license.key` of your game, so every world uses it. Whoever pays can hand it to another player once every 30 days, in the bot’s `/status` or on the License page of the server control panel. Another player in your LAN world gets a note that the license is taken.

## Your own backend

An [Allay Server](https://github.com/allay-ai/server) started with `SELFHOSTED=1` has no billing: it answers every plugin that sends its `PLUGIN_TOKEN` on its own key. Point `server.url` at it and put the token in `server.token`, as [Installation](Installation#your-own-backend-allay-server) shows, and there’s nothing to pay or link. `/allay panel` then shows whether the backend answers and its version, the models and the limits below by tier, what this month cost, **Reload** for whoever has `allay.reload`, and **Open the Allay panel**: its sign-in, the setup link while it has no account, or, under **Forgot the password?**, a recovery link.

## Limits per player

Whoever pays, you can cap what Allay spends.

1. Turn the quota on and set a monthly budget:
   ```yaml
   quota:
     enabled: true
     monthly_usd: 20.0
     daily: true          # the budget opens day by day: by the 10th, a third of it
     tiers:
       default: 1          # everyone
       vip: 3              # players with allay.quota.vip weigh three times as much
   ```
2. Give tiers with your permission plugin: `allay.quota.<tier>`, with any tier names you like.
3. Optionally give a tier its own model:
   ```yaml
   models:
     vip: "anthropic/claude-sonnet-5.5"   # players with allay.model.vip get this model
   ```
4. Run `/allay reload`.

### How the split works

Nobody books money they don’t use. A player’s limit is what’s open of the budget so far, times their weight, over the weights of everyone who asked this month:

- a VIP alone may use all of it;
- with one regular player around, it’s 75% and 25%;
- a third player makes it 60%, 20%, and 20%.

There’s no guarantee, only a fair split. A player with several tiers gets the biggest weight, and operators get the biggest there is. Whoever reaches their limit hears when more comes: tomorrow with `daily`, else next month. Spending lives in `plugins/Allay/quota.json`. Since 7.0 it counts with the quota off too, so `/allay panel` shows what a key or a backend of your own spent this month.

A weight that isn’t a number above 0 makes the config wrong. Allay then answers nobody, tells admins what’s wrong when they join, and asks players to talk to an admin.

A model by tier replaces `provider.byok.model`. A self-hosted backend honors it too, on its own key. With several model tiers, the first one in the list that the player has wins.

**Next:** [First steps](First-steps)
