# Permissions

*Permission nodes and recommended setup.*

| Permission                    | Default | Grants                                                                              |
|-------------------------------|:-------:|-------------------------------------------------------------------------------------|
| `universalprotect.use`        |    OP   | Lookup, inspector, status, stats                                                    |
| `universalprotect.admin`      |    OP   | Rollback, restore, apply, cancel, undo, purge, alerts, reload, consumer, migrate-db |
| `universalprotect.networking` |    OP   | Allows client mods (Watson and similar) to receive results                          |

- `universalprotect.admin` includes `universalprotect.use`.
- For networking, `coreprotect.networking` is accepted as well.
- The inspector requires `universalprotect.use`.

## Example (LuckPerms)

```text
/lp group moderator permission set universalprotect.use true
/lp group admin permission set universalprotect.admin true
```

> **Warning:** `universalprotect.admin` allows rollbacks and purges. Only give it to people you fully trust.

---

**Related pages:** [[Commands]] · [[Networking]]
