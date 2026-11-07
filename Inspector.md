# Inspector

*Inspect single blocks with a click.*

The inspector shows the history of a single block with a click. No commands needed.

## Using it

1. Run `/up inspect`. The inspector is now active.
2. **Left-click** a block to see its history.
3. **Right-click** a block to see the history of the position on the clicked side, which is where a block would be placed. Useful to see what used to be at an empty spot.
4. Run `/up inspect` again to turn it off. It also turns off when you leave the server.

## What it shows

For exactly that coordinate: placed and broken blocks, container changes, signs, interactions (doors, levers, chests) and item frames. The output looks like a normal lookup, with clickable pages.

## Good to know

- While the inspector is active your clicks are **not** executed. You neither build nor open anything.
- Use `/up page 2` to see more.
- For an area instead of one block use `/up near` or a [[lookup|Lookup-Examples]].
- Requires `universalprotect.use`.

---

**Related pages:** [[Lookup Examples]] · [[Commands]]
