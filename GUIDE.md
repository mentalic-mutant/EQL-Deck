# EQL Deck guide

[Basics](#basics) · [Abilities](#abilities) · [Stats](#stats) · [Toggles](#toggles) · [Groups](#groups) · [Time](#time) · [Volume](#volume) · [Sounds](#sounds) · [Colors](#colors) · [Backup](#backup-and-a-new-pc) · [Sessions and AFK](#sessions-and-afk) · [Limits](#what-the-log-cant-tell)

## Basics
Drag an action onto a key or dial, then click it to change its settings. Changes show right away.

**Dials.** The Stream Deck +, Stream Deck + XL and Galleon have them. **Group** and **Volume** only go on a dial, so they can't be used on other devices. **Ability Button**, **Stat**, **Toggle** and **Time** work on both keys and dials.

**Resetting.** Buttons with something to reset (a cooldown, a timer, the session, your last con, the time in a zone) do it like this:
| Where | How |
|---|---|
| A key, on any device | Hold it for 2 seconds |
| A dial on a Stream Deck + or + XL | Push and hold it for 2 seconds |
| A dial on a Galleon | Hold **Ctrl** and turn it about a quarter turn |

The button fills up as you go, so a stray tap does nothing. The Galleon is different because holding its dial switches between its two tiles, and a plugin can't turn that off. You can use another key than Ctrl: **Plugin settings… → Galleon dials**, which is there when a Galleon is connected.

**Plugin settings…** is at the bottom of every button's settings. It has the EverQuest folder, whether the log is being read, [backups](#backup-and-a-new-pc), what counts in the stats, sound devices, and how loud the plugin's sounds are.

## Abilities
**Ability Button** sends your key to EverQuest and counts down the cooldown on the same button.

21 abilities are built in, with their icons, colors and log lines filled in:
- **Berserker:** Rampage, Skull Bash, Tendon Slice
- **Monk:** Mend
- **Paladin:** Lay on Hands
- **Shadow Knight:** Harm Touch
- **Shaman:** Cannibalization
- **Warrior:** Heroic Leap
- **Several classes:** Origin, Quick Buff, Begging, Bind Wound, Disarm, Fishing, Forage, Hide, Pick Lock, Pick Pocket, Sense Traps, Sneak, Taunt

For anything else, pick **+ New ability…** or type a name that isn't in the list. Some built-in ones have a **Note** about what to check or set, such as Rampage's cooldown for your rank.

**On the button**
- **Ready:** its icon moves. A press goes to EverQuest at once.
- **Casting:** it fills from left to right.
- **On cooldown:** it counts down and fills from the bottom. A tap still sends the key, unless you turn off **Allow key press during CD**. Resetting it sets it to ready without sending anything.
- **Green check:** it went off. **Red X:** it failed, or EverQuest wasn't in front.

**Settings**
- **Key:** the key EverQuest gets. If nothing shows up when you press one, use **Nothing shows up? Pick the key**. "Used by" means something else sends that key too.
- **Cast time** and **Cooldown.**
- **Cooldown options:** a different cooldown in Berserker stance, skills that shorten it (Reave for Harm Touch, for example), a cooldown shared with another ability, and whether dying resets it. The plugin learns your stance when it changes, so change it once after installing.
- **Icon:** the ability's own, or your own GIF or PNG. A picture that's too large is made smaller to fit. The largest that fits is 112 × 70 pixels on a Stream Deck + and 150 × 88 on a Galleon.
- **Advanced → Log lines:** part of a line from your log that shows it was used, and one that says how long is left. Without a "used" line, your press starts the cooldown. See [Give your abilities a log line](#give-your-abilities-a-log-line).
- **Advanced → Heading:** where it goes in the Ability list. Type your own, such as "Clickies".
- **Advanced:** rename it, or save these settings as its default.

To delete an ability, click the **×** next to it in the Ability list. It goes to the trash, in **Plugin settings… → Trash**. Restoring one brings back its key and settings, the buttons it was on and its place in your groups. Deleting from the trash is for good, except for built-in ones: **Restore deleted built-in abilities** puts those back in the list, the way they came.

An ability is the same one everywhere you put it: one timer, one key, one set of settings. Only the colors belong to each button.

### Give your abilities a log line
This only matters for abilities with a cooldown. Without one, the button just sends the key.

**A cooldown works best when the game prints something as you use the ability.** With that line, the cooldown starts however you use it, from the button or the keyboard, and only if you really did. Without one, the plugin has to trust the button: it misses the keyboard, and it counts even if you were stunned.

To find the line:

1. Type `/log on` in EverQuest and use the ability.
2. Look at what it printed, in your chat window or at the end of your log file.
3. Put the part that's always the same in **Advanced → Log lines → Used**. Leave out ranks and names that change: `You begin casting Rampage`, not `You begin casting Rampage II.`

If it can also say something else, such as when it fails, add that line too.

**Why isn't Feign Death built in?** Built-in abilities all have a cooldown, and all print something when you use them. A monk's Feign Death prints something only when it fails, or when it's too soon. When it works, the log says nothing, so the plugin can't tell. You can still make a button for it. It counts from the press, and shows an X when the log says it failed. For Shadow Knights and Necromancers it's a spell, and the plugin doesn't do spells.

Cooldowns with a "used" log line are worked out again from the log when Stream Deck restarts. Ones that start from your press are not.

## Stats
**Stat** shows one thing from your log. Pick it from the list, or type to search: everyday words like "loot" work too. Similar stats share one name in the list, with a box under it to choose which.

- **Damage:** DPS done, DPS taken, Pet DPS, Damage done, Damage taken, Damage this fight, Melee damage, Spell damage, Crit rate, Hit rate, Avg hit, Avg taken, Max hit, Max taken
- **Healing:** HPS done, HPS taken, Net HPS, Healing done, Healing taken
- **Casting:** Cast success, Most resisted
- **Kills:** Kills, Kill streak
- **Over time:** Kills, Motes, Platinum, XP and AA per hour; time since your last kill, mote, death and level
- **Loot:** Motes looted, Motes by tier, Platinum gained, Corpse platinum, Sales platinum
- **Progress:** XP gained, XP per kill, Time per level, Next level, AA gained, Next AA
- **Status:** Zone, Stance / Invocation, Session, Combat time, Fight length, Last con, Combat status, Can't hit, Charm, AFK
- **Defense:** Deaths
- **Your own:** Custom alert

You can move any of them to a heading of your own under **Advanced → Heading**.

**Pressing** changes the time measured, for stats that have one:
- **DPS, HPS, crit rate, hit rate, and the averages and maximums:** the last 12 seconds, this fight (or the last one), or the session
- **Per hour:** the session, the last hour, or the last 15 minutes

On these, pressing sends a key instead, which you can change:
- **Zone:** M, the map
- **Last con:** C, consider
- **Combat status:** Q, auto attack
- **AFK:** none until you set your `/afk` hotkey
- **Charm:** none until you set your charm spell's key

**What some of them show**
- **Combat status:** Under attack, Stunned, Rooted, Snared, Slowed, Fighting or Out of combat, and what's attacking you.
- **Can't hit:** turns orange when EverQuest says why you can't hit your target: Too far, Can't see or Can't hit.
- **Charm:** who you hold and for how long, and turns red when it breaks.
- **Most resisted:** the spell of yours that's resisted most, and how often. A spell needs 10 casts before it's compared with others.
- **AFK:** AFK or Active, and for how long. Turns red if something attacks you while you're AFK.
- **Custom alert:** watches the log for words you choose, or a regular expression.

A stat with nothing to show yet has a dash. One of them on each device shows a small clock instead, and it moves to another one every 30 seconds.

A number that's too long for a key is written shorter, such as 482.1k for 482,130 or 1.48M for 1,482,130.

**Settings:** what it's measured over, its label, the line under the number, a graph of the last 60 seconds, a glow when something happens, and the numbers that turn it to its Warning or Alert colors. **What counts** in the stats (group kills, pet damage, merchant sales, runes) is shared by every button.

## Toggles
**Toggle** switches between two stances or two invocations. The top half is the one you're in, and the bottom half is what a press switches to. **Need log** means the log hasn't shown which one you're in: change it once. If it stays, check that logging is on (`/log on`) and that both keys match the ones in the game.

1. Set **Type** to Stance or Invocation, and pick a **Default**. Nothing is picked at first, because no stance or invocation is one every class has.
2. Leave **Secondary** at *None* and one key does both: pressing the stance you're in puts you back in Balanced, and an invocation in Recovery. Or pick a second one with its own key.
3. Set the keys, and bind them in EverQuest as for an ability.

After a change, the button goes dark and lights up again over 6 seconds. That's how long EverQuest makes you wait. If the log was out of date, a press may drop you to Balanced; the next one goes where you wanted.

**On/Off** is for one ability that's on or off, like the bard's **Symphonic Aura**. It shows **Need log** until the log has said which: use it once. **Point Blank Fire** looks like a stance toggle, as it switches you between that and melee. It starts at Melee. If it's ever wrong, reset it to flip what it shows.

## Groups
**Group** puts several abilities, stats, toggles and timers on one dial (Stream Deck +, + XL and Galleon only). Turn to flip through them and press to use the one showing. Resetting works as on any [dial](#basics). When a timer is up or an alarm rings, the dial turns to it.

To make one, drag **Group** onto a dial and pick **+ New group…**, then use **Add** to put things in it.

**Cycle every** makes the group go through its stats and clocks by itself, one each 3 to 60 seconds. Blank is off. Turn or push the dial to stay on one for 30 seconds; while it cycles, a push doesn't change the time a stat measures, so set that in the group's settings. Abilities, toggles and timers don't come by, so a push never uses the wrong one: turn to them. An alarm or a timer that's up stays until you press it. You can add a stat more than once, such as DPS for the last 12 seconds, the fight and the session.

Abilities and toggles in a group are the same ones as on your keys. Stats in a group are copies with their own settings.

## Time
- **Basic timer:** give it a name and a time: `20` is minutes, and `1:30` and `1:00:00` work too. Press to start or pause. It flashes when time's up and stays red until you press it.
- **Respawn timer:** starts by itself when a mob dies, and counts down to when it's back. Set the **named**, its **placeholders** with commas between them, and the **time**. Leave the time blank and it learns it from your log. Press to ignore the placeholders.
- **Stopwatch:** press to start or pause.
- **Clock:** digital or with hands, 12 or 24 hours, with up to 12 alarms. Press to stop one that's ringing. Its sound plays for up to a minute, and the button shows it for 5.

Timers go on while you're on another page and when Stream Deck restarts. To hear them on every page, see [Sounds](#sounds).

## Volume
**Volume** (Stream Deck +, + XL and Galleon only) is a dial for all sound, one app such as EverQuest or Discord, your microphone, or this plugin's own sounds (**EQL Deck**). A new one has All sound, EverQuest and EQL Deck.

- **Turn** to change the volume, and **press** to mute.
- **Switch to the next one:** push it in and turn it. On a Galleon, hold Ctrl and turn it.
- **Add an app** from the list of those open now, or choose its .exe.

Which speakers and microphone it uses is set in **Plugin settings…**, once for every dial.

## Sounds
Every sound is off until you pick one, button by button. These can have one:
- **Time:** a timer that's up, an alarm, or a respawn
- **Charm:** when it breaks
- **AFK:** when you're attacked while AFK
- **Custom alert:** when it shows up in the log

Pick one of the plugin's ten, or your own WAV, MP3 or MIDI file (under 10 MB; up to 10 seconds of it play). They all play equally loud. How loud is one setting: **EQL Deck sound** in Plugin settings, or **EQL Deck** on a volume dial. It starts at 65%.

**If you can see the button, you can hear it.** A sound only plays while its button is showing.
- **To hear it on every page,** pin the button: right-click it in the Stream Deck app and turn on **Pin Action**. A pinned **Group** is a good place for alarms: they ring whichever item it's on.
- **If an alarm or timer goes off while you're on another page,** it rings when you come back. An alarm waits 5 minutes, a timer as long as it takes.
- **To stop one that's ringing,** press it or change pages.

## Colors
Every button has a **Colors** section with a line for each thing it can show. Each has a background and one or two text colors. Pick only a background and the text turns light or dark to suit it. **↺** puts a line back.

Without changes, dark grey means information, blue means ready, orange means take note and red means trouble. Every state is also shown in words or by an icon.

## Backup and a new PC
**Plugin settings… → Backup → Save** writes a file to your Documents folder with your abilities, keys, groups, toggles, stat defaults and plugin settings. **Load…** reads one back, and never deletes anything.

**Load… → Original settings** puts the built-in abilities and the settings back the way they were installed. It also puts deleted built-in ones back in the list. It keeps your keys, groups and the abilities you made.

A backup doesn't have where your buttons sit, or what you set on a single button, such as a respawn timer's names or a custom alert's words. Those are in your Stream Deck profile. To move to another PC, bring both: this backup, and your profile from **Stream Deck's Preferences → Profiles → Export…**.

Pictures and sounds of your own are kept in `%APPDATA%\EQ Legends Deck`. Updating the plugin leaves them alone.

## Sessions and AFK
Totals and per-hour numbers cover one **session**. A new one starts after 60 minutes of silence in the log, when you reset the **Session** stat, or when you switch characters. Zoning, dying, camping and restarting Stream Deck don't start one.

While you're **AFK**, per-hour numbers and "since" times pause, and the break isn't counted. Respawn timers, alerts and cooldowns keep going, as they do in the game. After a minute without anything in the log they show **Idle**.

## What the log can't tell
- **Spawn points:** two mobs with the same name in different places both restart a respawn timer.
- **Regeneration** has no amount in the log, so it isn't counted as healing.
- **Pets** count once the log shows they're yours. A charmed pet with a common name can't be told from other mobs of that name, so Pet DPS may be too high then.
- **Learned respawn times** go by when the mob is next named in the log. Con it as soon as it's up for the best number.
- **Experience:** EverQuest sometimes gives no percent. With only those, XP stats show **no % in the log**.
- **Next level** needs to see you level once first, and **Next AA** needs two ability points.
