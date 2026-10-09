# Sprinklers

A **Garden Sprinkler** piped to a water tank waters your thirsty crops by itself.

## Setting one up

1. Craft **Make Garden Sprinkler** (Welding 1). See [Recipes and skills](Recipes-and-skills).
2. Place it among your crops. One to a square.
3. Pipe it to a water tank: right-click > **Sprinkler line** > **Pipe to: ...**.

## How it waters

- Every minute it waters the **thirsty crops within 3 squares**: a round patch, 7x7 less its corners.
- Each crop is topped up to the middle of its own good water range, never over it, so it can't drown a field.
- Crops already in range are left alone, including beds the rain keeps wet. A crop only a little under (5 points) is left alone too.
- Water use: **0.1 L per point** of a crop's water level (a dry bed brought to 70 takes 7 L), at most **10 L a minute** per sprinkler. Driest crops go first.
- It shows its spray while it waters.
- It only waters crops **on its own floor**.

## The menu

Right-click > **Sprinkler**:

- **Crops within 3 squares: 12 (4 thirsty)**
- Its state: **Spraying**, **Switched off**, "On, waiting for a thirsty crop (and a piped tank)", "On, waiting for its watering hours" or "On, skipping while it rains"
- **Turn off** / **Turn on**
- **Schedule** (below)

Hover the Sprinkler row for its state, its hours and its rain setting.

## The schedule

Right-click > **Sprinkler** > **Schedule**.

| Preset | Waters |
|---|---|
| **Always** (default) | at any hour |
| **Dawn** | 05:00 to 08:00 |
| **Evening** | 18:00 to 21:00 |
| **Night** | 22:00 to 04:00 |

The start hour counts and the end hour doesn't, so Dawn waters from 05:00 until just before 08:00. Night runs over midnight.

**Skip when raining** (on by default): while it rains the sprinkler waits. Snow doesn't count as rain. Toggle it with **Skip when raining: turn off** / **turn on**.

Outside its hours, or in the rain, it asks the line for nothing and stops spraying within a minute (at once when you change the setting).

There's no custom hour entry, only the presets. Lifting a sprinkler resets its schedule to the defaults.
