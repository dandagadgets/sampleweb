# Trims SMP: plugin list

Get every plugin from its official page (Hangar, Modrinth, SpigotMC or GitHub releases), and pick the build for your exact Paper version. Drop the `.jar` files into `/plugins` and restart the server. **Don't download from re-upload sites.**

## Core (install all of these)

| Plugin | What it's for |
|---|---|
| **LuckPerms** | Ranks and permissions. Setup commands are in `RANKS.md`. |
| **EssentialsX** + **EssentialsXChat** + **EssentialsXSpawn** | /home, /tpa, /spawn, /msg, kits, moderation commands, chat formatting |
| **Vault** (or its maintained fork **VaultUnlocked**) | The bridge that lets Essentials, LuckPerms and chat plugins work together |
| **CoreProtect** | Logs every block and container change. Use `/co rollback` after griefing. Essential on an SMP. |
| **spark** | Lag profiler. Run `/spark profiler` when TPS drops. |
| **Chunky** | Pre-generates the world so exploring doesn't cause lag (see `README.md`) |
| **WorldEdit** + **WorldGuard** | Protects spawn and builds regions |
| **TAB** | Tab list header/footer, rank prefixes above names |

## Strongly recommended for 30-40 players

| Plugin | What it's for |
|---|---|
| **DiscordSRV** | Links Discord and in-game chat, plus join and death messages |
| **Grim** | Anticheat. Pairs with `allow-flight=true`. |
| **BlueMap** | A live 3D web map of the world. Players love it. (Your host must allow an extra port.) |

## Optional

| Plugin | When to add it |
|---|---|
| **GriefPrevention** | Add this if players can't be fully trusted. It gives golden-shovel land claims. |
| **Simple Voice Chat** | Proximity voice chat. Each player also needs the client mod, and it needs a UDP port from your host. |
| **Geyser** + **Floodgate** | Lets Bedrock players (console/mobile) join |
| **ViaVersion** | Lets newer clients join while you're waiting on a Paper update |

## Configs to change after the first start

- `plugins/Essentials/config.yml`
  - `sethome-multiple: default: 3`. This gives members 3 homes; `RANKS.md` grants the permission that enables it.
  - `teleport-cooldown: 5` and `teleport-delay: 3`
  - `newbies: spawnpoint: none`. Then stand at spawn and run `/setspawn`.
  - `chat: format: '{DISPLAYNAME}&7: &f{MESSAGE}'`
- `plugins/CoreProtect/config.yml`: keep the defaults. Purge old data monthly with `/co purge t:60d`.
