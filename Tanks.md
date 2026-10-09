# Tanks

Tanks hold one of three things: **water** (litres), **propane** (kilograms) or **gas**, which is petrol (litres). There are three sizes and two tiers of each, so 18 tanks in all.

## Sizes and contents

| Size | Squares | Water or petrol (crafted) | Propane (crafted) |
|---|---|---|---|
| Small | 1 | 200 L | 45 kg |
| Large | 2 | 1000 L | 200 kg |
| Extra-large | 3 | 2000 L | 400 kg |

A salvaged tank holds **80%** of that: 160 / 800 / 1600 L, or 36 / 160 / 320 kg.

The tank's barrel colour shows what it holds, the same as its pipes: water blue, propane white, petrol red.

## Tiers

| | Salvaged | Crafted |
|---|---|---|
| Capacity | 80% | 100% |
| Starts leaking below condition | 60 | 35 |
| How you get one | Loot, or rigged from small sheet metal, screws and duct tape with a screwdriver | Welded from sheet metal and metal pipe with a blowtorch and welding mask (extra-large also needs metal bars) |

Salvaged tanks look faded and rusty and stand on bricks. Item names read like **Salvaged Small Water Tank** or **Crafted Extra-Large Propane Tank**. Only salvaged tanks turn up in loot. Recipes are on [Recipes and skills](Recipes-and-skills).

| Size | Salvaged weight | Crafted weight |
|---|---|---|
| Small | 12 kg | 15 kg |
| Large | 32 kg | 40 kg |
| Extra-large | 75 kg | 95 kg |

## Placing a tank

Place a tank like furniture: right-click it in your inventory and choose **Place**.

- **One tank to a square.**
- **Extra-large tanks go outdoors only**, with nothing over them. Indoors you get "The extra-large tank only goes outdoors, with nothing over it."
- A tank is placed empty unless it carried something when you picked it up.

## The tank menu

Right-click any square of a tank: **Tank** (or **Tank: name** if you named it). The first line shows:

> Water: 120.0 / 160.0 L (75%)  Condition 82%  [clean]

It may add **LEAKING**, **FROZEN**, **CRACKED** or **CATCHING RAIN**, and for water **[clean]** or **[tainted]**.

| Option | What it does |
|---|---|
| **Open gauge** | A live window with the level, trend and everything piped to it. See [Water quality](Water-quality#the-gauge-window) |
| **Rename tank** | Give it a name (up to 32 letters; leave empty to clear). The name shows in the menu title, the gauge and every **Pipe to** list |
| **Pour in: ...** | One row per carried container holding what the tank holds |
| **Take out into: ...** | One row per carried container with room that can take it |
| **Patch the tank** | Shown when condition is under 100 |
| **Weld the crack** | Shown on a cracked tank. See [Ice and Dazed Climate](Ice-and-Dazed-Climate) |
| **[Admin] Fill tank** | Admins only (or single player in debug mode). Fills any tank, propane included, with clean water for a water tank |

Right-clicking a tank also offers **Pipe to another tank** when another tank of the same kind is in reach. See [Pipes and valves](Pipes-and-valves#tank-to-tank).

## Pouring in and taking out

You need to stand within 2 squares of the tank.

| Tank | Pour in from | Take out into |
|---|---|---|
| Water | Anything holding water | Any water container with room |
| Petrol | Petrol cans | Petrol cans, empty ones too |
| Propane | Propane tanks (9 kg) and lantern bottles (0.45 kg) | The same |

Water keeps its quality: pouring tainted water in adds tainted water. A tainted tank only pours into a container that holds no clean water (and a clean tank only into one with no tainted water). See [Water quality](Water-quality).

### The game's Fluid menu

**Water and petrol tanks** also work with the game's own **Fluid** menu (info, transfer, empty), and you can drink, wash and fill from a water tank the usual way. It works from any square of a long tank. Propane tanks don't have it.

## Patching

**Patch the tank** uses 1 small sheet metal and 1 screws item, and needs a screwdriver (kept). Each patch adds **30 condition**, up to 100, and gives a little Welding XP.

If it's greyed out, hover it: "A patch needs a small sheet of metal and screws." or "You need a screwdriver."

## Leaks

Below its tier's threshold (60 salvaged, 35 crafted) a tank leaks. The lower the condition, the faster: nothing at the threshold, up to **6% of capacity an hour at condition 0**. A cracked tank leaks another 2% an hour on top (see [Ice and Dazed Climate](Ice-and-Dazed-Climate)).

Leaks keep going while you're away. When the tank loads again, the time away is paid for, up to 72 hours.

## Fire and explosions

A **propane or petrol** tank with fire on its square or any square next to it can go up. The fuller it is, the more likely: about 10% a minute for a full tank, much less for a nearly empty one. When it goes, the tank is destroyed in an explosion and starts a fire.

Water tanks and empty tanks never explode. Keep campfires, burning buildings and the like away from fuel tanks.

## Moving a tank

Contents and condition travel with a tank when you pick it up and put it down.

**Large and extra-large tanks** are over 30 kg, so they come apart into parts to carry, like a bed or shelving: 2 parts for a large tank, 3 or 4 for an extra-large one, each named like "(1/2)". To place it you need every part in your inventory.

These tanks **must be emptied before you can pick them up**. The tank menu says "Empty it before picking it up (it comes apart into parts)". Small tanks can be picked up full.

## Rain

A water tank with open sky over any of its squares fills when it rains, and one standing beside a building also catches its roof. See [Water sources](Water-sources#rain-on-tanks).
