# Water sources

Everything that puts water into your tanks. Each source is piped to a water tank from its own line menu (see [Pipes and valves](Pipes-and-valves)), or into a Water Purifier first (see [Water quality](Water-quality)).

| Source | Water | Rate | Power |
|---|---|---|---|
| Hand Pump | tainted | 5 L a stroke | none |
| Electric Water Pump | tainted | 8 L a minute at full flow | 400 W at full flow |
| Drilled Well | clean | about 15 L a minute | 400 W, Dazed Power wire only |
| Rain on an open tank | clean | 10 L an hour per open square | none |
| Roof beside a tank | clean | up to 60 L an hour per tank | none |
| Downspout | clean | up to 80 L an hour | none |
| Vanilla rain barrel | as the barrel's | up to 20 L a minute | none |

Rates for rain are at a full downpour and scale with how hard it's raining.

## Hand and electric pumps

Both pumps draw from the **ground water** under them.

- They go only on **bare natural ground (grass or dirt) outdoors**, one to a square. Elsewhere you get "A pump needs bare ground (grass or dirt) in the open."
- Pipe one to a water tank: right-click > **Pump line** > **Pipe to: ...**.
- Ground water is **tainted**.

### The ground water

The water level belongs to the **square**, not the pump: lifting a pump and putting it back on the same square finds the same level.

| | |
|---|---|
| Holds | 800 L, or 1600 L with open water within about a dozen squares |
| Refills | 30 L an hour, 3 times as fast while it rains |

It refills while you're away too (counted from the clock when somebody next uses it). The **Water pump** menu shows **Ground water: 640 / 800 L**, with **DRY** when it's empty.

### Hand Pump

Right-click > **Water pump**:

- **Work the handle**: pick 5, 25, 50, 100 or 250 L, or **Until full**. Each stroke puts 5 L into the tanks on its line. It stops by itself when the tanks fill or the ground runs dry. The pump has to be piped to a tank first ("Pipe the pump to a water tank first.").
- **Room in the tanks on this line: N L**.
- **Fill: ...** fills a container you carry straight from the ground.

### Electric Water Pump

Built from a Hand Pump plus electrical parts. It pushes water by itself.

- **8 L a minute** at full flow while it's powered, piped to a tank with room, and the ground has water.
- **Power:** its square has power (the grid, or a generator), or it's **wired to a powered Dazed Power controller**.
- **Set flow**: 25%, 50%, 75% or 100%. Power use scales with the flow.
- **Turn on** / **Turn off**. Switched off, it moves no water and draws no power.
- With Dazed Power it's a real load: 400 W at full flow, shown as **WATER PUMP** on the controller's LOADS page, only while it's working.
- It can fill a carried container from the ground too.

## Drilled Well

An electric borehole pump for **clean** water.

- Goes on **bare natural ground outdoors**, one to a square, like a pump ("A drilled well needs bare ground (grass or dirt) in the open.").
- Pipe it to a water tank: right-click > **Well line** > **Pipe to: ...**.
- About **15 L a minute** while powered and the tank has room. When the tanks are full it waits and draws nothing.
- It draws from deep ground, so it **doesn't use** the square's ground water that pumps share.
- **Power:** a 400 W load that runs **only when wired to a powered Dazed Power controller**. The grid or a generator's square doesn't count. Without Dazed Power it never runs.
- It has the same **Turn on** / **Turn off** switch, and counts as a load only while it's pumping.

Right-click > **Drilled well** shows whether it's wired, its status and its output. Status is one of: pumping; tanks full, waiting; switched off; no power (wire it to a Dazed Power controller); not piped to a water tank; the line is broken or blocked; the line is paused.

## Rain on tanks

A **water tank** with open sky over any of its squares fills while it rains: **10 L an hour per open square** at full downpour. An extra-large tank has 3 squares, so up to 30 L an hour. Rainwater is clean. Indoor and roofed tanks catch nothing.

## Barrels beside buildings

A water tank standing **outside with a building square touching it** also catches that building's roof runoff: **2 L per roof square an hour** at full downpour, at most **60 L an hour per tank**. The roof is sized from the building's floor plan. Tanks beside the same building share its roof.

The tank's status line shows **CATCHING RAIN** while it's catching.

## Downspouts

A **Downspout** bolts to the outside of a building wall and feeds a tank from the **whole roof**.

- Place it on an **outdoor square with the building's wall on the side it faces**. Rotate it to choose the wall. Elsewhere you get "A downspout goes outside, against a building's wall, on the side it faces."
- While it rains it takes its share of the roof into a 20 L buffer, up to **80 L an hour**. Its water is clean.
- Pipe it to a water tank (**Downspout line** > **Pipe to: ...**), or stand it beside one.
- The roof is shared equally between every downspout and every tank beside the same building. A big roof wants several downspouts: a house of 8x10 squares makes 160 L an hour at full rain, enough for two.

## Vanilla rain barrels

The game's own rain collector barrels can feed a tank. Right-click the barrel: **Rain barrel line** > **Pipe to: ...**. The tank draws the barrel down, up to 20 L a minute. The water is tainted if the barrel's is.

**Water dispensers** count as taps, not sources. See [Taps and the water main](Taps-and-the-water-main).

## Limits

- Rain only counts while the tank or downspout is loaded. Rain that fell while you were away isn't added.
