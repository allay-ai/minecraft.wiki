# Languages

Each player reads Allay in their own language. English, Russian, Spanish, Portuguese, and German come bundled. Allay itself answers in the language of the question.

## How a player gets their language

1. **Their own choice.** A language picked with `/allay language <code>` or in the `/allay` window comes first. It stays with the player’s settings on the backend (in `players.json` before 6.7) until they pick `auto`.
2. **`ip`:** the country of the player’s IP address. `locales.countries` maps languages to country codes: Russia, Belarus, and Kazakhstan get Russian; Spain and Latin America get Spanish; Brazil and Portugal get Portuguese; Germany, Austria, and Switzerland get German.
3. **`client`:** the language set in the player’s game, when a file in `lang/` matches it.
4. **The default:** `locales.default`, English out of the box. The console reads it too.

`locales.sources` sets the order of steps 2 and 3, or drops one. `/allay locale <player>` shows an operator which step decided.

## The country database

The lookup needs no account and sends no address anywhere.

- On the first start, the plugin downloads DB-IP’s free country database (about 4 MB) into `plugins/Allay/geoip/`.
- It refreshes it every 30 days (`geoip.refresh_days`).
- Players who connect through a proxy or a relay show up with its address, so they get the relay’s country.

## Change a text

Everything a player reads lives in `plugins/Allay/lang/<language>.yml`: status verbs, tool lines, buttons, windows, errors.

1. Edit the line in each language you use.
2. Run `/allay reload`.

A key missing from a file comes from the default language, then from English. Since 6.29 a release’s new wording reaches your copy by itself, for every line you never changed: Allay keeps what each bundled file said in `lang/.bundled/` and compares. Lines you edited stay yours. A copy from before 6.29 keeps all its lines once more. From the next release on, the untouched ones follow. From 6.29 to 6.36 new wording reached a copy for one start only, and the next start took the old text for yours. Since 6.37 that no longer happens, but a copy that already fell back keeps its old texts: delete its file in `lang/` and run `/allay reload` (or restart) to get the new ones. An empty string turns a message off. Texts take `{name}` placeholders and `{papi:…}` tags, see [Integrations](Integrations#placeholderapi).

## Names of things

Item, potion, and recipe names in Allay’s answers (`search_items`, `get_recipes`, the anvil plan) come in the language Allay talks to the player in, the one they picked or the one their country gave them, not in their game’s language. A plugin’s or mod’s own language files count, so its items show translated when its jar ships those names. Languages other than English that the server doesn’t ship come from Mojang’s files (`catalog.download`, `catalog.languages` in [Configuration](Configuration#expansions-and-finding-things)).

## Add a language

1. Copy `lang/en.yml` to, say, `lang/it.yml`.
2. Translate it.
3. Add `it: [ IT, SM, VA ]` to `locales.countries`.
4. Run `/allay reload`.

**Next:** [Integrations](Integrations)
