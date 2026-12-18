# Trims SMP: performance tuning for 30-40 players

Edit these in your host's file manager after the server has started once, so the files exist. Restart after editing.
If a key isn't where this file says, your Paper version has moved it. Search the file for the last part of the name.

## RAM and startup flags

- **Allocate 8-10 GB** for 30-40 players with these plugins. More than about 12 GB won't help.
- If your host lets you edit the startup command, use the flags in `start.sh` (Aikar's flags). Many panels have an "Aikar's flags" toggle instead. Turn it on.

## `config/paper-world-defaults.yml`

| Setting | Value | Why |
|---|---|---|
| `chunks.max-auto-save-chunks-per-tick` | `8` | Smooths out autosave lag spikes |
| `chunks.prevent-moving-into-unloaded-chunks` | `true` | Stops elytra/boats outrunning chunk loading |
| `collisions.max-entity-collisions` | `2` | Mob farms lag much less |
| `environment.optimize-explosions` | `true` | Cheaper TNT and creepers |
| `misc.redstone-implementation` | `ALTERNATE_CURRENT` | Much faster redstone, same behaviour for most builds |
| `tick-rates.mob-spawner` | `2` | Spawners tick half as often |
| `chunks.entity-per-chunk-save-limit` | `arrow: 16`, `experience_orb: 16`, `snowball: 8`, `ender_pearl: 8` | Stops entity buildup that breaks chunks |

## `spigot.yml` (under `world-settings.default`)

| Setting | Value |
|---|---|
| `mob-spawn-range` | `6` (match simulation-distance) |
| `merge-radius.item` | `3.5` |
| `merge-radius.exp` | `4.0` |
| `entity-activation-range.animals` | `16` |
| `entity-activation-range.monsters` | `24` |
| `entity-activation-range.misc` | `8` |

## `bukkit.yml`

| Setting | Value |
|---|---|
| `spawn-limits.monsters` | `50` |
| `spawn-limits.animals` | `8` |
| `spawn-limits.water-animals` | `3` |
| `spawn-limits.ambient` | `1` |
| `ticks-per.monster-spawns` | `2` |

## Checking it works

- `/tps` should stay at **20**. Check `/mspt` too; under 40 is healthy.
- If it lags, run `/spark profiler start`, wait 5 minutes and run `/spark profiler stop`. Open the link it gives you; the heaviest entries are the cause.
