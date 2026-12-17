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
3. Run `/allay status`. It shows the API, the models, and the key with all but its ends hidden.

Allay looks into the game through tools, so a model that can’t call them won’t work. When a question fails, the note under it tells an operator what to change.

On `allay.chat` your own key costs nothing extra, up to 20 questions a minute and 2000 a day per server. Since 6.0 `allay.chat` still wants to know which server asks: on the first question Allay gets a free license as the server’s identity and keeps it in `license.key`. It pays for nothing, and `/allay status` shows it. A key from before 5.0 in `http.custom_headers` (`X-OpenRouter-Token`) keeps working as your own OpenRouter key.

## A subscription (`hosted`, the default)

The backend answers on its own key and models, and you pay by card on `allay.chat` or in Telegram Stars.

### The trial

On `allay.chat` a new server tries Allay for free before it pays: its first question starts a small trial budget for 7 days. Nothing to set up: install Allay and ask. `/allay status` shows the trial’s bar like a plan’s. A server that already tried Allay, from the same address or under the same name and MOTD, shares that trial’s remainder and end instead of starting a new one, so reinstalling doesn’t bring a new trial.

When the trial is spent or over, players read that it ended, and admins get **[Subscribe]** under it. When very many servers try Allay at once, a new trial may wait: players then read when to look in again, in hours, and admins get the same button. Since 7.0 Allay sends the server’s player count with its name and MOTD, which helps `allay.chat` recognise it.

### Paying

1. Run `/allay link`. The plugin gets a license, saves it in `plugins/Allay/license.key`, and shows a button with the link, and the console gets the plain link. With Allay Server 7.0 the link opens your server’s pay page on `allay.chat`: it works for 24 hours however often you open it, and the next `/allay link` replaces it. Before 6.37 it opened the Telegram bot and worked once.
2. The page shows the server, its trial or plan, the limit used, and every server on the license. Pay a month or a year by card through Polar, without Telegram, or press **Pay with Stars** and pay in the bot:

   | Plan | Price | Period |
   |---|---|---|
   | Week | 150 ⭐ | 7 days |
   | Month | 500 ⭐ or €7 by card | 30 days, renews by itself |
   | Year | 5000 ⭐ or €70 by card | 365 days for the price of 10 months: the whole year’s limit from day one, up to two months’ worth in each 30 days. By card it renews every year |

   A card subscription stops in Polar’s portal, which the page links to. Lost `license.key`? On the new link’s page, **I already have a subscription** moves a card subscription to the new license by the email and the order number from Polar’s receipt.

3. Run `/allay status`. It shows the plan, the date it’s paid until, and a bar of how much of this period’s limit is used.

Each plan has a usage limit per period. Allay checks the subscription every 5 minutes and tells operators online:

- when a payment comes in;
- when the limit passes 80% and 100%;
- three days before a subscription that doesn’t renew runs out, with a **[Renew]** button.

When the subscription lapses, players get a short, friendly note instead of an answer, and operators also get a link to pay. To pay again, run `/allay link`: it keeps the same license.

For 30 minutes after `/allay link` Allay checks every 20 seconds instead of every 5 minutes (since 7.0), so you hear of the payment within moments. Questions work again as soon as the payment lands, whatever the check says.

### When the limit runs low

Since 7.0 `allay.chat` tells the plugin after every answer how much of the limit is used. From 80% on, admins (and the owner of a singleplayer world) see a gray line under their answer, “Allay’s limit on this server is running out”, or “Allay’s trial … is running out” during the trial, with a green **[Subscribe]** that runs `/allay link`. Each admin sees it at most once an hour; `ui.quota_tip_minutes` in `config.yml` changes that, and `0` turns it off. Players never see it.

### A network of servers

Behind BungeeCord or Velocity, one subscription can serve the whole network: copy the same `license.key` into Allay’s folder on every server (`plugins/Allay/`, or `config/allay/` for the mods). They share the plan’s limit, and `allay.chat` takes up to its per-license number of servers. Give each a `server.name` so the admin panel tells them apart. A server that should pay on its own gets a license of its own: delete its `license.key` and run `/allay link` there.

⚠️ **Keep `license.key` to yourself.** Whoever has it uses your subscription. Back it up with the server, but don’t share it or commit it to a public repository. It never goes into the log, and `config.yml` doesn’t hold it, so you can share your config when asking for help.

### Solo, for your own world

With the Fabric or NeoForge mod in your own game, a singleplayer world or a LAN world you host, `/allay link` works without cheats and makes a Solo license. It answers you alone, with a smaller limit for a smaller price:

| Plan | Stars | Period |
|---|---|---|
| Solo week | 50 ⭐ | 7 days |
| Solo month | 150 ⭐ | 30 days, renews by itself |
| Solo year | 1500 ⭐ | 365 days, the whole year’s limit from day one, at most two months’ worth in each 30 days |

The license lives in `config/allay/license.key` of your game, so every world uses it. Whoever pays can hand it to another player in the bot’s `/status` once every 30 days. Another player in your LAN world gets a note that the license is taken.

## Your own backend

An [Allay Server](https://github.com/allay-ai/server) started with `SELFHOSTED=1` has no billing: it answers every plugin that sends its `PLUGIN_TOKEN` on its own key. Point `server.url` at it and put the token in `server.token`, as [Installation](Installation#your-own-backend-allay-server) shows, and there’s nothing to pay or link. `/allay status` says so.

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

There’s no guarantee, only a fair split. A player with several tiers gets the biggest weight, and operators get the biggest there is. Whoever reaches their limit hears when more comes: tomorrow with `daily`, else next month. Spending lives in `plugins/Allay/quota.json`.

A weight that isn’t a number above 0 makes the config wrong. Allay then answers nobody, tells admins what’s wrong when they join, and asks players to talk to an admin.

A model by tier replaces `provider.byok.model`. A self-hosted backend honors it too, on its own key. With several model tiers, the first one in the list that the player has wins.

**Next:** [First steps](First-steps)
