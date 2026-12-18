# Trims SMP: setup pack

A Paper server for Java Edition, 30-40 players, whitelisted survival.

## Files

| File | Where it goes |
|---|---|
| `server.properties` | Server root (replace the existing file) |
| `server-icon.png` | Server root (64×64; it shows in the multiplayer list) |
| `start.sh` | Only if your host allows a custom startup command |
| `PLUGINS.md` | Which plugins to install |
| `RANKS.md` | Console commands that set up the ranks |
| `TUNING.md` | Lag settings for 30-40 players |

## Setup order

1. **In your host panel**, choose **Paper** on the latest stable Minecraft version. Allocate **8-10 GB RAM**. Turn on Aikar's flags if the panel offers them.
2. **Start the server once** so it creates its files, then stop it. Accept the EULA if the panel asks.
3. **Upload** `server.properties` and `server-icon.png` to the root.
4. **Install the plugins** from `PLUGINS.md` into `/plugins`, then start the server.
5. **Apply the settings** in `TUNING.md`, then restart.
6. **Set up the ranks.** Paste the commands from `RANKS.md` into the console, then run `lp user <you> parent set admin` and `whitelist add <you>`.
7. **Pre-generate the world** before opening. This is the biggest single fix for lag:
   ```
   worldborder center 0 0
   worldborder set 10000
   chunky radius 5000
   chunky start
   ```
   Then switch with `chunky world world_nether`, run `chunky radius 1250` and `chunky start`. It takes a while; run it overnight.
8. **Protect spawn.** Use the WorldEdit wand (`//wand`) to select the spawn area, then run `/rg define spawn` and `/rg flag spawn build deny`. Stand at spawn and run `/setspawn`.
9. **Whitelist your players** with `whitelist add <name>`, and you're live.

## Running it day to day

- **Griefing:** `/co inspect` (or `/co i`) and click a block to see who changed it. Undo with `/co rollback u:<name> t:2d r:#global`.
- **Lag:** follow the spark steps at the bottom of `TUNING.md`.
- **Backups:** turn on daily automatic backups in your host panel, and test a restore once.
- **Updates:** when a new Minecraft version comes out, wait until Paper *and* your core plugins (Essentials, WorldGuard, CoreProtect) support it before you update.
