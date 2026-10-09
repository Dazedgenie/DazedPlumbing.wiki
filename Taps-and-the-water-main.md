# Taps and the water main

Two ways to get water out of a tank and into the house: pipe a single fixture (a **tap**), or build a **Water Main** that feeds every fixture in a building.

Both only work **once the town water is off**. While the town supply still runs, fixtures have endless water of their own and the mod leaves them alone.

## Which fixtures

Sinks (including industrial sinks and sinks set into counters or worktops), baths, showers, toilets, urinals, washing machines, combo washer dryers, dishwashers, water dispensers, water coolers and fountains, plus anything else the game marks as plumbable.

A fed fixture holds a fill of water the game uses as normal: you drink, wash and fill containers at it. How much it holds comes from the fixture itself, or by kind:

| Fixture | Holds |
|---|---|
| Bath | 100 L |
| Shower | 60 L |
| Fountain | 50 L |
| Washing machine, combo washer dryer | 40 L |
| Sink, dishwasher, water dispenser, water cooler | 20 L |
| Toilet | 15 L |
| Urinal | 10 L |
| Anything else | 20 L |

A fixture the game has already plumbed to a rain barrel upstairs is left to that barrel.

## Taps

Right-click the fixture: **Tap** > **Pipe to: ...** a water tank. Every minute the tank tops the fixture up, at most 20 L a minute per fixture, shared fairly with whatever else is on the line.

- Tank dry: dry tap.
- Tainted tank: tainted tap. Put a purifier upstream to fix it (see [Water quality](Water-quality)).

## The Water Main

A **Water Main** plumbs a whole house from the outside.

1. **Build** one (**Build Water Main**, Welding 4) or find one in plumbing and hardware stock. See [Recipes and skills](Recipes-and-skills) and [Finding gear](Finding-gear).
2. **Place** it **outdoors**, within **6 squares** of the house (sandbox **Water main reach**). One to a square. Indoors you get "A water main stands outdoors."
3. **Pipe** it to a water tank: right-click > **Main line** > **Pipe to: ...**.
4. **Connect** the house: right-click > **Water main** > **Connect a building...**. The Building Picker opens.

### The Building Picker

The picker window is titled "Water main: choose the building". Move the cursor over the house:

| Colour under the cursor | Meaning |
|---|---|
| Yellow | A click connects it |
| Blue | A click disconnects it |
| Green | This main already serves it |
| Red | Out of reach, or another main already serves it |

The building it serves is shaded green on your floor. Click another building to switch. Close the picker with **Done**, Escape, or by walking away.

Map houses come with their basements. A structure you built yourself is picked the same way. The main reaches the building up to 3 floors above or below its own.

Refusals come as notes: "The main is too far from that building.", "Another water main already serves that building.", "There is no building there."

### What it does

Once the town water is off, **every fixture inside** is fed from the tank every minute, up to **30 L a minute for the whole house** (sandbox **Water main line rate**), shared among what's running.

- A fixture with a **tap of its own** keeps its tap; the main leaves it alone.
- Tank dry: dry taps. Tainted tank: tainted taps.
- **One main serves one building**, and a building takes one main.
- Lifting the main disconnects the building. A cut or shut line stops the water until it's mended or opened.

Right-click > **Water main** shows:

- **Serving: ...** (the building and its size), or **Not connected to a building**
- **Fixtures fed: 5 of 6 loaded** (fixtures with their own tap aren't counted as fed)
- **Line rate: 30 L a minute for the house**
- **Connect a building...** and **Disconnect the building**

## The town water

The mod reads the game's water shutoff setting to know when the town water stops. The first time it checks, it writes a line to the console like `DazedPlumbing: town water: WaterShutModifier=14, day 3.2 -> on`. See [Troubleshooting](Troubleshooting).
