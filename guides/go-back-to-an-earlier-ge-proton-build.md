# How to go back to an earlier GE-Proton build without losing track of your save

A new GE-Proton build does not have to replace the old one. Each release unpacks into its own folder, and Steam lets you choose which build a game uses. The part to be careful with is your progress: after you switch, the game may open an older save and give no warning.

**What this guide is based on.** The folder paths and the Steam menu steps come from the [GE-Proton README](https://github.com/GloriousEggroll/proton-ge-custom#installation) and the [Proton FAQ](https://github.com/ValveSoftware/Proton/wiki/Proton-FAQ), read on 29 December 2026. In the parts we read, neither describes how to go back to an earlier build. The order of the steps, the backup and the save check are our advice. We have not tested this as a general procedure.

## Before you switch

1. **Write down the build you use now** and the one you want to return to, for example GE-Proton 11-20 and 11-19.
2. **Make a separate named save** in the game, then close the game and wait for Steam Cloud to finish syncing.
3. **Copy the game's prefix.** This is the folder that holds the Windows side of the game. It sits in the Steam library where the game is installed, under `steamapps/compatdata/<app ID>/`. The FAQ says saved games are stored there. Some games also save elsewhere, so copy that folder too if you know it.
4. **Keep the copy outside the Steam library** and leave it untouched.

Do not delete the `compatdata` folder to "start clean". Your saves may be inside it.

## Switch the build

1. **Check that the earlier build is installed.** For the native Steam package, GE-Proton builds go in `~/.steam/steam/compatibilitytools.d/`. If the one you want is missing, download its `.tar.gz` from the [GE-Proton releases](https://github.com/GloriousEggroll/proton-ge-custom/releases) and unpack it there:

   ```bash
   mkdir -p ~/.steam/steam/compatibilitytools.d
   tar -xf GE-Proton11-19.tar.gz -C ~/.steam/steam/compatibilitytools.d/
   ```

   Use the name of the file you downloaded. For Steam from Flathub the folder is `~/.var/app/com.valvesoftware.Steam/data/Steam/compatibilitytools.d/`. The GE-Proton README notes that neither its author nor Valve supports that package.

2. **Restart Steam** so it finds the new folder.
3. **Choose the build for this game.** Right-click the game, open **Properties → Compatibility**, turn on **Force the use of a specific Steam Play compatibility tool** and pick the earlier build.

## Check your progress

1. Load the named save itself. Do not use **Continue**, which may pick a different file.
2. Look for one recent thing you did: a finished quest, a new building, the last item you bought.
3. If it is missing, close the game before it saves again. Compare the save with your copy.

Our guide to [checking game saves after an update](https://lingedox.com/guides/verify-game-saves-after-updates?utm_source=ld-github&utm_medium=ld-referral&utm_campaign=ld-geproton-rollback) covers this in more detail.

## What we do not know

- Whether a prefix already used by a newer build works with an older one in your game. The sources above do not say. That is why the copy comes first.
- How Steam Cloud behaves when you switch builds. Check the save after the sync, not before.
- Whether anti-cheat or online features accept the earlier build. We have not checked.

We have one measured example. OpenTTD 15.3 went from GE-Proton 11-17 to 11-19 and back to 11-17, and the latest train route was preserved in two runs ([lab report](https://lingedox.com/lab/openttd?utm_source=ld-github&utm_medium=ld-referral&utm_campaign=ld-geproton-rollback)). It is an engineering reference only: OpenTTD has a native Linux version, and the result says nothing about other games.

## If it goes wrong

[Report a check](https://github.com/LinGeDox/lab-checks/issues/new?template=check-result.md) with the game, both GE-Proton builds and the first step that differed. Issues are public, so leave out personal information and private logs.

---

Text under [CC BY 4.0](../LICENSE).
