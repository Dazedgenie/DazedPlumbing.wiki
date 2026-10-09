# Water quality

Every water tank tracks how much of what it holds is **clean** and how much is **tainted**.

## Clean or tainted

| Water from | Quality |
|---|---|
| Hand Pump, Electric Water Pump (ground water) | tainted |
| Drilled Well | clean |
| Rain on a tank, roof runoff, downspouts | clean |
| Water Purifier | clean |
| Vanilla rain barrel | tainted if the barrel's is |
| Poured in by hand | whatever you poured |

A tank counts as **tainted once 10% or more** of its water is dirty. A little dirty water in a lot of clean water is forgiven; a lot isn't. When water leaves, the dirty share leaves with it in proportion.

The tank menu shows **[clean]** or **[tainted]**. Tainted water comes out tainted everywhere: into bottles, at a tap, through the water main and into a Dazed Dank reservoir.

## The Water Purifier

The purifier stands **between** a source and a tank:

> pump > pipe > **purifier** > pipe > water tank

1. Right-click the pump: **Pump line** > **Pipe to: Water purifier (x,y)**.
2. Right-click the purifier: **Purifier line** > **Pipe to: ...** a water tank.

Any water source can be piped into it (a pump, the drilled well, a downspout, a rain barrel). Its output is always clean. A purifier can't feed another purifier.

| | |
|---|---|
| Buffer | 20 L |
| With a filter cartridge | 20 L a minute |
| Without a filter | 2 L a minute |
| Power | 150 W at full flow, while working |

- It needs **power**: a powered square, or **wired to a powered Dazed Power controller**. With Dazed Power it's a real load, shown as **PURIFIER** on the LOADS page while it works.
- **Set flow** (25%, 50%, 75% or 100%) and **Turn on** / **Turn off**, the same as the electric pump.
- Lifting a purifier loses the water in its buffer. A fitted filter travels with it.

Right-click > **Water purifier** shows **Buffer: 12 / 20 L**, **Filter: 80%** (or **none (slow)**), and **Powered** or **No power**.

### Filter cartridges

**Make Purifier Filter Cartridge** from 4 water purification tablets and 2 ripped sheets (no skill). A cartridge treats about **500 L**. Its condition is how much is left.

- **Fit a filter cartridge (N%)** from the purifier's menu. One at a time: remove the old one first.
- **Remove the filter cartridge** gives it back with what's left.
- A spent cartridge is used up.

## The gauge window

Right-click a tank: **Tank** > **Open gauge**. It's read only and updates live:

- A gauge in the fluid's colour, with the amount, capacity and percent.
- Condition, water quality (clean or dirty), and whether it's leaking or catching rain.
- **Trend**: units an hour in or out, with "full in N h" or "empty in N h".
- A graph of the level over the last two in-game hours. The graph fills in while the window is open.
- **Fed by**, **Draws from it** and **Other tanks on its lines**, each with what it's doing now ("gives 8 L/min", "wants ...", "satisfied", "idle").
