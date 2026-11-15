# Rollback and Restore

*Revert and re-apply changes with a detailed preview.*

## Commands

```text
/up rollback u:Griefer t:2h r:30 #preview
/up apply
/up restore  u:Griefer t:2h r:30
/up undo
```

- `rollback` reverts changes, `restore` re-applies rolled back changes.
- A time (`t:`) is required.
- Without `r:` the radius is 10 blocks. In the console you must name the area, for example `r:#world` or `r:#global`.

## What can be rolled back?

| Kind                                            | Actions                                 | Behavior                                                                            |
|-------------------------------------------------|-----------------------------------------|-------------------------------------------------------------------------------------|
| Blocks, including block updates and item frames | `block`, `+block`, `-block`             | Old state is restored, including sign text and container extras                     |
| Container contents                              | `container`, `+container`, `-container` | Items are put back or removed, including full item data                             |
| Player inventories                              | `inventory`, `+inventory`, `-inventory` | Dropped, crafted and picked up items                                                |
| Killed mobs                                     | `kill`                                  | The mob is revived with its saved data. Villagers keep profession, level and trades |
| Spawned mobs                                    | `spawn`                                 | The mob is removed                                                                  |

## Preview

With `#preview` nothing changes on the server. The changes are only shown **on your client** and you get a detailed summary:

- **Scope**: area, time and filters
- **Log entries**: how many entries are affected
- **Blocks**: transitions such as `stone -> air`
- **Containers, entities and inventories**
- Buttons **[Apply]** and **[Cancel]**

Confirm with `[Apply]` or `/up apply`, discard with `[Cancel]` or `/up cancel`. A preview expires after `preview.timeout-seconds`.

> **Tip:** Always use `#preview` for large rollbacks. It costs nothing and shows exactly what will happen.

## Undo

`/up undo` reverts the last rollback or restore. Rolled back entries are flagged in the database and appear struck through in lookups. Rolling back twice does no harm.

## Tags

| Tag        | Effect                      |
|------------|-----------------------------|
| `#preview` | Show a preview first        |
| `#verbose` | More detailed result report |
| `#silent`  | No output                   |

## Performance

Large rollbacks are spread over many ticks (`rollback.time-budget-ms`), so the server keeps running smoothly.

## Commands like /fill (`#command`)

Block changes made with `/fill`, `/setblock` and `/clone` are logged and can be rolled back and restored with the tag `#command`. `execute ... run` is understood when the coordinates are absolute.

```text
/up rollback t:10m #command #preview      Commands of all players from the last 10 minutes
/up rollback u:Steve t:1h #command        Only Steve's commands
/up rollback t:1h #command r:50           Only within 50 blocks of you
/up restore t:10m #command                Re-apply them
/up lookup t:1h #command                  Only look at them
```

- The user is optional. Without `u:` the commands of all players are affected.
- Without `r:` the whole server is searched, not just 10 blocks.
- Containers and signs get their contents back.
- Logging can be turned off with `log.command-blocks`, see [[Configuration]].

Limits:

- Only commands run by players are tracked, not commands from the console or command blocks.
- A command that changes more than 262,144 blocks is not tracked.
- `execute` with relative coordinates (`~`, `^`) or with `at`, `positioned`, `in` or `align` is ignored.
- Commands run before this feature existed cannot be rolled back.

## Broken containers and duplicates

When a chest, barrel or shulker box was broken, the log keeps what was inside. Rolling the break back puts the chest and its contents back. The items that were taken out when the chest was broken would normally still exist, so UniversalProtect takes them back during the rollback. This works up to `rollback.reconcile-window-minutes` after the break (one day by default):

1. **Dropped items** of the same kind within `rollback.reconcile-radius` blocks of the container are removed.
2. **Picked-up items** (needs `log.inventory`; since 2.1.2 these pickups are logged even when `log.pickup` is off): players who picked up items near the container lose them again, from the inventory, the armor slots and the offhand.
3. **Moved items** (needs `log.container`): if such a player put the items into another container, they are taken from that container.
4. **The player who broke it** (`rollback.reconcile-breaker`): items of the container that no logged pickup explains are taken from him, from the inventory, the armor slots and the offhand. This also works for breaks that were logged before 2.1.2, but only while he is online.
5. **Offline players:** the items are written to `pending-reclaim.txt` and taken when the player next joins. Entries expire after 14 days. The console shows a `[Reclaim]` line.

The report shows the line **Duplicates prevented**. `/up undo` gives the items back to players and containers that were changed right away, but it cannot cancel entries that wait for offline players.

If the same rollback also removes a container that items were put into (for example a chest that was placed later), the items are taken out of that container first, so they do not fall to the ground.

Only items of the same kind (and with the same data) as the contents of the broken container are touched, and never more than that container held. A player who legitimately picked up the same kind of item near the container within the time window can lose it too, so use a shorter `rollback.reconcile-window-minutes` on busy farms. Turn the whole feature off with `rollback.reconcile-containers: false`.

## Broken blocks and duplicates

The same applies to every broken block, not only containers. If a player breaks a block and picks up its item, rolling the break back puts the block back, so the block would exist twice. With `rollback.reconcile-blocks` (on by default) the rollback also:

- removes the block item from the ground near the block,
- takes the item from the inventory, armor slots and offhand of the player who picked it up within five minutes of the break (needs `log.inventory`; the pickup log exists since 2.1.2),
- queues the item for players who are offline and takes it when they next join.

Never more items are taken than blocks were rolled back. Blocks whose drop differs from the block item (ores that drop raw materials, for example) are not covered. `/up undo` gives the items back to players who are online.

## Crash recovery

Every rollback and restore is journaled. If the server stops in the middle of one, it is resumed automatically a few seconds after the next start. The console shows a `[Recovery]` message. Not available with ClickHouse.

## Reports and audit

Long rollback reports are split into pages, use `/up view <n>`. Rollbacks, restores and undos are recorded in the staff audit log, see [[Investigation and Alerts]].

> **Fabric:** World names are dimension IDs. Use `#the_nether`, `#overworld` and `#the_end` instead of `#world_nether`, `#world` and `#world_the_end`. See [[Platforms]].

---

**Related pages:** [[Parameters and Tags]] · [[Purge]] · [[Troubleshooting]]
