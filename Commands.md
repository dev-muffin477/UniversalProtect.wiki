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
| `/up stats`                 | Database statistics                                            |
| `/up status`                | Version, database and logging state                            |

## For admins with `universalprotect.admin`

| Command                        | Description                                                    |
|--------------------------------|----------------------------------------------------------------|
| `/up rollback <params>` (`rb`) | Undo changes, see [[Rollback and Restore]] |
| `/up restore <params>` (`rs`)  | Re-apply rolled back changes                                   |
| `/up apply`                    | Confirm a `#preview`                                           |
| `/up cancel`                   | Discard a `#preview`                                           |
| `/up undo`                     | Revert your last rollback or restore                           |
| `/up purge t:30d`              | Delete old data, see [[Purge]]                            |
| `/up migrate-db <type>`        | Switch databases, **console only**, see [[Databases]] |
| `/up alerts`                   | Toggle ore alerts for yourself                                 |
| `/up consumer`                 | Pause or resume logging                                        |
| `/up reload`                   | Reload `config.yml`, world files and the blacklist             |

## Tab completion

Parameters, tags, players, worlds, blocks and entities are completed automatically. Parameters you already used are not suggested again, and the short and long forms (`u:` and `user:`) count as the same.

---

**Related pages:** [[Parameters and Tags]] · [[Actions]] · [[Lookup Examples]]
