# Maple Tracker

**A small always-on-top grind tracker for MapleStory Classic.** It shows your EXP per hour, the mesos and loot you pick up (and what the loot is worth), the potions you drink, and your real profit per hour. It also has a buff timer with rebuff reminders.

<p align="center">
  <img src="docs/demo-v2.gif" alt="Maple Tracker counting EXP, loot and potions, flagging a rebuff, then switching to mini mode" width="460">
</p>

<p align="center">
  <a href="https://github.com/hn6zzt8twt/Maple-Tracker/releases/latest"><b>⬇ Download the latest version</b></a>
  &nbsp;·&nbsp; Windows 10 / 11 (64-bit) &nbsp;·&nbsp; free, nothing to install
</p>

---

## Is it safe? Can I get banned?

Maple Tracker **only looks at the game window**, the same way OBS or Discord screen share do.

- It does **not** read or change the game's memory or files.
- It does **not** press keys, click, or automate anything. It never touches the game at all.
- It runs on its own, next to the game, as a normal window.

It's a fan-made tool, not affiliated with or endorsed by Nexon. As with any third-party tool, using it is your own choice.

## What it tracks

| | |
|---|---|
| **EXP / hour** | From the EXP bar, checked against the game's EXP table so a misread never counts. Also shows time to the next level. |
| **Mesos & loot** | Every pickup message is read pixel-for-pixel, including fast party looting. Each item shows its icon, count and NPC value. |
| **Potions** | Recognises the potions in your quick slots and counts each one you drink, warning you before you run out. |
| **Profit / hour** | Mesos + loot value − potion cost, for the whole session and the last 3 minutes. |
| **Buffs** | Your buffs with their timers. A **REBUFF** reminder (with optional sound) just before one runs out. |
| **History** | Every session is saved: your best maps, EXP/h and profit over time. |

**Mini mode:** one click (or `Ctrl + Alt + M`) shrinks it to a small strip with just the time, level, EXP/h and meso/h. Rebuff and low-potion alerts still show on it.

## Getting started

1. Download the `.zip` from the [latest release](https://github.com/hn6zzt8twt/Maple-Tracker/releases/latest).
2. Right-click the zip → **Properties** → tick **Unblock** → OK. Then right-click → **Extract All** (for example to `Documents\Maple Tracker`).
3. Open the folder and double-click **Maple Tracker.exe**.
4. Start MapleStory in **windowed or borderless** mode (not exclusive full screen) and log in.

A **Getting started** checklist opens and turns green as the tracker finds each part: the game window, EXP bar, level, quick slots and pickups. It tells you what to do if something isn't found. The timer starts with your first EXP.

It works with any window size, game resolution, monitor or display scaling.

## Privacy

Nothing about you or your game is ever sent anywhere. The tracker only:
- downloads public game data (items, icons, prices) from [OSMS Data Explorer](https://osmsdataexplorer.com) every few hours, and
- checks this page for a newer version. Updates are signed, verified before they're installed, and rolled back automatically if one doesn't start.

## Credits

Game data: [OSMS Data Explorer](https://osmsdataexplorer.com), CC BY 4.0. Game content and icons © Nexon.
Fonts: M PLUS Rounded 1c and Fredoka (SIL Open Font License). Full notices are in the `licenses` folder of the download.
