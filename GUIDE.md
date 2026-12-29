# EQL Deck guide

[Basics](#basics) · [Abilities](#abilities) · [Log lines](#give-your-abilities-a-log-line) · [Stats](#stats) · [Toggles](#toggles) · [Groups](#groups) · [Time](#time) · [Volume](#volume) · [Sounds](#sounds) · [Backup](#backup-and-a-new-pc) · [Limits](#what-the-log-cant-tell)

## Basics
Drag an action onto a key or dial, then click it to change its settings. **Volume** needs a dial.

**To reset** a cooldown, timer or session:
| Where | How |
|---|---|
| A key | Hold it for 2 seconds |
| A Stream Deck + or + XL dial | Push and hold it for 2 seconds |
| A Galleon dial | Hold **Ctrl** and turn it about a quarter turn |

**Plugin settings…**, at the bottom of every button's settings, has the EverQuest folder, whose log to read, how stats count, sound, auto rotation, backups and the trash.

## Abilities
**Ability Button** sends your key to EverQuest and counts down the cooldown. Many are built in.

For anything else, pick **+ New ability…**. If an ability has a **Note**, read it: it says what to set for your rank. **+ Add note** adds one of your own.

- An ability is the same everywhere you put it. Only the colors belong to each button.
- **Cooldown options** can shorten the cooldown when you use other skills, or share it with another ability.
- **Sound** plays when the cooldown is over.
- **Your own icon** can be a GIF or PNG.
- **To delete an ability,** click the **×** next to it in the list. Get it back in **Plugin settings… → Trash**.

### Give your abilities a log line
**Important: for a cooldown you can trust, pick abilities that the game prints a line for every time you use them.** The plugin only knows what your log says. Without a line, the cooldown will likely be wrong at times: it misses uses from the keyboard, it starts even if you were stunned, and it's lost when Stream Deck restarts.

1. Use the ability in EverQuest and see what your chat window prints.
2. Put the part that's always the same in **Advanced → Log lines → Used**, such as `You begin casting Rampage`.

The Monk's Feign Death isn't built in, because the game prints nothing when it works.

## Stats
**Stat** shows one thing from your log: damage, healing, crits, kills, loot, motes, platinum, XP, your zone, your last con and more. Type in the list to search.

**Pressing** can switch what the plugin displays for some stats or send a key to the game.

**Danger** doesn't watch your health.

A **session** ends after 60 minutes of silence in the log, when you reset the **Session** stat, or when you switch characters. Time spent AFK or logged out isn't counted.

## Toggles
**Toggle** switches between two stances or two invocations. The top half is the one you're in, the bottom half is what a press switches to.

1. Pick a **Default**. With **Secondary** at *None*, pressing it again puts you back in Balanced or Recovery.
2. Set the keys, and bind them in EverQuest.

**Need log** means the log hasn't shown which one you're in: change it once. After a change it's dark for 6 seconds, as long as EverQuest makes you wait.

**On/Off** is for one ability, such as **Symphonic Aura** or **Point Blank Fire**. Point Blank Fire starts at Melee. If it's ever wrong, reset it.

## Groups
**Group** puts several abilities, stats, toggles and timers on one dial or key. On a dial, turn to flip through them, press to use the one showing.

**Auto rotate every** makes a dial go through them by itself. A key always does. While it does, there's a border around it.
- Each one can show for its own number of seconds, in the list. Leave it empty to skip that one.
- **Press** to pause. That first press never uses anything, so a late one can't use the wrong ability. Turning a dial pauses too.
- **While it's paused**, a press uses the one showing. The border fills in again, and when it's solid the group goes on.
- **Shift + push** turns it on or off on a dial. **Plugin settings…** has that key, and how long a pause is.

## Time
- **Basic timer:** `20` is minutes, and `1:30` works too. Press to start or pause. The color drains as time runs out.
- **Respawn timer:** starts when the mob you named, or one of its placeholders, dies. Leave the time blank and it learns it from your log. **Press** to ignore its placeholders, and again to count them. **Learning** or **Ignoring PH** shows in place of the name now and then.
- **Stopwatch:** press to start or pause.
- **Clock:** with up to 12 alarms. Press to stop one that's ringing.

## Volume
**Turn** to change it, **press** to mute. To switch to the next app or device, push the dial in and turn it, or on a Galleon, hold Ctrl and turn it.

## Sounds
Sounds are off until you pick one. Abilities that are ready, timers, alarms, charm breaks, dangers, attacks while AFK and custom alerts can have one, from the plugin or a WAV, MP3 or MIDI file of your own.

**If you can see the button, you can hear it.** To hear it on every page, right-click it in the Stream Deck app and turn on **Pin Action**.

## Backup and a new PC
**Plugin settings… → Backup → Save** keeps your abilities, keys, groups, toggles and settings. **Load…** reads them back, and never deletes anything.

For a new PC, also export your profile in **Stream Deck's Preferences → Profiles**. It has where your buttons sit and what you set on each one.

## What the log can't tell
- **Spawn points:** two mobs with the same name both restart a respawn timer.
- **Charmed pets** aren't counted unless you check **Count charmed pets** in a Pet DPS button's settings. When yours fights a mob with the same name, the log can't tell them apart, so that part is an estimate.
- **Experience:** sometimes EverQuest gives no percent. Then XP stats show **no % in the log**.
