# Blacklist

*Exclude users, commands, blocks and entities from logging.*

`plugins/UniversalProtect/blacklist.txt` (Paper) or `config/universalprotect/blacklist.txt` (Fabric) defines what is **not** logged. The file is reloaded automatically when it changes (and with `/up reload`). Comments start with `//`.

## Example

```text
// Ignore users (also system users)
Notch
#tnt

// Ignore commands (prefix match)
/login
/register

// Ignore a block, entity or item
minecraft:stone
minecraft:zombie

// Only when this user does it
minecraft:shears@#dispenser
minecraft:water@#flow
```

## Syntax

| Entry               | Effect                                                      |
|---------------------|-------------------------------------------------------------|
| `Name`              | Everything this user does is ignored                        |
| `#name`             | Ignores a system user such as `#tnt`, `#fire`, `#dispenser` |
| `/command`          | Commands that start with this text                          |
| `minecraft:id`      | Always ignore this block, entity or item                    |
| `minecraft:id@user` | Ignore the id only when `user` caused it                    |

Upper and lower case do not matter.

> **Tip:** `minecraft:shears@#dispenser` is useful on servers with automatic sheep farms, where dispensers fill the log.

---

**Related pages:** [[Configuration]] · [[Per World Configuration]]
