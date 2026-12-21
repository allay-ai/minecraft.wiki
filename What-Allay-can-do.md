# What Allay can do

Allay answers by looking into the game through tools, instead of guessing. Each section below is a kind of thing you can ask for. Every tool can be switched off in [Configuration](Configuration#tools).

## It knows the game and the server

- **What to do next, which sword is better, how many hits for this creeper.** Allay reads your status, inventory, statistics, and advancements, and knows the game’s formulas.
- **This server’s recipes and rules.** Recipes come from the server, game rules from the world. Mods’ items, data packs’ recipes and brews, and plugins’ own items count too, found by name in any language the game has or by id (“How do I brew the Potion of Infestation?”, «как сделать банку Red Bull?»). Allay never says a thing doesn’t exist until it looked on this server. It keeps this catalog of items, potions, recipes, and names, and the list of commands below, until something changes: a plugin is enabled or disabled, the server loads, data packs reload (`/minecraft:reload` on Paper, `/reload` in the mods), an expansion registers, or names download. On Spigot and Paper it also rebuilds both at least every 5 minutes, since a plugin may add a recipe or a command without telling anyone, so a new plugin recipe or command reaches Allay within 5 minutes.
- **Recipes no grid shows.** Fireworks, copying written books, maps, and banners, decorating a shield, dyeing leather, tipped arrows, decorated pots, and recoloring shulker boxes and bundles, as the game makes them. “Make me the best firework” or “a red and gold star that crackles” gets a design from every color, shape, and effect the game has, and a crafting agent crafts it from your things.
- **What you’re missing.** “What do I need for a beacon?” or “can I make 4 pistons?”: since 6.19 Allay counts your inventory, the ender chest, and the chests around, crafts the parts on the way in its head (planks, sticks, ingots from blocks), and tells you what’s short. Nothing is taken. Smelted things, like glass, it lists as missing, since a furnace makes them.
- **The server’s plugins, mods, and data packs.** Questions about graves, claims, or AFK get answers for the plugin and version that run here. `tools.server.hidden_plugins` leaves some out, such as an anti-cheat.
- **The server’s commands.** “What commands do the plugins have?” or “how do I set a home?”: since 6.16 Allay reads the commands you may run here, the game’s, plugins’, and mods’, with the plugin or mod each comes from and its usage, and gives you a button for one you can run. Commands you can’t run, and hidden plugins’ commands, never reach it. `/askx` takes a plugin’s command only from that list, and checks every command before it runs any (see [Asking Allay](Asking-Allay#three-ways-to-ask)). Plugins and mods with an [expansion](Expansions) add tools and advice of their own.
- **It explains itself.** “What can you do?” or “how do I turn off chat mode?”: Allay reads the commands and settings this player has, and switches chat mode when asked in words.
- **Web search**, when the backend has a search model.

## It sees what you see

One look covers whatever is under the crosshair:

- a block and what it drops,
- a container and its contents,
- an enchanting table and its bookshelves,
- a mob and the hits it takes,
- a villager and its trades.

## It knows your things

Your inventory, armor, offhand, the ender chest, and what’s inside bundles and shulker boxes. Any item in full: enchantments, potion durations, trims, books, maps, and a weapon’s damage and speed as the tooltip shows them. It also checks wear on tools and armor, your XP, and the food you carry.

## It finds things

“Where’s my redstone?” finds an item and counts it: in the inventory, the ender chest, and the chests nearby (32 blocks around by default), inside shulker boxes and bundles too. The chests it finds light up with what’s inside written over them. When the nearest is far or behind a wall, a **[The way]** button shows the way.

Allay looks only into containers you could open yourself. See [Integrations](Integrations#griefprevention).

## It shows the way

Ask for the way to a death point, a village, a cherry grove, or a place Allay remembers for you. The compass points there, in the Nether and the End too, and a particle trail leads you. Up a hill the trail climbs over the ground instead of running into it. It runs low and starts a couple of blocks ahead of you, so nothing flies into your face, not even in a boat on still water.

- The trail lasts as long as you ask, or, when you don’t say, while you keep getting closer. It goes out once you arrive, and the compass goes back to normal.
- When a trail goes out on the way, **[Continue the way]** under the note shows the rest without another question.
- It comes in a dozen looks, from flames to hearts.
- A boss bar shrinks as you get there. It shows an arrow that turns with your view, the blocks left, and how far up or down the spot lies, so you find the way even with the spot behind you or under your feet. It stays while Allay answers. Allay picks its color, or the server’s `bar_color` does, and a server can put the same line above the hotbar instead.
- `/allay cancel` hides it.

**The way to another player** follows them as they run. Allay sees other players only as your locator bar shows them: a name, a distance, and a direction. Whoever hides from the bar by crouching, a pumpkin, or invisibility is hidden from Allay too.

## It marks blocks for you

“Where’s my redstone?” lights up the chests that hold it, with what’s inside written over them, and Allay tells you which way to turn to see the nearest.

- Only you see the marks.
- They go out after their time (30 seconds by default), on `/allay cancel`, or when you place a block on a ghost.
- They glow through walls, so Allay never marks ores, spawners, or vaults, and marks only containers you could open yourself.

## Sorting the inventory

“Sort my inventory, sword first, water in the second slot.”

1. Stacks merge at once.
2. The hotbar and offhand move only when you ask.
3. A pinned slot takes the best item of its kind.

Say how the rest should lie: “iron first”, “food in the last row”, “bundles in the right column”, “by category, each kind on its own row”, “don’t touch the books”, or “just merge the stacks”. Chests take the same words. See [Automation agents](Automation-agents#chests).

Ask Allay to remember the layout, and next time “sort my inventory” is enough. **[Put back]** under the answer undoes a sort for 5 minutes.

## It builds

“Find me a modern villa” searches Allay’s catalog of builds by their authors and shows one in front of you as a preview only you see. Move it, turn it, swap its materials, see what it takes, and say “build it”: the builder places it from your blocks and waits for what’s short. [Builds](Builds) has the details.

## It debugs redstone

“Why doesn’t my door open?” reads the machine you look at: dust power, repeater delays, comparators, pistons, torches. The game’s rules point at the fault, like dust running past the door, a burned-out torch, or a jammed piston, and red marks show where. Only in places you may build.

## Places, goals, and reminders

- **Places:** “remember there’s an arrow trader here” keeps a memory with the spot. Allay knows the dimension, so a bastion remembered in the Nether stays in the Nether, and finds places nearest first. Since 6.7 the backend keeps them with the rest of the player’s memories (Allay Server 6.9). Since Allay Server 6.27 a place has a kind (a farm, a portal, a villager) and an area (“my farm, 20 by 20”), the places near you are always in Allay’s mind, and memories get titles, tags, and pins.
- **Goals:** “set a goal to collect 16 diamonds” shows a boss bar at the top of the screen. Up to 5 goals at once.
- **Reminders:** “remind me in 5 minutes”, from 1 to 120 minutes. Up to 10 at once. A restart or leaving the server drops them.
- **A ping:** a sound and particles over you that everyone nearby sees and hears.

## The server’s chat

Allay reads the server’s chat of the last 72 hours (since 6.38, with Allay Server 6.34), so you can ask about it:

- “What did he just write?”, “translate what Steve said”, “what were they talking about while I was away?”
- “Who swore the most today, and how many times?”, “is this player aggressive?”, “is what he offers a scam?”: Allay counts or reads the lines and says what it bases its view on.
- “Tell him I have no diamonds”: Allay writes the reply in the language of his message and adds a **Reply** button. A private message gets a private reply. “Send it” or “write to him” sends it at once, as several lines when it’s longer than the game’s 256 characters. It goes out as if you typed it, so the server’s mutes and chat filters count: a muted player can’t talk through Allay.

Each player reads the public chat, the local lines they saw, and their own private messages, never anyone else’s, and an answer everyone sees reads the public chat only. On Paper, Allay takes each line from Paper’s own chat event with the readers a chat plugin left, so a staff, party, or local line of CarbonChat and the like stays with the players who read it and never counts as public. The backend keeps the lines sealed for 72 hours. Players learn about it from `/allay privacy`. `tools.enabled.chat_history: false` turns it off, and `/allay chathistory reset` erases what’s kept.

## Brewing, enchanting, and the anvil

Allay reads potions from the server’s brewing recipes, the game’s, data packs’, and mods’ alike, checks what you have for brewing, and plans the anvil with the books and items you have, for the item you name or the one your books improve, wherever it lies: no need to take it in hand. The windows under the answer show it step by step. See [Asking Allay](Asking-Allay#buttons-and-windows). To have the brewing or the anvil done for you, ask an [automation agent](Automation-agents).

## Operator tools

For operators only, Allay can give items (up to 576, with enchantments; potions and tipped arrows of any type, fireworks to your design, and plugins’ items with a recipe), teleport (to a structure too: without a height it lands on the ground and warns of lava or a fall), change the game mode, heal (harmful effects too), apply effects, and set the time and weather (the overworld’s, from the Nether or the End). Each says what really happened: a plugin that kept the weather or the game mode, a stronger effect you already had. The assistant gets these tools only when the asker is an operator, and the plugin checks again before running one. A regular player can’t talk it into a sword. `tools.operator.enabled: false` turns them all off.

**Next:** [Automation agents](Automation-agents)
