# Hearth and Horde

**A first-person survival builder for Windows PC, set on the Roman Danube frontier in the 440s AD.**

Attila's Huns are on the move, and you have led a band of refugees to the empty frontier. Place your Hearth, gather
wood, stone and flint, and raise walls round the fire. Farm the land, and others will come to live by it, take up jobs
and stand guard with you. The Huns come on the night of every fifth day, and in greater numbers as time goes on. Keep the Hearth
burning: if it is destroyed, the settlement is lost.

![A settlement at dusk, with its stone ring round the Hearth](screenshots/settlement-dusk.png)

> **Version 0.3.0 brings your friends.** Up to four of you can build, farm and hold the walls of one settlement together, over
> the internet with a short code or on your own network. It is still in development, and feedback is very welcome.

This repository only hosts the downloads. The game's source code is private.

- [Download and run](#download-and-run)
- [Playing together](#playing-together)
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

**Needs:** Windows 10 or 11, 64-bit, and a graphics card that supports DirectX 12. The window size, full screen and the
graphics level are under **Settings**.

**Saves from version 0.2** load as they are, and can be hosted for friends. **Saves from version 0.1** still load, on the world they were made on: that one has no caves to enter, no ruins and no war
camps. Start a new game to see those.

To remove the game, delete its folder. Saves, settings and achievements are kept in
`%USERPROFILE%\AppData\LocalLow\will285\Hearth and Horde`; delete that folder too to remove them.

## Playing together

Two to four players share one settlement. One of you hosts; the others join. Everybody needs the same version of the game.

**Over the internet**

1. The host opens **Play Together** on the title page, chooses **Online, by a code** under "How friends join", and hosts a new game or a saved one.
2. The game shows a code of six letters and digits, also in the pause menu, with a button to copy it. Send it to your friends.
3. They open **Play Together**, choose the same way, type the code and press **Join**.

**On your own network**

1. The host chooses **On your network** instead. Windows may ask whether to let the game through the firewall the first time: allow it on private networks.
2. The friends choose it too, and type the address that the host finds on the Play Together page.

**Good to know**

- The host's machine runs the game. When the host leaves, it ends for everyone; the host's save keeps every player's character and things for next time.
- Raids grow with the number of players.
- Opening a menu doesn't stop the game while others are in it.
- If a friend's connection breaks, the game tries for half a minute to bring them back to where they stood.

**What goes online.** Nothing at all when you play alone, or by address on your own network, where the game talks only to your friends' machines. When you host online or join by a code, the game uses Unity's online services: it signs in
without an account or a name, and the game's traffic, with the names you gave yourselves, goes through Unity's relay. Unity's services see your IP address, as any website does, and keep an id for your machine. If you are
under 13, don't play online.

Online play is new, and so far it has only been tried on one machine, not yet between two homes. If joining fails or something looks different on your two screens, please open an [issue](../../issues).

## Features

### A new frontier from every seed

Each game is played on a world about 2 km across, grown from a seed: meadow and pine woods, rocky hills, cliffs and
snow-capped mountains, closed in by mountains or the river. Type a number or a word as the seed, or leave it empty for a
random one. The same seed always makes the same world, so you can play a good one again or share it.

- **Three difficulties.** Gentle has smaller raids, slower hunger and refugees who join more readily; Standard is the game
  as it is meant to be; at Harsh the raids grow much bigger. Days can be short, standard or long.
- **A map and a compass** that fill in as you explore.

![Woods on the frontier](screenshots/landscape.png)

### Build round the Hearth

- **Snap-together pieces**: foundations, walls, doors, gates, floors, stairs, roofs, spike rows and guard posts, with a
  ghost that shows where a piece will stand, what it costs and, when it won't fit, why.
- **Wattle, timber, stone.** Raise the Hearth to build in tougher materials, reach further out and house up to 14
  settlers. Pieces are upgraded where they stand.
- **Fire.** Wattle burns fast and spreads, timber slowly, stone not at all. Keep a well and a bucket at hand.

![Build mode inside a stone ring](screenshots/build.png)

### Farms and the people who come

Dig farm plots, sow grain and peas, and cook them into food that fills. When a bed stands free and there is food in the
chests, a refugee comes at dawn and settles in.

- **Jobs.** Farmers, woodcutters, builders, cooks, miners, smiths and guards take up the work sites you build and get on
  with it by themselves. Change anyone's job from the settlement screen.
- **Guards and the bell.** Guards fight with the weapons in your chests; give them bows and a raised platform and they
  shoot over the wall. Ring the bell to call everyone to arms. Settlers who die are gone for good.

![Farmers and guards by the walls, with crops in the plots](screenshots/farm.png)

![The settlement screen](screenshots/settlement.png)

### From flint to steel

Start with sticks and flint. Then build a workbench, a charcoal kiln, a bloomery and a forge: iron tools, swords, bows
and mail, and at the highest Hearth level, steel.

![The forge](screenshots/forge.png)

### Caves, ruins and war camps

- **Caves** under the mountains hold iron, wolves, and a bear in the deepest chamber. Bring a torch.
- **Roman ruins** out in the wilds hold cut stone, scrap iron and strongboxes.
- **Hun war camps** are where the raids come from. Break in and strike down a camp's standard, and the next raid it sends
  is much smaller.

![A cave mouth in the hillside](screenshots/cave.png)

### A raid every fifth night

Scouts show the day before which side the Huns will come from. Then they come, after dark, and
the raids grow with their number and with your settlement, up to a limit:

- raiders on foot who hack down whatever stands between them and your fire,
- archers, and torchbearers who set light to what burns,
- a ram and its crew for your gate,
- horse archers who ride circles round you,
- and every fourth raid, a chieftain under his own banner.

![Huns set light to a hut outside the walls](screenshots/raid.png)

Kill them all, or hold until dawn. When the Hearth falls, the settlement is lost, and the last page tells you how long it
stood.

### The rest

- A short list of things to do leads you to the first raid, and How to Play has everything else.
- Three save slots and an autosave at every dawn.
- Twenty achievements.
- Settings for the keys, the mouse, graphics, sound, the size of the text and the sway of the camera. The menus can be
  used with a keyboard or a gamepad.

![The title screen](screenshots/title.png)

## Controls

These are the keys the game starts with. Keys and mouse buttons can be changed under **Settings**; the mouse wheel and the
gamepad's buttons stay as they are.

| Action | Keyboard and mouse | Gamepad |
| --- | --- | --- |
| Move, look | W A S D, mouse | Left stick, right stick |
| Sprint, jump | Shift, Space | Press left stick, A |
| Strike or gather; draw a bow | Left click | Right trigger |
| Eat or wear what's in hand | Right click | Left trigger |
| Pick up, open, sow, use a station, ring the bell | E | X |
| Inventory and crafting | Tab or I | View |
| Settlement and event log | L | D-pad left |
| Raise the Hearth or a piece | U | Y |
| Hotbar | 1 to 8, or the mouse wheel | Shoulder buttons |
| Drop what's in hand | Q | B |
| Build | B, then the wheel picks a piece and left click places it | D-pad up |
| Turn stairs, demolish (in build mode) | R, X | D-pad right, D-pad down |
| Map | M | Press right stick |
| Pause | Esc | Menu |

## What's coming

Nothing is promised, and what players say about this version counts. Next is work on making the settlement a fortress against
the Huns. A release on Steam may come later.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues). It helps to say which version you downloaded and, for
anything about a particular world, the world seed (shown on the pause menu and the game over screen).
