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

---

**Related pages:** [[Databases]] · [[Configuration]]
