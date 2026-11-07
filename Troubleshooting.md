# Troubleshooting

*Diagnose startup, logging and rollback problems.*

## The plugin does not start

| Symptom                              | Cause and solution                                                                                                                                    |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Could not open the duckdb database` | Driver not loaded or file locked. Paper needs internet on first start to download the drivers. The file must not be used by a second server instance. |
| `Unknown database.type`              | Typo in `database.type`. Allowed: `duckdb`, `sqlite`, `mysql`, `clickhouse`.                                                                          |
| MySQL: `Access denied`               | Check user, password and rights. The database must exist.                                                                                             |
| ClickHouse: connection error         | Check the HTTP port (default 8123) and the `ssl` setting.                                                                                             |
| Wrong Java version                   | Minecraft 26.3 and this plugin need Java 25.                                                                                                          |

## Nothing is being logged

1. Run `/up status`. If it shows **Paused**, enable logging again with `/up consumer`.
2. Check the matching `log.*` option in `config.yml` and in the world file (`<world>.yml`).
3. Check `blacklist.txt` for the user, block or command.
4. During a migration entries are queued and written afterwards.

## Lookup returns nothing

- Check the spelling of the name in `u:` (case does not matter).
- The time span may be too small. Try `t:7d`.
- Lookup defaults to `#global`. Limit it with `r:` if you get too much.
- Use valid actions, see [[Actions]].

## Rollback changes nothing

- `t:` is required. The default radius is 10 blocks.
- The entries may already be rolled back (struck through in a lookup).
- Use `#preview` to see what would happen.
- Only these actions can be rolled back: `block`, `container`, `inventory`, `kill`, `spawn`.
- Mobs can only be revived when their data was saved at the time of the kill.

## The database is too large

- Set `auto-purge-days` in `config.yml`.
- Delete selectively: `/up purge t:30d a:kill`.
- `/up purge #optimize` compacts the file.
- Disable `log.chat`, `log.pickup` or `log.commands` if you do not need them.

## Migration fails

- The command only works in the **console**.
- On failure the old database stays active. Check the console message and the credentials of the target database.
- Use `--full-validation` to verify the data row by row after copying.

## Reporting a problem

Please include: server software and version, plugin version (`/up status`), the database engine and the relevant console excerpt.

---

**Related pages:** [[FAQ]] · [[Databases]] · [[Configuration]]
