# Configuration

*All options of config.yml.*

All settings live in `plugins/UniversalProtect/config.yml`. Apply changes with `/up reload`.

## What is logged (`log.*`)

| Key                 | Default | Description                                                                     |
|---------------------|:-------:|---------------------------------------------------------------------------------|
| `log.block`         |   Yes   | Placing and breaking blocks, explosions, fire, buckets                          |
| `log.block-changes` |   Yes   | State changes such as grass → path. Logged as `-block` (old) and `+block` (new) |
| `log.container`     |   Yes   | Chests, barrels, furnaces, hoppers and similar                                  |
| `log.items`         |   Yes   | Dropping, throwing, shooting, destroying, creative items, broken tools          |
| `log.pickup`        |    No   | Picking up items (creates a lot of entries)                                     |
| `log.interact`      |   Yes   | Doors, levers, buttons, using chests                                            |
| `log.signs`         |   Yes   | Sign text                                                                       |
| `log.frames`        |   Yes   | Item frames and paintings                                                       |
| `log.chat`          |   Yes   | Chat messages                                                                   |
| `log.commands`      |   Yes   | Commands                                                                        |
| `log.kills`         |   Yes   | Mob and player kills                                                            |
| `log.deaths`        |   Yes   | Player deaths                                                                   |
| `log.sessions`      |   Yes   | Logins and logouts                                                              |
| `log.inventory`     |   Yes   | Crafting, dropping and picking up in player inventories                         |
| `log.spawns`        |   Yes   | Spawn eggs, armor stands, boats                                                 |
| `log.usernames`     |   Yes   | Username changes                                                                |
| `log.trades`        |   Yes   | Villager trades (`sell` / `buy`)                                                |
| `log.ender`         |   Yes   | Ender chest contents                                                            |

## Other options

| Key                       | Default                      | Description                                                        |
|---------------------------|------------------------------|--------------------------------------------------------------------|
| `alerts.blocks`           | diamond ores, ancient debris | Blocks that trigger `/up alerts`                                   |
| `alerts.cooldown-seconds` | `10`                         | Minimum time between identical alerts                              |
| `auto-purge-days`         | `0`                          | Automatically delete entries older than this many days (`0` = off) |
| `lookup.default-lines`    | `15`                         | Lines per lookup page                                              |
| `lookup.max-lines`        | `100`                        | Upper limit for `lookup 1:N`                                       |
| `preview.max-blocks`      | `20000`                      | Maximum size of a preview                                          |
| `preview.timeout-seconds` | `120`                        | A preview expires after this time                                  |
| `rollback.time-budget-ms` | `20`                         | Maximum time per tick that a rollback may use                      |
| `networking.enabled`      | `true`                       | Networking API for client mods                                     |

## Database section

```yaml
database:
  type: duckdb        # duckdb | sqlite | mysql | clickhouse
```

All database options are described in [[Databases]].

> **Tip:** You can override every `log.*` option for single worlds, see [[Per-World Configuration]].

---

**Related pages:** [[Per World Configuration]] · [[Databases]] · [[Blacklist]]
