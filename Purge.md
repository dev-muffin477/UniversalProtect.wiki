# Purge

*Delete old data safely.*

Deletes old entries from the database. At least 24 hours of data always remain (`t:1d` or more).

## Examples

```text
/up purge t:30d                        Everything older than 30 days
/up purge t:30d r:50                   Only within a radius of 50
/up purge t:30d r:#world_nether        Only in this world
/up purge t:30d i:stone                Only entries involving stone
/up purge t:30d a:kill e:villager      Only villager kills
/up purge t:30d #optimize              Then compact the database
/up purge #optimize                    Only compact the database
```

## Parameters

| Parameter     | Meaning                                                         |
|---------------|-----------------------------------------------------------------|
| `t:`          | Entries older than this are deleted (minimum `1d`)              |
| `r:`          | Radius or world (`r:#world_nether`)                             |
| `i:`          | Block or item type                                              |
| `a:` and `e:` | For `a:kill` or `a:spawn`, `e:` names the entity type to delete |
| `u:`          | Only entries of these users                                     |

## Tags

| Tag         | Meaning                                                 |
|-------------|---------------------------------------------------------|
| `#optimize` | Compacts the database after deleting. Can be used alone |
| `#silent`   | No output                                               |

## Automatic purge

Set `auto-purge-days: 90` in `config.yml`. Entries older than 90 days are then deleted automatically, one run after startup and then every 24 hours.

> **Warning:** A purge cannot be undone. Back up your database before large purges.

## Compaction

Instead of deleting, `/up compact` summarises old block entries. Groups of at least 3 entries of the same player, action and block within one chunk and day are replaced by a single summary row (`a:agg`). The totals stay searchable, the single positions are lost, and summary rows cannot be rolled back. The last 7 days always stay in full detail.

```text
/up compact t:30d #dry     Show what would be replaced
/up compact t:30d          Compact entries older than 30 days
```

Set `retention.aggregate-after-days: 30` in [[Configuration]] to run it automatically after startup and then every 24 hours.

## Storage per log type and clearing

`/up stats` shows how much space each kind of log uses, for example:

```text
Storage by log type (approx.):
   Block Logs » 1.20 GB (9400000 rows)
   Container Logs » 450.0 MB (2100000 rows)
   Entity Logs » 120.0 MB (800000 rows)
   Chat Logs » 80.0 MB (600000 rows)
```

With DuckDB and SQLite the sizes are the real database file split proportionally by the size of the rows. With MySQL and ClickHouse the file size is not known to the server, so the sizes are estimates of the stored text.

To free space you can delete a whole log type, or only its old entries:

```text
/up clear blocks t:30d       Block logs older than 30 days
/up clear chat               All chat and command logs
/up clear confirm            Really delete (within 60 seconds)
/up clear cancel             Cancel
```

| Category       | Log types it contains                 |
|----------------|---------------------------------------|
| `blocks`       | block                                 |
| `containers`   | container, inventory                  |
| `items`        | item                                  |
| `entities`     | kill, spawn, death, frame             |
| `chat`         | chat, command                         |
| `players`      | session, teleport, username           |
| `interactions` | interact, sign                        |

- `/up clear` first shows how many rows will be deleted and waits for `/up clear confirm`. The request expires after 60 seconds.
- `t:` is optional and must be at least `1d`. Without it the whole category is cleared.
- The database is compacted afterwards, so the file shrinks on SQLite, DuckDB, MySQL and ClickHouse.
- The staff audit log can not be cleared. Cleared rows can not be rolled back.
- The command needs `universalprotect.admin` and appears in the audit log. It can be posted to Discord by adding `clear` to `discord.audit-events`.

> **Warning:** Clearing cannot be undone. Back up your database before large clears.

> **Fabric:** World names are dimension IDs. Use `#the_nether`, `#overworld` and `#the_end` instead of `#world_nether`, `#world` and `#world_the_end`. See [[Platforms]].

---

**Related pages:** [[Databases]] · [[Configuration]]
