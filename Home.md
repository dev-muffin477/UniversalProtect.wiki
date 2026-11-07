<html><head></head><body><h1>UniversalProtect</h1>
<p>Block, container, entity and chat logging with full rollback and restore for Paper servers. A replacement for CoreProtect with a compatible API and familiar workflow.</p>
<p><strong>Minecraft 26.3</strong> · <strong>Paper</strong> · <strong>Java 25</strong> · <strong>API v13</strong></p>
<hr>
<h2>Overview</h2>

Property | Value
-- | --
Compatibility | Minecraft 26.3 on Paper (first release)
Runtime | Java 25
Databases | DuckDB (default), SQLite, MySQL, ClickHouse
API | Modelled on CoreProtect API v13, plus networking


<h2>Quick start</h2>
<pre><code class="language-text">/up inspect                              Toggle the inspector, then click blocks
/up lookup u:Steve t:1d a:+block         What did Steve place in the last day?
/up rollback u:Steve t:1h r:20 #preview  Preview a rollback, nothing changes yet
/up apply                                Confirm the preview
/up undo                                 Revert the last rollback
</code></pre>
<h2>Documentation</h2>
<p><strong>Getting started</strong></p>
<ul>
<li><a href="https://claude.ai/chat/Installation">Installation</a></li>
<li><a href="https://claude.ai/chat/Building-from-Source">Building from Source</a></li>
<li><a href="https://claude.ai/chat/Configuration">Configuration</a></li>
<li><a href="https://claude.ai/chat/Permissions">Permissions</a></li>
</ul>
<p><strong>Using the plugin</strong></p>
<ul>
<li><a href="https://claude.ai/chat/Commands">Commands</a></li>
<li><a href="https://claude.ai/chat/Inspector">Inspector</a></li>
<li><a href="https://claude.ai/chat/Parameters-and-Tags">Parameters and Tags</a></li>
<li><a href="https://claude.ai/chat/Actions">Actions</a></li>
<li><a href="https://claude.ai/chat/Lookup-Examples">Lookup Examples</a></li>
<li><a href="https://claude.ai/chat/Rollback-and-Restore">Rollback and Restore</a></li>
<li><a href="https://claude.ai/chat/Purge">Purge</a></li>
</ul>
<p><strong>Administration</strong></p>
<ul>
<li><a href="https://claude.ai/chat/Databases">Databases</a></li>
<li><a href="https://claude.ai/chat/Blacklist">Blacklist</a></li>
<li><a href="https://claude.ai/chat/Per-World-Configuration">Per-World Configuration</a></li>
<li><a href="https://claude.ai/chat/Migrating-from-CoreProtect">Migrating from CoreProtect</a></li>
</ul>
<p><strong>Developers</strong></p>
<ul>
<li><a href="https://claude.ai/chat/API">API</a></li>
<li><a href="https://claude.ai/chat/Networking">Networking</a></li>
</ul>
<p><strong>Help</strong></p>
<ul>
<li><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/FAQ">FAQ</a></li>
</ul>
<hr>
<p>UniversalProtect is an independent project and is not affiliated with or endorsed by the CoreProtect authors. CoreProtect is a trademark of its respective owners.</p></body></html># UniversalProtect

Block, container, entity and chat logging with full rollback and restore for Paper servers. A replacement for CoreProtect with a compatible API and familiar workflow.

**Minecraft 26.3** · **Paper** · **Java 25** · **API v13**

---

## Overview

| Property      | Value                                            |
|---------------|--------------------------------------------------|
| Compatibility | Minecraft 26.3 on Paper (first release)          |
| Runtime       | Java 25                                          |
| Databases     | DuckDB (default), SQLite, MySQL, ClickHouse      |
| API           | Modelled on CoreProtect API v13, plus networking |

## Capabilities

| Area                           | Description                                                                                                               |
|--------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| **Blocks**                     | Placing, breaking, explosions, fire, buckets and block state changes such as grass to path, stripped logs and item frames |
| **Containers and inventories** | Chests, barrels, furnaces, hoppers, ender chests, crafting, dropping and picking up                                       |
| **Entities**                   | Kills and spawns. Killed mobs are revived with their data, villagers keep profession, level and trades                    |
| **Chat and sessions**          | Chat, commands, signs, logins, deaths and username changes linked to the UUID                                             |
| **Rollback and restore**       | Blocks, containers, entities and inventories, with a detailed and reliable `#preview`                                     |
| **Databases**                  | Four engines with live migration through `/up migrate-db`                                                                 |
| **Purge**                      | By time, radius, world, block type or entity kills, with `#optimize`                                                      |
| **Blacklist**                  | Users, commands, blocks and entities, including `id@user` rules                                                           |
| **Per-world configuration**    | `world_nether.yml` overrides the global `config.yml`                                                                      |

## Quick start

```text
/up inspect                              Toggle the inspector, then click blocks
/up lookup u:Steve t:1d a:+block         What did Steve place in the last day?
/up rollback u:Steve t:1h r:20 #preview  Preview a rollback, nothing changes yet
/up apply                                Confirm the preview
/up undo                                 Revert the last rollback
```

## Documentation

**Getting started**

- [[Installation](https://claude.ai/chat/Installation)](Installation)
- [[Building from Source](https://claude.ai/chat/Building-from-Source)](Building-from-Source)
- [[Configuration](https://claude.ai/chat/Configuration)](Configuration)
- [[Permissions](https://claude.ai/chat/Permissions)](Permissions)

**Using the plugin**

- [[Commands](https://claude.ai/chat/Commands)](Commands)
- [[Inspector](https://claude.ai/chat/Inspector)](Inspector)
- [[Parameters and Tags](https://claude.ai/chat/Parameters-and-Tags)](Parameters-and-Tags)
- [[Actions](https://claude.ai/chat/Actions)](Actions)
- [[Lookup Examples](https://claude.ai/chat/Lookup-Examples)](Lookup-Examples)
- [[Rollback and Restore](https://claude.ai/chat/Rollback-and-Restore)](Rollback-and-Restore)
- [[Purge](https://claude.ai/chat/Purge)](Purge)

**Administration**

- [[Databases](https://claude.ai/chat/Databases)](Databases)
- [[Blacklist](https://claude.ai/chat/Blacklist)](Blacklist)
- [[Per-World Configuration](https://claude.ai/chat/Per-World-Configuration)](Per-World-Configuration)
- [[Migrating from CoreProtect](https://claude.ai/chat/Migrating-from-CoreProtect)](Migrating-from-CoreProtect)

**Developers**

- [[API](https://claude.ai/chat/API)](API)
- [[Networking](https://claude.ai/chat/Networking)](Networking)

**Help**

- [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)
- [[FAQ](https://claude.ai/chat/FAQ)](FAQ)

---

UniversalProtect is an independent project and is not affiliated with or endorsed by the CoreProtect authors. CoreProtect is a trademark of its respective owners.