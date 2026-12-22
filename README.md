# Batman Modpack: BatBike eject plugin

The optional server plugin for [Batman Modpack](https://steamcommunity.com/sharedfiles/filedetails/?id=3831161329) on the Steam Workshop. It launches the BatBike out of the Batmobile. Everything else in the pack works without it.

**[Download Batman-Modpack-Plugin.zip](../../releases/latest/download/Batman-Modpack-Plugin.zip)**

By downloading, you agree to the [UVantage Terms of Service](https://uvantage.net/terms).

Only the server installs this. Players just need the Workshop mod.

## Install

You need an Unturned server with RocketMod.

1. If you have the older `Kaze.BatMobile.dll` or `Uvantage.BatMobile.dll` in `Rocket/Plugins`, remove it. This plugin replaces it.
2. Unzip the download into `Servers/<YourServer>/`, so you get `Rocket/Plugins/AtomicBatmobile.dll`.
3. Add `3831161329` to `File_IDs` in `Servers/<YourServer>/WorkshopDownloadConfig.json`.
4. Restart the server. The log should say `[AtomicBatmobile] Preflight OK`.

## Use

The BatBike ejects when the Batmobile is wrecked, or when the driver presses the first plugin hotkey (`,` by default). Riders are moved onto the bike.

## Settings

The first start writes `Rocket/Plugins/AtomicBatmobile/AtomicBatmobile.configuration.xml`.

| Setting | Default | What it does |
|---|---|---|
| `EjectOnWreck` | `true` | Eject when the Batmobile is destroyed |
| `EjectOnKey` | `true` | Eject when the driver presses the hotkey |
| `EjectPluginKey` | `0` | Which plugin hotkey, `0` to `4` |
| `EjectSeconds` | `7.5` | Length of the eject before the bike appears |
| `BikeForwardOffset` | `6.5` | How far ahead the bike appears, in metres |

## Other UVantage downloads

- [K9 Mod server plugin](https://github.com/theatomiclogic/K9-Mod-Plugin)
- [Companion Dog singleplayer module](https://github.com/theatomiclogic/Companion-Dog-Module)

## Help

Questions or bugs: open an issue here, or ask in the [UVantage Discord](https://discord.gg/NuktZyWCWX). You don't need Discord to download anything.

## Terms

Free to use. By using this you agree to the [UVantage Terms of Service](https://uvantage.net/terms).
