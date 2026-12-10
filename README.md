# Plank & Hearth

A small top-down settlement-building game in pixel art. Cut trees, saw planks, quarry stone, farm, mine and
smelt, and keep the goods flowing between your buildings. Your settlers carry everything on foot. Grow your
land with towers, train soldiers and take on a rival tribe, alone or against a friend.

Includes a short campaign, Free Play on island maps (128 to 512 tiles, with or without an AI rival) and
2-player multiplayer.

## Download

**Download the latest version from [Releases](../../releases/latest).** Get the `.zip` file there.

Windows 10/11, 64-bit. You don't install anything: it is one `.exe` file.

## Start the game

1. Unzip the file (right-click → **Extract All...**).
2. Open the folder and double-click **PlankAndHearth.exe**.
3. Windows may show **"Windows protected your PC"**. The game is new and not signed, so Windows doesn't know it
   yet. Click **More info**, then **Run anyway**.
4. On PCs with **Smart App Control** switched on, Windows may block the game with no "Run anyway" button
   (Smart App Control only allows signed or well-known programs). The game can't run on such a PC unless Smart
   App Control is turned off. That is a security setting, so only turn it off if you want to.

Your saves and settings are kept in `%APPDATA%\Godot\app_userdata\ClaudeGame\`. F12 saves a screenshot to the
`screenshots` folder there.

## Play with a friend

Both of you need **the same version** of the game. The game refuses to connect if the versions differ: then
download the latest release again.

**The host** (the player who starts the game):
1. Main menu → **Multiplayer** → type your name → **Host Game**.
2. Pick the map size and seed. Leave the port at **24680**. Press **Open lobby**.
3. The first time, Windows asks whether the game may use the network. Tick **Private networks** only (not Public)
   and press **Allow access**.
4. Find your address: press the Windows key, type `cmd`, press Enter, type `ipconfig`, press Enter. Look for
   **IPv4 Address** (for example `192.168.1.20`). Tell your friend this number.
5. When your friend shows up in the lobby as **ready**, press **Start game**.

**The friend:**
1. Main menu → **Multiplayer** → type your name → **Join Game**.
2. Type the host's address, leave the port at **24680** and press **Join**.
3. In the lobby, tick **Ready**. The game starts when the host presses Start.

This works on the same home network (same Wi-Fi). To play over the internet without changing your router, both
of you can install a free private-network tool such as [Tailscale](https://tailscale.com). Join with the
host's Tailscale address (it looks like `100.x.y.z`).

In the game: **Enter** = chat, **Esc** = pause menu (Surrender is there). You win when you capture the other
player's last tower.

## Controls

Arrows/WASD or the mouse at the screen edge = move, mouse wheel = zoom, click = info, right-click / Esc = cancel,
B = build panel, M = minimap, Tab = statistics, 1/2/3 = game speed, F5 = save, F9 = load, F1 = help,
F11 = fullscreen.

---

This repository only holds the game downloads (see Releases). It contains no source code.
