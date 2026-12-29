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
**Ability Button** sends your key to EverQuest and counts down the cooldown. These are built in:
- **All Classes:** Begging, Bind Wound, Fishing, Origin, Quick Buff
- **Multiple Classes:** Disarm, Forage, Hide, Mend Companion, Pick Lock, Sense Traps, Sneak, Taunt
- **Beastlord:** Frenzy of Spirit, Playing Possum
- **Berserker:** Rampage, Skull Bash, Tendon Slice, Tireless Sprint
- **Cleric:** Bestow DA (Bestow Divine Aura), Purify Soul
- **Magician:** Companion Fury (Companion's Fury)
- **Monk:** Mend, Purify Body
- **Paladin:** Divine Stun, Lay on Hands
- **Rogue:** Escape, Pick Pocket
- **Shadow Knight:** Harm Touch
- **Shaman:** Cannibalization
- **Warrior:** Area Taunt, Heroic Leap, War Cry

For anything else, pick **+ New ability…**. If an ability has a **Note**, read it: it says what to set for your rank. **+ Add note** adds one of your own.

- **Green check:** it went off. **Red X:** it failed, or EverQuest wasn't in front.
- An ability is the same everywhere you put it. Only the colors belong to each button.
- **Cooldown options** can shorten the cooldown when you use other skills, or share it with another ability.
- **Sound** plays when the cooldown is over.
- **Your own icon** can be a GIF or PNG.
- **To delete one,** click the **×** next to it in the list. Get it back in **Plugin settings… → Trash**.

### Give your abilities a log line
**Important: for a cooldown you can trust, pick abilities that the game prints a line for every time you use them.** The plugin only knows what your log says. Without a line, the cooldown will likely be wrong at times: it misses uses from the keyboard, it starts even if you were stunned, and it's lost when Stream Deck restarts.

An ability with no cooldown doesn't need one.

1. Type `/log on` in EverQuest and use the ability.
2. See what it printed in your chat window.
3. Put the part that's always the same in **Advanced → Log lines → Used**, such as `You begin casting Rampage`. If it says something else when it fails, add that too.

**If it prints nothing,** a macro is the next best thing. It only shows that you pressed it, not that it worked. A tell to nobody makes the game answer with a line that only you see:
```
/doability 1
/tell EQLDeckName x
```
Change the 1 to the ability's place in your Abilities window, and put `EQLDeckName is not online` in **Used**. Then give the macro the key your button sends. Use a different name for each ability, letters only.

## Stats
**Stat** shows one thing from your log: damage, healing, crits, kills, loot, motes, platinum, XP, your zone, your last con and more. Type in the list to search.

**Show XP from each kill**, on XP/hr and XP gained, puts what you just got on the button for a moment.

**Pressing** switches between the last 12 seconds, this fight and the session, or for per-hour stats the session, the last hour and the last 15 minutes. On these it sends a key instead, which you can change: **Zone** (M), **Last con** (C), **Combat status** (Q), **AFK** and **Charm** (none until you set one).

- **Zone** shows how long you've been there and its difficulty: D0 to D4, open world or private instance. In a raid it also says raid S (solo) or raid G (group).
- **Can't hit** turns orange when you're too far away or can't see your target.
- **Danger** warns you when a mob you're fighting enrages, you're drowning, levitation or invisibility is about to end, or you're low on or out of food or drink. The top says what's wrong, the bottom what to do. **No alert** only means none of these: it doesn't watch your health.
- **Charm** shows who you hold and for how long, and turns red when it breaks.
- **Custom alert** watches the log for words you choose.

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
- Each one can show for its own number of seconds, in the list. Leave it empty to skip that one. On a dial you can still turn to it.
- **Press** to pause. That first press never uses anything, so a late one can't use the wrong ability. Turning a dial pauses too.
- **While it's paused**, a press uses the one showing. The border fills in again, and when it's solid the group goes on.
- **Shift + push** turns it on or off on a dial. **Plugin settings…** has that key, and how long a pause is.

## Time
- **Basic timer:** `20` is minutes, and `1:30` works too. Press to start or pause. The color drains as time runs out.
- **Respawn timer:** starts when the mob you named, or one of its placeholders, dies. Leave the time blank and it learns it from your log. While the mob is up, a pair of eyes looks around now and then. **Learning** or **Ignoring PH** shows in place of the name for a moment, every 15 seconds.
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
- **Regeneration** has no amount, so it isn't counted as healing.
- **A charmed pet** with a common name can't be told from other mobs of that name, so Pet DPS may be too high.
- **Experience:** sometimes EverQuest gives no percent. Then XP stats show **no % in the log**.
