# WaveSurvival for Valheim

A mod that turns a Valheim world into a wave survival game: gather, build, and fight through every land, wave after wave, alone or with friends.

Your normal game stays normal. The mod only starts from its own icon, and only works in worlds with **wave** in their name.

| | Download |
|---|---|
| **Windows** | [WaveSurvival-Windows.zip](https://github.com/marcantoinelou/wavesurvival/raw/main/WaveSurvival-Windows.zip) |
| **Linux** | [WaveSurvival-Linux.zip](https://github.com/marcantoinelou/wavesurvival/raw/main/WaveSurvival-Linux.zip) |
| **Mod manager** (Thunderstore Mod Manager, r2modman) | [WaveSurvival-Thunderstore.zip](https://github.com/marcantoinelou/wavesurvival/raw/main/WaveSurvival-Thunderstore.zip) |

You do not need the `.part1` and `.part2` files on this page. The installer uses them for updates.

**Contents:** [Before you start](#before-you-start) · [Windows](#install-on-windows) · [Linux](#install-on-linux) · [Mod manager](#install-with-a-mod-manager) · [First game](#your-first-game) · [Friends](#play-with-friends) · [Updates](#updates) · [Uninstall](#uninstall) · [Problems](#problems-and-fixes)

---

## Before you start

You need:

1. **Valheim on Steam.** The mod does not contain the game. In Steam, buy and install Valheim, start it once until you see the menu, then close it.
2. **An internet connection** for the installation. The installer also downloads the mod loader, BepInEx, by itself.

Good to know:

- Made and tested with Valheim 1.0.32. A later game update can break the mod until the mod is updated too.
- **Use a separate character for this mod.** In its worlds, dying destroys gear, and the ending empties your bag.

---

## Install on Windows

1. Close Valheim.
2. Download [WaveSurvival-Windows.zip](https://github.com/marcantoinelou/wavesurvival/raw/main/WaveSurvival-Windows.zip).
3. Right-click the zip and choose **Extract All...**, then **Extract**. Do not start anything from inside the zip.
4. Open the extracted folder and double-click **Install.cmd** (Windows may show it as just `Install`).
5. Wait until the black window says **Done**, then press any key to close it.

You now have an icon on your desktop: **Valheim WaveSurvival**.

- **With the mod:** double-click **Valheim WaveSurvival**.
- **Normal game:** start Valheim from Steam, as always.

You can delete the zip and the extracted folder afterwards, but keep them if you want to use `Uninstall.cmd` later.

**If Windows shows "Windows protected your PC":** Windows shows this for small programs it does not know. If you downloaded the zip from this page, click **More info**, then **Run anyway**.

---

## Install on Linux

This needs the **native Linux version** of Valheim from Steam, not the Windows version through Proton. The Linux installer has been tested less than the Windows one.

1. Close Valheim.
2. Download [WaveSurvival-Linux.zip](https://github.com/marcantoinelou/wavesurvival/raw/main/WaveSurvival-Linux.zip) and extract it.
3. Open a terminal in the extracted `WaveSurvival` folder and run this, **without sudo**:

   ```bash
   bash wavesurvival.sh
   ```

4. Wait until it says **Done**.

Or do all of it in a terminal:

```bash
cd ~/Downloads
curl -L -o WaveSurvival-Linux.zip https://github.com/marcantoinelou/wavesurvival/raw/main/WaveSurvival-Linux.zip
unzip -o WaveSurvival-Linux.zip
bash WaveSurvival/wavesurvival.sh
```

- **With the mod:** open Steam and log in, then start **Valheim WaveSurvival** from your applications menu. Or run:

  ```bash
  ~/.local/share/wavesurvival/wavesurvival.sh play
  ```

- **Normal game:** start Valheim from Steam, as always.

The installer needs `curl` or `wget`, and `unzip`, `python3` or `bsdtar`. Most systems already have them.

**Is it the native version?** In Steam, right-click Valheim > **Properties** > **Compatibility**. "Force the use of a specific Steam Play compatibility tool" must be **off**. If you switch it off, Steam downloads the Linux version.

**Steam as Flatpak or Snap:** the mod may not start with it. The normal Steam package is safer.

**Valheim in an unusual folder:** tell the installer where it is:

```bash
VALHEIM_DIR="/path/to/Valheim" bash wavesurvival.sh
```

---

## Install with a mod manager

Only if you already use Thunderstore Mod Manager or r2modman. **This version does not update itself.**

1. Download [WaveSurvival-Thunderstore.zip](https://github.com/marcantoinelou/wavesurvival/raw/main/WaveSurvival-Thunderstore.zip). Do not extract it.
2. In the mod manager, choose Valheim and make a new profile.
3. Install **BepInExPack Valheim** in that profile.
4. Go to **Settings** > **Import local mod** and choose the zip.
5. Click **Start modded**.

For each new version, download the zip here again and import it again.

---

## Your first game

1. Start the game with the mod.
2. Make a new character for the mod.
3. Make a **new world with `wave` in its name**, for example `wave1` or `MyWave`. In any other world the mod does nothing.
   - Leave the words `kraken` and `shadow` out of the name. They make special worlds: only the final sea battle, or only the fight against your own shadow.
4. Start the world. You have 8 minutes to gather and build before the first wave.

- **F7** starts the next wave right away (host only).
- **Boss waves wait** until the host presses F7.
- **Tab** shows the score.
- **Alone** you have 3 lives. **With friends** there are no lives: it is game over when everybody is dead at once.

---

## Play with friends

- **Everybody** needs the mod, and everybody needs the **same version**.
- One player hosts: start the wave world with **Start Server** switched on. The others join as in the normal game.
- Everybody starts the game from the **Valheim WaveSurvival** icon.

---

## Updates

**Windows and Linux installer:** automatic. Each time you start the game with the mod, it looks for a new version here and installs it first. If you skipped some versions, you go straight to the newest one. Without internet, you play with the version you have.

If a friend has a new version and you do not: close the game and start it again from the **Valheim WaveSurvival** icon.

**Mod manager:** not automatic. Download and import the zip again.

---

## Uninstall

Your worlds and characters are never touched. The wave progress of worlds you hosted is saved in a folder, and the uninstaller tells you where.

**Windows:** close Valheim, then double-click **Uninstall.cmd** in the extracted folder. If you deleted that folder, download and extract the zip again.

**Linux:** close Valheim, then run:

```bash
~/.local/share/wavesurvival/wavesurvival.sh uninstall
```

**Mod manager:** remove WaveSurvival from the profile, or delete the profile.

---

## Problems and fixes

| Problem | Fix |
|---|---|
| "Please unpack the whole zip into a folder first" | You started it from inside the zip. Right-click the zip > **Extract All...**, then start `Install.cmd` from the new folder. |
| "Valheim was not found" (Windows) | Install Valheim in Steam and start it once. Then run `Install.cmd` again. |
| "The Linux version of Valheim was not found" | Switch the forced compatibility tool off in Steam (see [Linux](#install-on-linux)), or use `VALHEIM_DIR`. |
| "Valheim is running. Close it first." | Close the game completely and try again. |
| "There is already another (older) mod loader" | Old mod files are in your Valheim folder. Remove the old mods first, then install again. |
| An error while downloading | Check your internet connection and run the installer again. |
| Nothing special happens in the game | Check that you started from the **Valheim WaveSurvival** icon, and that the world has `wave` in its name. |
| You cannot join a friend, or things look wrong together | Everybody closes the game and starts it again from the icon, so that all have the same version. |
| Linux: "Steam has to be open" | Open Steam, log in, then start the mod again. |
| The desktop icon is gone (Windows) | Run `Install.cmd` again. Your progress stays. |

### What the installer puts on your computer

- **Windows:** the mod is in `%LOCALAPPDATA%\WaveSurvival`. The Valheim folder gets two small files of the mod loader (`winhttp.dll` and `doorstop_config.ini`), switched off, so the normal game does not use them. There is also the desktop icon.
- **Linux:** everything is in `~/.local/share/wavesurvival`, plus one entry in your applications menu. Nothing goes into the Valheim folder.

Each file the installer downloads is checked before it is used.

---

*An unofficial fan-made mod, not made or supported by the makers of Valheim. It uses [BepInEx](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/) to load.*
