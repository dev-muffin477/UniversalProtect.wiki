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

---

**Related pages:** [[Parameters and Tags]] · [[Purge]] · [[Troubleshooting]]
