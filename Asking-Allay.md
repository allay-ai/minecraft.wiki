# Asking Allay

## Three ways to ask

| Command | What happens |
|---|---|
| `/ask <question>` | A private question: only you see it and the answer |
| `/askall <question>` | A question everyone online sees, with the answer |
| `/askx <what to do>` | Allay turns the request into commands and runs them as you, minus `blocked_commands`. Operators only by default |

Before `/askx` runs anything, Allay checks every command (since 6.16): it must exist on this server and be yours to run, and in the mods its arguments must parse. When one fails, Allay Server 6.18 or newer gives the model the reason once to fix it. If it still fails, nothing runs and you hear why. A plugin’s command comes only from the server’s own list of commands you may run, so Allay writes it as the plugin says, not from memory.

Public questions share one thread per server, so a friend can follow up on someone else’s question. Everyone who reads a public answer gets its buttons and hears a quiet chortle. Between two public questions a player waits `askall.cooldown_seconds` (30 by default), and `allay.askall.nocooldown` skips the wait.

Allay answers in the language of the question.

## Chat mode

When friends talk on Discord and the game chat is free, chat mode sends everything you write to Allay.

1. Run `/allay chat` (or `/allay chat on`).
2. Write in chat. The first character decides where a line goes, with or without a space after it:

   | You write | It goes |
   |---|---|
   | `how do I find netherite?` | To Allay, privately, like `/ask` |
   | `! give me a stack of torches` | To Allay as commands, like `/askx` |
   | `? where's the nearest village?` | To everyone, like `/askall` |
   | `~ brb` | To the ordinary chat |

3. Run `/allay chat off` to stop.

Chat mode stays on between visits, and the plugin reminds you when you join. After your second `/ask`, a quiet tip offers chat mode, with a button to switch it on and one to hide the tip. `/allay hints off` hides it for good. You can also ask in words: “turn off chat mode”.

## While it works

- The action bar shows a spinner, a changing verb, the seconds, and the tokens read (↑) and written (↓).
- A chat line appears for each tool Allay uses, with its result under it.
- Allay sounds like an allay: a curious hum while it works, a happy chortle with the answer, a soft sigh when something fails.
- When the connection to Allay’s server drops, the action bar reads “Reconnecting”, and after the third failed try a line in chat says so, with **[Cancel]** if you’d rather not wait. Allay keeps trying for up to 4 minutes, and the answer goes on where it stopped, without asking twice. Only after that you hear the server is unreachable.
- When the server already has many questions in work, a new one waits its turn, and the action bar shows its place in line. It starts by itself once a place frees up, and **[Cancel]** takes it out of the line. A question that waits more than 2 minutes ends with a note to try again shortly.
- `/allay cancel` stops the question. Only one question per player runs at a time.

## Buttons and windows

Allay puts buttons right into its answer, where they belong in the text (Allay 6.9 with Allay Server 6.11): a follow-up question, the way to a spot, coordinates to copy, a note, a window, a command you could type yourself, or a message to send. A button belongs to the player who got it and works for an hour. One Allay can’t use, such as a recipe the server doesn’t have, shows as plain text.

Ask Allay to write something to the others (“ask politely in chat for 12 diamonds for me”, “ask in Spanish for help with the monsters in the cave”) and it shows the message with a **[Send]** button. Nothing goes out until you press it, and it goes to the chat as you. Command buttons and send buttons come only in your own answers, never in one everyone reads.

Some buttons open windows: the recipe, a plugin’s or data pack’s own item’s too (a Red Bull can, since Allay 6.16.1); every brewing step from a water bottle to the potion, from the game’s own recipes; the cheapest order to merge your enchanted books and items onto the item in your hand; enchantments for the item in your hand; the villagers around and their trades. Allay offers them when they help, so there are no commands for them since Allay 6.9. The windows show pictures only, so nothing can be taken from them.

When you ask for detail, Allay may write a long answer as a book. **[Take the book]** gives you that written book, once.

## Memory and conversations

- Before your first question on a server, Allay says what it sends to its backend, where your data is kept, and that AI providers write the answers, and asks you to agree. Press **[I agree]** and your question goes on, or **[No, thanks]** and Allay neither answers nor keeps anything. `/allay privacy withdraw` takes the agreement back.
- Allay remembers facts about you across conversations. `/allay memory` (or “What Allay remembers” in `/allay`) opens a window of them, pinned ones first and places nearest first, with your most used tags on top to filter by: open one to see its place, get the way there, pin it, edit its text, title, or tags, or forget it; add one by hand, with the place you stand at if you like; or forget everything. Allay keeps a pinned memory in mind in every answer, up to 20, and knows the saved places near you without looking them up. Tell it what changed (“the farm has three layers now”) and it changes the memory instead of keeping a second one (Allay 6.28 with Allay Server 6.27). `/allay privacy` (or “My data”) opens a window of what else is kept, with buttons to download it, take your agreement back, or erase it all. **Full privacy** (`/allay privacy full on`, or the switch in `/allay`) keeps your name, UUID, and skin out of the backend’s admin panel, which then knows you by a pseudonym. Allay still remembers what you told it.
- Coordinates in a memory you add by hand (`x y z` or `x z`) give it that place, in the dimension the text names (“nether”, «ад») or the one you stand in (Allay 6.7 with Allay Server 6.9).
- Each answer keeps what the tools found, so “and how many were in that chest?” or “what dropped when I died?” needs no second look (Allay Server 5.5 and newer).
- A long talk folds into a short summary, and a talk left alone expires. `/allay new` starts over, but what Allay remembers about you stays.

## Your time zone

Allay sees your date and time with every question. Until you pick yours, it takes your country’s (by the address you play from; the capital’s in a country of many zones), or `time.zone` from the config when it can’t tell. Click the clock in the `/allay` window: it shows your country’s zones with the time in each, and every other country a click away. Or tell Allay where you are (“I’m in Yekaterinburg”). Automatic in that window goes back to your country’s zone.

**Next:** [What Allay can do](What-Allay-can-do)
