# FAQ

*Frequently asked questions.*

**The plugin does not start and the log shows a database error.**
On the first start the drivers must be downloaded. Check the server's internet connection. For MySQL or ClickHouse check the credentials and that the database exists. See [[Troubleshooting]].

**How do I switch from SQLite to DuckDB?**
In the console run `/up migrate-db duckdb`. See [[Databases]].

**Why are picked up items not logged?**
`log.pickup` is off by default because it creates many entries. Set it to `true` in `config.yml`.

**A rollback did nothing.**
Check `t:` and `r:`. The default radius is 10. Try it with `#preview` first.

**Can I search by an old player name?**
Yes. The old name leads through the UUID to the entries of the current name.

**Can I use it together with Watson?**
Yes. Enable networking and give the player `universalprotect.networking`. See [[Networking]].

**Does it work with plugins that use the CoreProtect API?**
Not unchanged. UniversalProtect provides an API with the same structure as CoreProtect API v13, but in its own package, `de.muffin.universalprotect.api`. Plugins must be adapted to it, usually by changing the imports and how the API object is obtained. See [[API]].

**How much space does the database use?**
It depends on the player count. Use `auto-purge-days` and `/up purge #optimize`.

**Can I log different things in different worlds?**
Yes, with world files such as `world_nether.yml`. See [[Per-World Configuration]].

**Can I ignore specific blocks, commands or players?**
Yes, in `blacklist.txt`. See [[Blacklist]].

---

**Related pages:** [[Troubleshooting]] · [[Installation]]
