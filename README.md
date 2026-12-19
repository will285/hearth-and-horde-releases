# Hearth and Horde

**A first-person survival builder for Windows PC, set on the Roman Danube frontier in the 440s AD.**

Attila's Huns are on the move, and you have led a band of refugees to the empty frontier. Place your Hearth,
gather wood, stone and flint, craft tools and weapons, and raise walls round the fire before the Huns come. They
come on the night of every fifth day, more of them each time. Keep the Hearth burning: if it is destroyed, the
settlement is lost.

![A meadow on the frontier, with pines and snow-capped mountains beyond](screenshots/landscape.png)

> **Early version.** 0.1 is the first playable build: a complete loop from placing your Hearth to holding off
> the raids, until one of them breaks through. The art is placeholder and there is little sound yet, and plenty
> will change. See [What's coming](#whats-coming). Feedback is very welcome.

This repository only hosts the downloads. The game's source code is private.

- [Download and run](#download-and-run)
- [Features](#features)
- [Controls](#controls)
- [What's coming](#whats-coming)
- [Feedback](#feedback)

## Download and run

1. Open the [latest release](../../releases/latest) and download `HearthAndHorde-<version>-win64.zip` under
   **Assets**.
2. Right-click the zip and choose **Extract All...**. Don't run the game from inside the zip.
3. In the extracted folder, open `HearthAndHorde-<version>` and run `HearthAndHorde.exe`.

**Windows SmartScreen warning.** The game isn't signed, so the first time you run it Windows may say "Windows
protected your PC". Click **More info**, then **Run anyway**. You need to do this once for each version.

**Needs:** Windows 10 or 11, 64-bit, and a graphics card that supports DirectX 12. The game opens in a 1280x720
window that you can resize.

To remove the game, delete its folder. Saves are kept in
`%USERPROFILE%\AppData\LocalLow\will285\Hearth and Horde\saves`; delete that folder too to remove them.

## Features

### A new frontier from every seed

Each game is played on a world about 2 km across, grown from a seed: rolling meadow and pine woods, rocky
hills, cliffs and snow-capped mountains, closed in by mountains or the river. Type a number or a word as the seed
on the title screen, or leave it empty for a random one. The same seed always makes the same world, so you can
play a good one again or share it.

- Days last about 18 minutes, with a sun and moon crossing the sky and nights dark enough to matter.
- Trees, rocks, flint and berry bushes are scattered over the land, with iron ore outcrops in the hills for later
  versions.

![The title screen, with the world seed](screenshots/title.png)

### Gather, craft and keep yourself alive

You start with nothing but the Hearth kit. Pick up sticks and stones by hand, then craft your first tools: a flint
axe fells trees for wood, and a flint pick breaks rock for stone. Simple things are made by hand from the
inventory screen; better ones need a **workbench** nearby.

- Six recipes to start: flint axe, flint pick, spear, club, workbench and torches. The crafting panel shows what
  each one needs and what you're missing.
- A 32-slot inventory with an 8-slot hotbar.
- **Health, hunger and stamina.** Eat berries to keep hunger off; when it runs out you starve. Sprinting and
  swinging cost stamina, and long falls hurt.
- If you die, your things stay in a bag where you fell, and you come back at your Hearth after 10 seconds with
  half your health and hunger. Go back for the bag.

![The inventory and crafting screen](screenshots/crafting.png)

### Build round the Hearth

The Hearth is the heart of the settlement. You place it once, it can't be moved or demolished, and everything
you build has to stand within 40 metres of it.

- **Snap-together pieces** on a grid: foundations, wattle walls, doorways, doors and gates that open and close,
  floors, stairs and thatch roofs, and rows of sharpened spikes.
- **Build mode** shows a green or red ghost of the piece, with the cost and, when it won't fit, the reason.
  Demolish a piece to get half its materials back.
- **Flatten ground** levels a rough site for building.
- Every piece has hit points. Break one and whatever rests on it comes down too.
- A practice dummy to try your weapons on.

![Build mode, with a foundation's ghost and the build menu](screenshots/build.png)

![A small walled base with its door open and a row of spikes](screenshots/base.png)

### Spears, clubs and Hun raiders

Fight in first person with a **spear**, which reaches further, or a **club**, which hits harder. Each weapon
has its own reach, damage, swing speed and stamina cost.

The Huns come on foot. Each raider finds its own way to your Hearth and goes for it. Wall it in and they get as
close as they can, then hack down whatever stands between them and the fire. A raider turns on you if you
strike it or come too close, and spike rows wound any raider that pushes against them. When a raider falls it
drops what it carried.

![The Hearth, shown at full strength on the crosshair](screenshots/hearth.png)

### A raid every fifth night

- **Warning.** On the day before a raid, Hun scouts appear on the side the raid will come from, and the HUD
  names that side, so you know which wall to shore up.
- **Raids grow.** Each raid is bigger than the last, and grows with what your settlement is worth. Raiders come
  in groups through the first half of the night, from 100 to 140 metres out.
- **How a raid ends.** Kill every raider to repel it, or hold until dawn, when the survivors pull back. If the
  Hearth falls, the raid is lost, and so is the settlement.
- The raid line under the clock shows how many raiders are left and how the Hearth is holding, and the Hearth
  itself darkens and its fire dies down as it takes damage.

![Hun scouts seen on the day before the raid](screenshots/scouts.png)

![A raid at night, with the raid line under the clock](screenshots/raid.png)

### When the Hearth falls

The game over screen tells you how the settlement was lost and how long it lasted: days survived, raids repelled
and survived, and the world seed. Start a new game in a fresh world straight from there, or go back to the
title.

![The game over screen](screenshots/game-over.png)

### Saves and help

- Three save slots and an autosave at every dawn. Save from the pause menu; **Continue** and **Load** are on
  the title screen. A lost settlement's autosave is kept but can't be carried on.
- **How to Play**, on the title screen and in the pause menu, covers the goal, the days and raids, gathering,
  building, fighting and the controls.

![The How to Play page](screenshots/how-to-play.png)

## Controls

| Action | Key |
| --- | --- |
| Move, look | W A S D, mouse |
| Sprint, jump | Shift, Space |
| Strike or gather | Left click |
| Eat the food in hand | Right click |
| Pick up, open a door, use a station | E |
| Inventory and crafting | Tab or I |
| Hotbar | 1 to 8, or the mouse wheel |
| Drop what's in hand | Q |
| Build | B, then the mouse wheel picks a piece and left click places it |
| Turn stairs, demolish (in build mode) | R, X |
| Pause | Esc |

## What's coming

Hearth and Horde is in active development. These are the plans for later versions. They are plans, not
promises: details will change, and some may not make it.

**A settlement that runs itself.** Farming, and refugees who arrive when there is food to spare and a bed free.
Settlers take jobs (farmer, woodcutter, miner, builder, cook, guard) and work on their own; guards fight in the
raids, and everyone else shelters or takes up arms when you ring the bell. Settlers have names and die for good.
Upgrading the Hearth unlocks more and makes room for more people.

**More to find and fight.** Cave interiors to explore under the mountains, and metalwork: iron and then steel
tools and weapons from a furnace and a forge, and walls from wattle to timber palisade to stone. Roman ruins to
salvage, and Hun war camps out on the map that you can raid to weaken the next attack. New Hun raiders: archers,
torchbearers who burn wood, rams that break gates, mounted archers, and a chieftain every fourth raid.

**Polish.** Proper menus and settings, sound and music, an art pass, and a balanced game from start to finish.

**Later.** A release on Steam, then co-op for two to four players.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues). It helps to say which version you downloaded and, for
anything about a particular world, the world seed (shown on the game over screen).
