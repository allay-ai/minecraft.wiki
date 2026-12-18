# Installation

## What you need

- Spigot or Paper 26.3, or a fork of them, like Purpur, for the plugin. Or Fabric 26.3 with [Fabric API](https://modrinth.com/mod/fabric-api), or NeoForge 26.3, for the mod, on a dedicated server or in your own game.
- Java 25.
- An Allay backend. Allay talks to `https://allay.chat` out of the box. You can also run your own [Allay Server](https://github.com/allay-ai/server).
- Optional on Spigot and Paper: [GriefPrevention](https://modrinth.com/plugin/griefprevention), [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi), and [Plan](https://modrinth.com/plugin/plan). On Fabric: [Flan](https://modrinth.com/mod/flan) or another claims mod behind Common Protection API, [Text Placeholder API](https://modrinth.com/mod/placeholder-api), [LuckPerms](https://modrinth.com/mod/luckperms), [Plan](https://modrinth.com/plugin/plan), and [Vanish](https://modrinth.com/mod/vanish). On NeoForge: [Flan](https://modrinth.com/mod/flan) or [Open Parties and Claims](https://modrinth.com/mod/open-parties-and-claims), [Placeholder API NeoForge](https://modrinth.com/mod/placeholder-api-neoforge), [LuckPerms](https://modrinth.com/mod/luckperms), and [Vanishmod](https://modrinth.com/mod/vanishmod). See [Integrations](Integrations).

Every release is on [GitHub](https://github.com/allay-ai/minecraft/releases/latest). The plugin for Paper is also on [Hangar](https://hangar.papermc.io/MairwunNx/AllayAI), and the plugin and both mods go on Modrinth as [Allay AI](https://modrinth.com/project/allay-ai) once its review there ends.

## Install the plugin

### With Docker (recommended)

If your server runs in [itzg/minecraft-server](https://docker-minecraft-server.readthedocs.io), it fetches Allay itself. Give `PLUGINS` the jar’s address on allay.chat:

```yaml
services:
  minecraft:
    image: itzg/minecraft-server:java25
    environment:
      EULA: "TRUE"
      TYPE: PAPER
      VERSION: "26.3"
      PLUGINS: |
        https://allay.chat/download/allay-spigot.jar
    ports: ["25565:25565"]
    volumes: ["./data:/data"]
```

1. Start the stack with `docker compose up -d`.
2. To pin a version, add it to the name, like `https://allay.chat/download/allay-spigot-6.11.0.jar`.
3. To add the optional plugins, list them in `MODRINTH_PROJECTS`, one per line: `placeholderapi`, `griefprevention`, `plan`.

allay.chat hands over the jar from the GitHub release. The release’s own link doesn’t work here: GitHub answers it with a redirect whose headers are larger than the image’s downloader accepts ([itzg/mc-image-helper#913](https://github.com/itzg/mc-image-helper/issues/913)).

### By hand

1. Download [`allay-spigot.jar`](https://github.com/allay-ai/minecraft/releases/latest/download/allay-spigot.jar) from the latest release.
2. Put it into `plugins/`.
3. Restart the server.

On its first start Allay writes `plugins/Allay/config.yml` and the texts in `plugins/Allay/lang/`, and downloads the country database into `plugins/Allay/geoip/`.

## Install a mod: Fabric or NeoForge

The same Allay as a mod, with every tool, window, and automation agent the plugin has. Pick the jar for your loader. Both behave alike.

### On a dedicated server

- **Fabric 26.3:** put [`allay-fabric.jar`](https://github.com/allay-ai/minecraft/releases/latest/download/allay-fabric.jar) and [Fabric API](https://modrinth.com/mod/fabric-api) into `mods/`.
- **NeoForge 26.3:** put [`allay-neoforge.jar`](https://github.com/allay-ai/minecraft/releases/latest/download/allay-neoforge.jar) into `mods/`. It needs nothing else.

Kotlin is inside Allay’s jar, and players need nothing on their side. Restart the server.

With [itzg/minecraft-server](https://docker-minecraft-server.readthedocs.io), put the jar’s address on allay.chat in `MODS`. On Fabric, `MODRINTH_PROJECTS` brings Fabric API:

```yaml
services:
  minecraft:
    image: itzg/minecraft-server:java25
    environment:
      EULA: "TRUE"
      TYPE: FABRIC
      VERSION: "26.3"
      MODRINTH_PROJECTS: fabric-api
      MODS: |
        https://allay.chat/download/allay-fabric.jar
    ports: ["25565:25565"]
    volumes: ["./data:/data"]
```

On NeoForge, Allay needs nothing else:

```yaml
services:
  minecraft:
    image: itzg/minecraft-server:java25
    environment:
      EULA: "TRUE"
      TYPE: NEOFORGE
      VERSION: "26.3"
      MODS: |
        https://allay.chat/download/allay-neoforge.jar
    ports: ["25565:25565"]
    volumes: ["./data:/data"]
```

The optional mods go into `MODRINTH_PROJECTS` too: `luckperms`, `flan`, `open-parties-and-claims`, and the rest from the list above. With `MODRINTH_DOWNLOAD_DEPENDENCIES: required` the image also fetches what they need, like Forge Config API Port for Open Parties and Claims on Fabric.

Allay keeps its files in `config/allay/`: `config.yml`, `lang/`, `license.key`, the country database, and the sealed lists of who agreed.

### In singleplayer

Put the jars into the `mods/` folder of your game with Fabric Loader or NeoForge for 26.3, and open a world. Allay runs on your game’s own server, also when you open the world to LAN, and answers there as it does on a dedicated server.

- `config/allay/` in your game folder holds the settings and the license for every world, so you link once. A world keeps only its own server id in its save.
- You own the world, so `/allay panel` and `/allay reload` work for you with cheats off. Operator tools, like giving items, need cheats on.
- A license made in your own game is a Solo license: it answers you alone and buys the cheaper Solo plans, as [Paying for the model](Paying-for-the-model#solo-for-your-own-world) says.

### With the mod on other servers

Allay runs where its server runs it. With the mod in your game:

- **A server with Allay**, the plugin or a mod: `/ask` and the rest go to that server, as for everyone else there.
- **A server without Allay:** `/ask`, `/askall`, `/askx`, and `/allay` answer with one line that Allay can’t work there. The world and its chests belong to that server, so Allay has nothing to read or move. Ask the owner to add it.

The mods add no blocks or items, so your game joins any server with one, and players without it join a server that has it.

## Pick a backend

The backend runs the AI model, and the plugin runs the game tools. Choose one of two:

### The hosted backend (`allay.chat`)

Nothing to set up: `server.url` already points at `https://allay.chat`. A new server starts with a short free trial, then pays for the model with a subscription or brings its own key, as [Paying for the model](Paying-for-the-model) explains.

On a BungeeCord or Velocity network, install Allay on each game server (not on the proxy) and copy one `license.key` to all of them, so one subscription serves the whole network. [Paying for the model](Paying-for-the-model#a-network-of-servers) has the details.

### Your own backend (Allay Server)

Run [Allay Server](https://github.com/allay-ai/server) next to Minecraft, and there’s no billing at all.

1. Start Allay Server with `SELFHOSTED=1` and a `PLUGIN_TOKEN` of 24 characters or more, as its [self-hosting guide](https://github.com/allay-ai/server/wiki/Self-hosting-with-Docker) shows. Without `SELFHOSTED` the backend wants a license, and without the token it answers no plugin.
2. In `plugins/Allay/config.yml` (`config/allay/config.yml` with the mod), point `server.url` at it and put the same token in `server.token`. In the same compose file that’s the service name and port:
   ```yaml
   server:
     url: "http://allay:3000"
     token: "the backend's PLUGIN_TOKEN"
   ```
3. Run `/allay reload`.
4. Run `/allay panel` as an operator and press **Open the Allay panel**. The first time it gives a one-time link, valid for 30 minutes, to the backend’s admin panel, where you create the first account and set the model key.

From then on `/allay panel` shows your own backend, its version, and the plugin’s limits, and nobody needs to pay or link anything.

## After an update

Replace the jar and restart: your `config.yml`, `lang/`, and `license.key` stay. Since 6.39 Allay then tells you what the update brought.

- **The log** gets one line at the first start of a new version, like `Allay 6.39.0: 1 new feature – https://github.com/allay-ai/minecraft/releases/tag/v6.39.0`.
- **Operators** see a short message once, at their next join: how many new features, improvements, and fixes, up to three main points in their language, and **[Full list]**, every change on GitHub. Whoever skipped versions gets them in one message. In singleplayer and a LAN world, the world’s owner sees it.
- **[Don’t show again]** stops it for you, `ui.whats_new: false` in `config.yml` for everyone, and `allay.notify.updates` decides who gets it.

Allay also tells you when a newer version is out. At start and every 12 hours it reads the newest release’s `whats-new.json` from GitHub, off the server thread. A newer version gets one line in the log, like `Allay 7.0.0 is out, this server runs 6.39.0: 2 new features – …`, and the same operators hear of it once at their next join: what every version since yours adds up to, its main points, and **[Download]**. With an unpinned jar in Docker, a restart is all it takes. A network error or a firewall says nothing. GitHub sees your server’s address, so `releases.check: false` turns the request off, and `releases.url` takes a mirror of the file for a server without GitHub.

A fresh install says nothing. Allay remembers the version in `whats-new.json`, and who saw which version or heard of which release in `whats-new.bin`, sealed like the other files about players.

**Next:** [Paying for the model](Paying-for-the-model)
