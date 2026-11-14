# Lookup Examples

*Ready-to-use queries for common tasks.*

Typical queries. All parameters are explained in [[Parameters and Tags]], all actions in [[Actions]].

## Who did this?

```text
/up lookup r:10 t:1d a:-block              What was broken within 10 blocks?
/up near                                   Everything within 5 blocks
/up lookup u:Steve t:2h a:block            All block changes by Steve
/up lookup u:Steve t:30m a:+container,-container
```

## Investigating griefing

```text
/up lookup u:Griefer t:1d r:50 #summary    Summary of what the player did
/up lookup u:Griefer t:1d a:-block i:diamond_block
/up lookup a:kill u:Griefer t:1d
/up lookup u:#tnt t:1h r:30                What did TNT destroy?
/up lookup u:#fire t:1h r:30               Fire damage
```

## Chests and items

```text
/up lookup r:5 a:container t:1d            Who used chests nearby?
/up lookup a:-container i:diamond t:1d     Who took diamonds?
/up lookup a:drop,pickup u:Steve t:1h
/up lookup a:sell,buy t:1d                 Villager trades
```

## Chat, commands, signs

```text
/up lookup a:chat t:1h
/up lookup a:chat f:-hello t:1h            Chat without messages starting with "hello"
/up lookup a:command f:/home t:1d          Only /home commands
/up lookup a:sign r:20 t:7d
```

## Players and names

```text
/up lookup a:session t:1d                  Logins and logouts
/up lookup a:username u:Steve              Name changes of a player
/up lookup a:death t:1d
```

## Paging and counting

```text
/up lookup u:Steve t:7d 1:10               Page 1, 10 lines
/up page 2                                 Next page of the last lookup
/up page 3:25                              Page 3, 25 lines
/up lookup u:Steve t:7d #count             Only the number of results
```

## Worlds and the whole server

```text
/up lookup t:1d r:#world_nether a:-block
/up lookup t:1d r:#global u:Steve
```

## Reading the output

Each line looks like `5m ago │ Player action target [x y z]`.

| Element             | Meaning                                                                   |
|---------------------|---------------------------------------------------------------------------|
| Time                | Hover to see the exact date                                               |
| Player name         | Hover to see the UUID (and the current name if it changed)                |
| Colors              | Green added or placed, red removed or broken, gold and yellow items moved |
| Coordinates         | Click to teleport there                                                   |
| Struck-through line | Already rolled back                                                       |
| « Prev / Next »     | Click to change page                                                      |

With `#verbose` you also see the entry ID and the world. With `#silent` only the result lines are shown.

## Commands like /fill

```text
/up lookup t:1h #command                   Changes made by /fill, /setblock, /clone
/up lookup u:Steve t:1h #command #summary  Summary of Steve's command changes
```

## Causes

```text
/up lookup u:#creeper t:1h r:30            What creepers destroyed
/up lookup u:#tnt t:1h r:30 #summary       TNT damage, summarised
```

## Investigation and timeline

```text
/up investigate r:30 t:2h                  Analyze an incident around you
/up timeline Steve t:1d                    Everything Steve did in the last day
/up timeline Steve t:1d a:command          Only Steve's commands
/up timeline #enderman t:1d                What endermen did
/up timeline Steve #creeper t:1d           Steve's timeline, only entries involving creepers
/up audit t:7d                             What staff did in the last week
```

See [[Investigation and Alerts]].

> **Fabric:** World names are dimension IDs. Use `#the_nether`, `#overworld` and `#the_end` instead of `#world_nether`, `#world` and `#world_the_end`. See [[Platforms]].

---

**Related pages:** [[Parameters and Tags]] · [[Actions]] · [[Rollback and Restore]]
