# Installation

*Requirements, setup steps and updating for Paper and Fabric.*

UniversalProtect runs **server-side only** on both platforms. Players do not need to install anything. Choose your platform: [Paper](#paper) or [Fabric](#fabric). See [[Platforms]] for all differences.

## Paper

### Requirements

| Requirement            | Details                                                                                          |
|------------------------|--------------------------------------------------------------------------------------------------|
| Minecraft              | 26.3 (first release)                                                                             |
| Server                 | [Paper](https://papermc.io) for Minecraft 26.3                                                   |
| Java                   | Java 25                                                                                          |
| Internet (first start) | Paper downloads the DuckDB, ClickHouse and MySQL drivers automatically. SQLite ships with Paper. |

### Steps

1. Download or [[build|Building-from-Source]] `UniversalProtect.jar`.
2. Put the jar into your server's `plugins/` folder.
3. Start the server. The plugin creates its files in `plugins/UniversalProtect/`:

   | File              | Purpose                                                  |
   |-------------------|----------------------------------------------------------|
   | `config.yml`      | Main configuration, see [[Configuration]]   |
   | `blacklist.txt`   | Things that are never logged, see [[Blacklist]] |
   | `database.duckdb` | The default database                                     |

4. Optionally edit `config.yml` and run `/up reload`.
5. Grant permissions, see [[Permissions]]. By default only operators can use the plugin.

> **Note:** The first start can take a few seconds longer while Paper downloads the database drivers.

### Updating from an older version

If the plugin finds an existing `database.db` (SQLite) and no `database.type` in your config, it keeps using SQLite so nothing is lost. You can switch to DuckDB later without downtime, see [[Databases]].

### Uninstalling

Stop the server, remove the jar and delete `plugins/UniversalProtect/` if you no longer need the data.

## Fabric

### Requirements

| Requirement | Details                                                                              |
| :---------- | :----------------------------------------------------------------------------------- |
| Minecraft   | 26.3 (first release)                                                                 |
| Server      | [Fabric](https://fabricmc.net/use/server/) server with Fabric Loader 0.20.0 or newer |
| Dependency  | [Fabric API](https://modrinth.com/mod/fabric-api) for Minecraft 26.3                 |
| Java        | Java 25                                                                              |
| Environment | Server-side only. Players can join with a vanilla client                             |

The database drivers (DuckDB, SQLite, MySQL, ClickHouse) are bundled in the mod. No internet access is needed on the first start.

### Steps

1. Download or [[build|Building-from-Source]] `UniversalProtect-<version>.jar`.
2. Put the jar and the Fabric API jar into your server's `mods/` folder.
3. Start the server. The mod creates its files in `config/universalprotect/`:

   | File              | Purpose                                         |
   | :---------------- | :---------------------------------------------- |
   | `config.yml`      | Main configuration, see [[Configuration]]       |
   | `blacklist.txt`   | Things that are never logged, see [[Blacklist]] |
   | `database.duckdb` | The default database                            |

4. Optionally edit `config.yml` and run `/up reload`.
5. Grant permissions, see [[Permissions]]. Without a permission mod only operators (level 2) can use the admin commands.

### Updating

Stop the server, replace the jar in `mods/` and start again. Keep the `config/universalprotect/` folder. When you update Minecraft or Fabric Loader, make sure that a matching version of the mod and of the Fabric API is installed.

### Uninstalling

Stop the server, remove the jar and delete `config/universalprotect/` if you no longer need the data.

## Switching platforms

The data of the Paper and the Fabric edition cannot be imported into each other. Start with a fresh database and keep the old files as a backup.

---

**Related pages:** [[Platforms]] · [[Configuration]] · [[Permissions]] · [[Building from Source]]
