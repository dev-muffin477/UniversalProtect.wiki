# Per-World Configuration

*Override logging options for single worlds.*

You can override the `log.*` switches for single worlds. Create a file named after the world in `plugins/UniversalProtect/`, for example `world_nether.yml`:

```yaml
log.chat: false
log.kills: false
log.pickup: true
```

- Only the keys in the world file differ. Everything else comes from `config.yml`.
- Apply with `/up reload`. The console confirms each loaded file.
- All `log.*` keys from [[Configuration]] are allowed.

## Examples

**Do not log anything in a lobby world** (`lobby.yml`):

```yaml
log.block: false
log.container: false
log.items: false
log.kills: false
```

**Log pickups only in the mining world** (`mining.yml`):

```yaml
log.pickup: true
```

## World names on Fabric

On Fabric the world files live in `config/universalprotect/`. The file name can be a short name (`the_nether`, `nether`, `overworld`, `end`) or a dimension ID with an underscore for the colon, for example `the_nether.yml`. World names are dimension IDs such as `minecraft:the_nether`.

---

**Related pages:** [[Configuration]] · [[Blacklist]]
