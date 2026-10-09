# Troubleshooting

## Common problems

**My pump, well or downspout won't place.**
- Pumps and the drilled well need **bare natural ground (grass or dirt) outdoors**, one to a square.
- A downspout needs an **outdoor square with the building's wall on the side it faces**. Rotate it.
- A water main stands **outdoors**, one to a square.
- An extra-large tank goes **outdoors only**. Every tank is one to a square.

**"Pipe to" is greyed out or missing.**
Hover it. You need Welding 1, a pipe wrench (unless the server turned that off) and one Pipe Section per square. Only tanks of the right kind within 25 squares on the same floor are listed, and a run can be up to 40 squares. **[no route]** means walls, closed doors or other objects block every path. See [Pipes and valves](Pipes-and-valves).

**Nothing flows.**
Check the line menu's first row. "Piped, but the line is cut, broken or shut" means a broken square, a closed valve or a frozen square. Look for **[paused]** too, and use **Use the linked tank** to resume. Outdoor pipes break under zombies and vehicles: use **Repair the pipe**.

**My tap is dry.**
Taps and the water main only feed fixtures once the town water is off. Check the tank has water and the line works. The console says how the mod read the town water (see below).

**My electric pump or purifier does nothing.**
It needs power: a powered square, or a wire to a powered Dazed Power controller. Check it isn't switched off (**Switch: off**). A purifier without a filter only moves 2 L a minute.

**My drilled well or electric fuel pump won't run.**
They run only when wired to a powered **Dazed Power** controller. The grid or a generator's square doesn't count.

**My water is tainted.**
Ground water from pumps is tainted. A tank counts as tainted once 10% of its water is. Use a purifier. See [Water quality](Water-quality).

**I can't pick up a tank.**
Large and extra-large tanks must be emptied first. They come apart into parts to carry.

**The digester stopped.**
Its buffer is full (the tank is full, unpiped or paused), it's below 0 C, or it has no waste. Its menu says which.

**The smoker went out.**
The propane on its line ran out, or the line was closed or paused. Light it again once there's gas.

**A pipe is invisible or drawn wrong.**
In debug mode, right-click the square for **[Plumbing] redraw this pipe** or **[Plumbing] redraw every pipe**.

## Adding and removing the mod

- **Adding** Dazed Plumbing to an existing save is safe.
- **Removing** it from a save hasn't been tested. Back up the save first.
- Pipes from versions 0.4 to 0.6 weren't carried over to the current pipe system. Cut those old lines and lay new ones.
- Its tile sheet uses tiledef number **6330**. Another mod using the same `tiledef` number will clash with it. (Dazed Power uses 6340, so they don't clash.)

## Console lines

The console is **console.txt** in your Zomboid folder (on Windows, `C:\Users\<you>\Zomboid\console.txt`). Lines from the mod start with `DazedPlumbing:`.

On start you should see:

```
DazedCore: ready -- ...
DazedPlumbing: ready -- 252/252 tiles, 32/32 items
DazedPlumbing: sprite grids: large 2x1, xl 3x1
DazedPlumbing: tank loot in 9 lists (...)
DazedPlumbing: water main loot in 5 lists (...)
```

| Line | Meaning |
|---|---|
| `DazedPlumbing: INCOMPLETE -- ... (first missing item: ...)` | Some tiles or items didn't load. Check for a tiledef clash or a broken install |
| `sprite grids: ... NO GRID` | The game didn't assemble the large or extra-large tank art |
| `tank loot ... no such list: ...` | Some loot lists don't exist in this game version |
| `town water: WaterShutModifier=..., day ... -> on` (or `off`) | How the mod read the town water. Taps work only when it says off |
| `tap: filling the fixture worked` / `did NOT raise it` | Whether feeding a fixture worked. If it didn't, say which fixture |
| `rain barrel: useFluid worked` / `did NOT lower it` (also `adjustAmount`, `setWaterAmount`) | Whether drawing from a vanilla rain barrel worked. If barrels aren't recognised, say what the tile is called |
| `... tick failed: ...`, `network failed: ...`, `tank fluid sync failed: ...` | An error. Please report it with the full line |

## Reporting a bug

Post in the Workshop page's **Discussions** with:

1. What you did, step by step.
2. What happened, and what you expected.
3. Single player or server, and which other Dazed mods you run.
4. Your **console.txt** from the session where it happened. It's overwritten each time the game starts.

## Debug options

When the game runs in debug mode (launch option `-debug`), right-clicking any square adds:

- **[Plumbing] pipe here: clear**, or **blocked by ...** and what's in the way.
- On a pipe square: its record (joins, indoor or outdoor, condition, ends), and **[Plumbing] redraw this pipe**.
- On a tank or machine square: what stands there, which fittings it should carry, and **[Plumbing] redraw ports here**.
- **[Plumbing] redraw every pipe**.

**[Admin] Fill tank** also shows on tanks in single player debug mode. See [Multiplayer](Multiplayer#admin-options).
