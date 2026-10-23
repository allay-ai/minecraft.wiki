# Installation

## What you need

- Spigot or Paper 26.3, or a fork of them, like Purpur, for the plugin. Or Fabric 26.3 with [Fabric API](https://modrinth.com/mod/fabric-api) for the mod, on a dedicated server or in your own game.
- Java 25.
- An Allay backend. Allay talks to `https://allay.chat` out of the box; you can also run your own [Allay Server](https://github.com/allay-ai/server).
- Optional on Spigot and Paper: [GriefPrevention](https://modrinth.com/plugin/griefprevention), [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi), and [Plan](https://modrinth.com/plugin/plan). On Fabric: [Flan](https://modrinth.com/mod/flan) or another claims mod behind Common Protection API, [Text Placeholder API](https://modrinth.com/mod/placeholder-api), [LuckPerms](https://modrinth.com/mod/luckperms), [Plan](https://modrinth.com/plugin/plan), and [Vanish](https://modrinth.com/mod/vanish). See [Integrations](Integrations).

Allay is on GitHub only for now, not on Modrinth or Hangar.

## Install the plugin

### With Docker (recommended)

If your server runs in [itzg/minecraft-server](https://docker-minecraft-server.readthedocs.io), it fetches Allay itself. Give `PLUGINS` the jar's URL:

```yaml
services:
  minecraft:
    image: itzg/minecraft-server:java25
    environment:
      EULA: "TRUE"
      TYPE: PAPER
      VERSION: "26.3"
      PLUGINS: |
        https://github.com/allay-ai/minecraft/releases/latest/download/allay-spigot.jar
    ports: ["25565:25565"]
    volumes: ["./data:/data"]
```

1. Start the stack with `docker compose up -d`.
2. To pin a version, use its own jar instead, like `https://github.com/allay-ai/minecraft/releases/download/v5.14.3/allay-spigot-5.14.3.jar`.
3. To add the optional plugins, list them in `MODRINTH_PROJECTS`, one per line: `placeholderapi`, `griefprevention`, `plan`.

### By hand

1. Download [`allay-spigot.jar`](https://github.com/allay-ai/minecraft/releases/latest/download/allay-spigot.jar) from the latest release.
2. Put it into `plugins/`.
3. Restart the server.

On its first start Allay writes `plugins/Allay/config.yml` and the texts in `plugins/Allay/lang/`, and downloads the country database into `plugins/Allay/geoip/`.

## Install the Fabric mod

The same Allay as a mod, with every tool, window, and automation agent the plugin has.

### On a dedicated server

1. Download [`allay-fabric.jar`](https://github.com/allay-ai/minecraft/releases/latest/download/allay-fabric.jar) and [Fabric API](https://modrinth.com/mod/fabric-api) for 26.3.
2. Put both into `mods/` of a Fabric 26.3 server. Kotlin is inside Allay's jar; players need nothing on their side.
3. Restart the server.

With [itzg/minecraft-server](https://docker-minecraft-server.readthedocs.io), use `TYPE: FABRIC`, `MODRINTH_PROJECTS: fabric-api`, and the jar's URL in `MODS`.

Allay keeps its files in `config/allay/`: `config.yml`, `lang/`, `license.key`, the country database, and the sealed lists of who agreed.

### In singleplayer

Put both jars into the `mods/` folder of your game with Fabric Loader for 26.3, and open a world. Allay runs on your game's own server, also when you open the world to LAN, and answers there as it does on a dedicated server.

- `config/allay/` in your game folder holds the settings and the license for every world, so you link once. A world keeps only its own server id in its save.
- You own the world, so `/allay link`, `/allay status`, and `/allay reload` work for you with cheats off. Operator tools, like giving items, need cheats on.
- A license made in your own game is a Solo license once Allay sells those: it answers you alone.

### With the mod on other servers

Allay runs where its server runs it. With the mod in your game:

- **A server with Allay**, the plugin or the mod: `/ask` and the rest go to that server, as for everyone else there.
- **A server without Allay:** `/ask`, `/askall`, `/askx`, and `/allay` answer with one line that Allay can't work there. The world and its chests belong to that server, so Allay has nothing to read or move. Ask the owner to add it.

The mod adds no blocks or items, so your game joins any server with it, and players without it join a server that has it.

## Pick a backend

The backend runs the AI model, and the plugin runs the game tools. Choose one of two:

### The hosted backend (`allay.chat`)

Nothing to set up: `server.url` already points at `https://allay.chat`. You pay for the model with a subscription or bring your own key, as [Paying for the model](Paying-for-the-model) explains.

### Your own backend (Allay Server)

Run [Allay Server](https://github.com/allay-ai/server) next to Minecraft, and there's no billing at all.

1. Start Allay Server with `SELFHOSTED=1` and a `PLUGIN_TOKEN` of 24 characters or more, as its [self-hosting guide](https://github.com/allay-ai/server/wiki/Self-hosting-with-Docker) shows. Without `SELFHOSTED` the backend wants a license; without the token it answers no plugin.
2. In `plugins/Allay/config.yml` (`config/allay/config.yml` with the mod), point `server.url` at it and put the same token in `server.token`. In the same compose file that's the service name and port:
   ```yaml
   server:
     url: "http://allay:3000"
     token: "the backend's PLUGIN_TOKEN"
   ```
3. Run `/allay reload`.
4. Run `/allay init` as an operator. It gives you a one-time link, valid for 30 minutes, to the backend's admin panel, where you create the first account and set the model key.

`/allay status` then says the backend is self-hosted, and nobody needs to pay or link anything.

**Next:** [Paying for the model](Paying-for-the-model)
