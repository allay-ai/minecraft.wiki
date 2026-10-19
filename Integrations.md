# Integrations

Allay works alone. Each plugin below is optional. With it installed, Allay does more.

## GriefPrevention

With [GriefPrevention](https://modrinth.com/plugin/griefprevention), Allay respects claims:

- **Containers** reach Allay, glow, and take part in automation only when the asker could open them: outside a claim, or with container trust in it.
- **Redstone and drafts** read the world only where the asker may build: outside claims, or with build trust.

Without GriefPrevention, every container counts. Either way, an unopened structure chest never does, since Paper's anti-xray hides it.

## PlaceholderAPI

With [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi), Allay adds placeholders for TAB, scoreboards, and other plugins:

| Placeholder | What it shows |
|---|---|
| `%allay_chat_mode%` | Whether the player's chat mode is on, as PlaceholderAPI's true or false |
| `%allay_thinking%` | Whether Allay is answering the player right now |
| `%allay_goals%` | How many goals the player has |
| `%allay_language%` | The language Allay talks to the player in, like `ru` |

The other way round, `{papi:name}` in any text in `lang/` shows `%name%` for the player the message is about: the reader for most messages, the asker in a question or answer everyone sees. So `{papi:luckperms_prefix}{player}` puts the asker's rank in front of their name.

Allay fills only the tags the text itself holds: a `%` or a `{papi:…}` in a player's question or in an answer stays as written. Without PlaceholderAPI the tags show nothing.

## Plan

With [Plan](https://modrinth.com/plugin/plan), Allay adds its own block to Plan's pages:

- **Each player's page:** whether chat mode is on (also a column in the players table), the language Allay talks to them in, their goals with progress, and how many notes and waiting reminders they have.
- **The server's “Plugins Overview”:** who pays for the model, how many players use chat mode, and a pie of chat mode on and off. With a subscription, its plan, the paid-until date, and how much of the limit is used, as a percentage.

Plan's labels are in English, since its panel is for admins. Allay never shows a key, a license, or prices there. Graphs and statistics need Plan 5.9 or newer.

## Vanish plugins

A player hidden by SuperVanish, PremiumVanish, Essentials, or any plugin that marks them `vanished` stays hidden through Allay. For everyone but themself and operators, they drop out of:

- the online count;
- what Allay sees around a player;
- `/allay locale`.

Their `/askall` or `?` question stays private, with a line telling them why: everyone would read their name.

**Next:** [FAQ](FAQ)
