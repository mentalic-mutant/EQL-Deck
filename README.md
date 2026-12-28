# EQL Deck

EverQuest Legends on your Stream Deck: abilities with their cooldowns, stance and invocation toggles, live stats, timers and volume.

**Note: Stream Deck, not Steam Deck: this is for Elgato's button panel, not Valve's handheld.**

![EQL Deck in a fight: combat, last con, stance and invocation toggles, motes and XP per hour, abilities on cooldown, DPS, crit rate, a respawn timer and volume](buttons.webp)

## What it does to your game
- **It only reads your log file**, the one `/log` writes. It doesn't touch the game's memory or files, and nothing about you or your game is sent over the internet. When you open a button's settings, it asks GitHub if there's a newer version, once a day at most.
- **One press sends one key**, and only while EverQuest is the window in front. It never presses anything by itself.
- **It doesn't guess.** Everything it shows about the game comes from lines the game wrote, or from times you set.

## Which devices
**Made for and tested on the Stream Deck + and the Corsair Galleon 100 SD.**

Others are included as a bonus. They have buttons drawn for their own screens, but **haven't been tested on a real device**:
- **Stream Deck + XL**: everything, dials included.
- **Stream Deck XL, Neo, Mini, and the regular one (MK.2 too)**: everything except **Volume**, which needs a dial. In a **Group** on a key, everything takes turns.
- **Stream Deck Mobile**: gets the Stream Deck +'s buttons, made to fit your phone; no **Volume**.

Sending keys, sounds and volume need **Windows**.

## Install
1. Install Stream Deck 7.1 or later. Then download the `.streamDeckPlugin` file from [the latest release](../../releases/latest) and double-click it.
2. In EverQuest, type `/log on`. You only need to do this once.
3. In the Stream Deck app, find **EQL Deck** in the list of actions on the right.

## Start with a ready-made page
There's a starter profile for the **Stream Deck +** and one for the **Galleon**. Download the one for your device from [the latest release](../../releases/latest) and double-click it. It comes in as a new profile called **EQL Deck Starter**, next to the ones you have.

It has your combat status, your last con, a warning when you can't hit your target, a stance and an invocation toggle, and Origin. The dials have DPS, your zone, a clock and volume. The rest is empty for you to fill.

Click the stance and invocation buttons to pick yours. Those two and Origin also need a key, as below.

There are also [matching icons](https://github.com/mentalic-mutant/EQL-Deck/raw/main/EQL%20Deck%20menu%20icons.zip) for Stream Deck's own buttons, such as next page and folders.

## Your first ability
1. Drag **Ability Button** onto a key and pick an ability, or make your own.
2. Click the **Key** box and press a key you don't use for anything else, such as Ctrl+Alt+1.
3. In EverQuest, put the ability on a hotbar. Go to **Options → Keys → Key Bindings**, pick that hotbar's button, and press the same key.

Now the Stream Deck button uses the ability and counts down its cooldown.

**Making your own?** Its cooldown is only reliable if the game prints a line in your log every time you use it. The built-in ones have theirs filled in. For your own, see [Give your abilities a log line](GUIDE.md#give-your-abilities-a-log-line).

## If something doesn't work
- **"In EQ type: /log on"**: the plugin can't find a log yet. Type `/log on` in the game.
- **"No EQ folder set"**: open **Plugin settings…** at the bottom of any button's settings and pick your EverQuest folder.
- **A red X**: EverQuest wasn't the window in front, or the log didn't show that the press worked.
- **A press does nothing in the game**: check that the key is bound in EverQuest. If EverQuest runs as administrator, Stream Deck has to as well.
- **"Set key" or "No key set"**: the button has no key yet. It still follows the log without one.

## More
The **[Guide](GUIDE.md)** covers the rest: log lines for your own abilities, resetting, sounds, backups and more.

## Credits
By Mentalic Mutant. EQL Deck is free to use. © 2026 Mentalic Mutant.

**Thanks to EQBuddy** by David Edwards. The way EQL Deck reads EverQuest's log started from his EQBuddy 1.x, which he shares under the MIT License. That license, and those of the other projects EQL Deck uses, are in `LICENSES.txt` inside the plugin.

This is a fan project. It isn't affiliated with or endorsed by Daybreak Game Company, Elgato or Corsair.
