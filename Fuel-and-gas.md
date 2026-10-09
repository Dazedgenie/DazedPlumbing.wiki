# Fuel and gas

Petrol and propane tanks work like water tanks (see [Tanks](Tanks)). This page covers the two machines built for them: the **fuel pump**, which refuels cars and fills cans from a petrol tank, and the **biogas digester**, which makes propane.

With Dazed Power, propane and petrol generators also burn straight from a tank. See [Working with other mods](Working-with-other-mods#dazed-power).

## The fuel pump

Pipe a fuel pump to a **petrol tank** (right-click > **Fuel pump line** > **Pipe to: ...**), then right-click it > **Fuel pump**.

| | Hand Fuel Pump | Electric Fuel Pump |
|---|---|---|
| Rate | 2 L a minute (you crank it) | about 10 L a minute |
| Power | none | 200 W while moving fuel, **Dazed Power wire only** |
| Weight | 16 kg | 22 kg |
| Build | Welding 2 | Electrical 3 and Welding 2, from a Hand Fuel Pump |

Both are one piece to carry, one to a square.

### Refuel a vehicle

**Refuel: <vehicle> (now/capacity L)** appears for each vehicle within **2 squares** of the pump. Pick 10, 25 or 50 L, or **Until full**. It fills the vehicle's petrol tank from the piped tanks, fullest first.

The vehicle must be **parked**: engine off and not rolling ("Switch the vehicle's engine off first."). With none in reach the menu says "Refuel: no vehicle within 2 squares".

### Fill a can

**Fill gas can: ...** fills a petrol can or other fuel container you carry. An empty can works too.

### The menu

- **Petrol on the line: 340 L (2 tanks)**, or "Not piped to a petrol tank"
- **Pumps 2 L a minute** (or 10)
- On the electric pump: **Powered** or "No Dazed Power wire (it needs a controller)", and **Turn on** / **Turn off**

### The electric fuel pump and power

The electric pump runs **only when wired to a powered Dazed Power controller**. The town grid or a generator's square doesn't count, and without Dazed Power it can't run. It counts as a load (200 W) only while it's moving fuel. Dazed Power gives it **Low** load priority by default, so it's cut first as a battery bank drains.

## The biogas digester

A drum you feed rotten food and manure. It slowly makes propane for a **propane tank** you pipe it to (right-click > **Digester gas line** > **Pipe to: ...**). It needs no power.

### Adding waste

Right-click > **Biogas digester** > **Add waste** > **Add everything suitable (N items, U units)**, or **Add one: <item>**.

| Waste | Units |
|---|---|
| A rotten (or spoiled) food item | 1 |
| A manure item (dung or droppings from any animal) | 2 |
| One use of a compost bag | 2 |

The drum holds **40 units**. An item that doesn't fit stays in your pack. With nothing suitable on you the menu says "Add waste: no rotten food or manure carried".

### Making gas

- Each unit makes **0.05 kg of propane** in all, over about **24 in-game hours** on average (about 63% of it in the first day).
- A full drum makes 2 kg of propane. About 24 units make about 0.05 kg an hour.
- Gas waits in a **2 kg buffer** and flows into the tank at up to 1 kg a minute.
- When the tank is full, or the digester isn't piped, or its line is paused, the buffer fills up and digestion **pauses**. The waste is kept.

### Weather

The air temperature at the digester counts:

| Temperature | Digestion |
|---|---|
| 10 C and up | full speed |
| Below 10 C | half speed |
| Below 0 C | stopped (the waste waits) |

### The menu

- **Waste: 12.0 / 40 units**
- **Gas buffer: 0.10 / 2.00 kg**
- **Status:** digesting; digesting slowly (cold); frozen, stopped below 0 C; gas buffer full, digestion paused (pipe it to a tank with room); or idle, no waste
- **Making about 0.03 kg of propane an hour**

### Away from it

It works while its square is loaded. When it loads again it catches up the hours you were away, **up to 48 hours**.

### Moving it

The digester weighs 28 kg, so it's one piece. One to a square. **Lifting it empties it**: the waste and the gas buffer are lost.
