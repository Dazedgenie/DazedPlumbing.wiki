# Working with other mods

Dazed Plumbing needs **Dazed Core**. Everything else is optional and joins in by itself when it's loaded.

## Dazed Core

Required (mod ID `DazedCore`), loaded first. It provides:

- **Heavy parts.** Anything over 30 kg is carried as parts, like a bed or shelving. For Plumbing that's the large and extra-large tanks. See [Tanks](Tanks#moving-a-tank).
- **The Building Picker** the Water Main uses. See [Taps and the water main](Taps-and-the-water-main#the-building-picker).
- **The difficulty preset** on its sandbox page. See [Sandbox options](Sandbox-options#the-dazed-core-preset).
- **The in-game guide.** The **Dazed Mod Suite Guide** opens from a button at the foot of the vanilla sidebar. Its **Plumbing** tab has short pages on tanks and pipes, pumps and wells, water quality, rain collection, the water main, the fuel pump, the digester and sprinklers.
- **The power registry** that lets Dazed Power bill Plumbing's machines.

## Dazed Power

Load order: Dazed Core first, then Dazed Power and Dazed Plumbing in either order.

### Generators and boilers on a line

Dazed Power's machines get a **Fuel line** menu: right-click > **Fuel line** > **Pipe to: ...**.

| Machine | Draws |
|---|---|
| Propane generator | Burns propane straight from a propane tank on its line |
| Petrol generator | Burns petrol straight from a petrol tank on its line |
| Steam boiler | Its water tank is topped up from a water tank, up to 20 L a minute |

A generator draws from its tank as it burns, even across a long time-skip. It's pointed at the fullest tank on its line.

Vanilla generators aren't supported: Dazed Power turns every placed generator into its own battery controller.

### Plumbing machines on Dazed Power

| Machine | Load | Power from | Shown on LOADS as | Default priority |
|---|---|---|---|---|
| Electric Water Pump | 400 W at full flow | its square's power, or a controller's wire | WATER PUMP | Normal |
| Water Purifier | 150 W at full flow | its square's power, or a controller's wire | PURIFIER | Essential |
| Drilled Well | 400 W | a controller's wire only | WELL | Normal |
| Electric Fuel Pump | 200 W | a controller's wire only | Fuel pump | Low |

- Each one counts as a load **only while it's working**.
- A wired machine runs while that controller's output is on, and is billed by it.
- Load priority is set on the controller (**Load Priority**). Low is cut first as the bank drains, then Normal; Essential runs to the controller's low-voltage disconnect.
- Without Dazed Power, the drilled well and electric fuel pump can't run.

See the Dazed Power wiki for wiring a machine to a controller.

## Dazed Dank

- Dank's **DWC buckets, XL DWC buckets, RDWC control buckets, flood reservoirs** and **Drip Irrigation Tanks** take a water line from a Plumbing tank, from their **Reservoir Water Line** menu. Tainted tank water taints the reservoir. The Dazed Dank wiki has the details.
- Dank's ceiling grow lamps can hang over Plumbing pipes and tanks.

## Dazed Butchery

The [Smoker](Smoker) accepts every Dazed Butchery cut as meat to smoke.

## Dazed Climate

With Dazed Climate loaded, pipes and water tanks can freeze, and a tank that freezes too full can crack. See [Ice and Dazed Climate](Ice-and-Dazed-Climate). Dazed Climate isn't released yet.

## For mod authors

Other mods can put their own machines on Plumbing's lines. `DazedPlumb.Links.register{...}` takes an adapter for a machine that draws a fluid (a sink) or gives one (a source); a sink may give its own per-minute rate. Machines that need power are registered with `DazedCore.Power.registerLoad{...}`. Dazed Power's generators and boilers and Dazed Dank's reservoirs use these. The adapter fields are described at the top of the mod's links file.
