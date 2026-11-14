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

## More commands

- `universalprotect.use` also covers `/up view`, `/up page` and `/up near`.
- `universalprotect.admin` also covers `/up investigate`, `/up timeline`, `/up audit`, `/up compact`, `/up clear` and `/up import-coreprotect`.
- Staff alerts go to everyone with `universalprotect.admin` who has alerts turned on.

Admin commands, and lookups on other players, are written to the staff audit log (`/up audit`).

## Fabric

Permissions are checked through [LuckPerms](https://luckperms.net/) or any mod that provides the Fabric Permissions API. Without one, operators (permission level 2) have all permissions above and everyone else only has the commands that need no permission. The permission nodes are the same on both platforms.

---

**Related pages:** [[Commands]] · [[Networking]]
