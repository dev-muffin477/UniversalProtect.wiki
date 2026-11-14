# Commands

*Complete command reference.*

Main command: `/up` (aliases: `/universalprotect`, `/uprotect`)

## For everyone with `universalprotect.use`

| Command                     | Description                                                    |
|-----------------------------|----------------------------------------------------------------|
| `/up help`                  | Show the help                                                  |
| `/up inspect` (`i`)         | Toggle the [[Inspector]]                              |
| `/up lookup <params>` (`l`) | Search the log, see [[Parameters and Tags]] |
| `/up lookup 2:10`           | Page 2 with 10 lines per page                                  |
| `/up near`                  | Lookup within a radius of 5 blocks                             |
| `/up page [n[:lines]]`      | Another page of your last lookup                               |
| `/up stats`                 | Database statistics and storage per log type                                            |
| `/up status`                | Version, database and logging state                            |

## More commands

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/up view <n>` | `universalprotect.use` | Show page n of the last long report (help, investigate, timeline, audit, rollback report) |
| `/up investigate [r:15] [t:2h]` (`inv`, `incident`) | `universalprotect.admin` | Incident report for the area around you, in-game only. See [[Investigation and Alerts]] |
| `/up timeline <player\|#entity> [t:24h] [a:...]` (`tl`) | `universalprotect.admin` | Chronological activity of a player or an entity |
| `/up audit [t:7d] [u:<staff>]` | `universalprotect.admin` | Staff action log |
| `/up compact t:<time> [#dry]` | `universalprotect.admin` | Summarise old block entries, see [[Purge]] |
| `/up import-coreprotect ...` (`import`) | `universalprotect.admin` | Import CoreProtect data, **console only**. See [[Migrating from CoreProtect]] |

`/up rollback` and `/up restore` also accept the tag `#command`, see [[Rollback and Restore]].

## Output limit

No reply is longer than 20 chat lines, wrapped lines included. Longer results are split into pages with clickable **Prev** and **Next** buttons. `/up page` continues a lookup, `/up view <n>` any other report.

## For admins with `universalprotect.admin`

| Command                        | Description                                                    |
|--------------------------------|----------------------------------------------------------------|
| `/up rollback <params>` (`rb`) | Undo changes, see [[Rollback and Restore]] |
| `/up restore <params>` (`rs`)  | Re-apply rolled back changes                                   |
| `/up apply`                    | Confirm a `#preview`                                           |
| `/up cancel`                   | Discard a `#preview`                                           |
| `/up undo`                     | Revert your last rollback or restore                           |
| `/up purge t:30d`              | Delete old data, see [[Purge]]                            |
| `/up clear <category> [t:<time>]` | Delete a log type or its old entries to save space, see [[Purge]] |
| `/up migrate-db <type>`        | Switch databases, **console only**, see [[Databases]] |
| `/up alerts`                   | Toggle ore alerts for yourself                                 |
| `/up consumer`                 | Pause or resume logging                                        |
| `/up reload`                   | Reload `config.yml`, world files and the blacklist             |

## Tab completion

Parameters, tags, players, worlds, blocks and entities are completed automatically. Parameters you already used are not suggested again, and the short and long forms (`u:` and `user:`) count as the same.

---

**Related pages:** [[Parameters and Tags]] · [[Actions]] · [[Lookup Examples]]
