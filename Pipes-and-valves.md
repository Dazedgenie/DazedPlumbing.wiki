# Pipes and valves

Pipes join tanks and machines into networks. One line can feed several machines and several tanks, and a valve can shut part of it off.

## What you need

| To... | Skill | Items |
|---|---|---|
| Lay a run | Welding 1 | 1 **Pipe Section** per square, a pipe wrench |
| Mend a square | Welding 1 | 1 Pipe Section, a pipe wrench |
| Cut a square | none | a pipe wrench |
| Fit a valve | Welding 2 | 1 **Shut-off Valve**, a pipe wrench |
| Open or close a valve | none | nothing |

**Make Pipe Sections** turns 1 metal pipe into 4 sections (Welding 1, blowtorch and welding mask). **Make Shut-off Valve** takes a metal pipe and 2 screws (Welding 2, blowtorch and welding mask). See [Recipes and skills](Recipes-and-skills).

The pipe wrench rule is a sandbox option, **Pipe work needs a pipe wrench**, on by default. A broken wrench doesn't count.

## Laying a line

Right-click the machine, then its line menu, then **Pipe to: ...**. Each machine names its line:

| Machine | Line menu |
|---|---|
| Hand Pump, Electric Water Pump | **Pump line** |
| Drilled Well | **Well line** |
| Water Purifier | **Purifier line** |
| Downspout | **Downspout line** |
| Vanilla rain collector barrel | **Rain barrel line** |
| Sink, bath, shower, toilet and other fixtures | **Tap** |
| Water Main | **Main line** |
| Garden Sprinkler | **Sprinkler line** |
| Hand or Electric Fuel Pump | **Fuel pump line** |
| Biogas Digester | **Digester gas line** |
| Smoker | **Smoker gas line** |
| Dazed Power generators and steam boilers | **Fuel line** |

The submenu lists every tank of the right kind within 25 squares on the same floor, nearest first:

> Pipe to: Small Water (120,340)  40.0/160.0 L  [6 squares, joins the line]

- The number is how many sections the run costs. A run can be up to 40 squares long.
- **joins the line** means the run ends at a pipe that already serves that tank, so it costs less.
- **[no route]** means there's no clear path.
- A greyed row tells you why on hover: "Laying, mending and fitting pipe needs Welding 1.", "Needs a pipe wrench", or "Needs 6 pipe sections (you have 2)."

A machine standing right beside its tank needs no pipe (the run is 0 squares).

The line menu's first row says where the machine stands: "Not linked to a tank", "Piped, but the line is cut, broken or shut", "Piped (2 tanks)" or "Drawing from: ...". **[paused]** means you paused it.

### Where pipe can go

- **Indoors** a pipe runs **overhead**; **outdoors** it lies **on the ground**. Neither blocks movement.
- Indoors a run keeps to the walls.
- A pipe can't cross walls, closed doors or anything solid, and can't share a square with a tank, a machine or another pipe.
- Crops, grass and other ground cover don't block it: an outdoor pipe lies between the rows.
- Where a pipe meets a tank or machine, a fitting on that square carries it in.

## Joining and colours

- A run that ends beside a pipe already serving that tank **joins it**, so one line can feed several machines and tanks. A branch gets a T-shaped square.
- **One fluid per line.** Water is **blue**, propane **white**, petrol **red**, the same as the tank barrels. Different fluids never join and can't share a square.

## Fair sharing

- **Machines** on the same tank split what it holds evenly. A machine that wants less leaves the rest to the others.
- **Pumps and other sources** fill the tanks on their line by free room.
- **Lines that meet at the same tank** share it too.
- A machine that draws is pointed at the fullest tank on its line.

Each machine moves at most this much a minute (the water main uses its own rate, see [Taps and the water main](Taps-and-the-water-main)):

| Fluid | Most per machine per minute |
|---|---|
| Water | 20 L |
| Petrol | 2 L |
| Propane | 1 kg |

## Tank to tank

Right-click a tank: **Pipe to another tank** > **Pipe to: ...** runs a line to another tank of the same kind within 25 squares. Tanks on one line even out like connected barrels, up to the line's flow a minute (the rates above). A shut valve stops it.

## Pausing and disconnecting

From the machine's line menu:

- **Use the machine's own supply (pause the line)** stops the machine using the line without lifting any pipe. **Use the linked tank** starts it again.
- **Disconnect (lift the dead-end pipe)** takes the machine off its line and lifts any pipe left dead-ended. **Half** of the sound sections come back to you.

## The pipe menu

Right-click a laid pipe: **Pipe (Water)** (or Propane, or Gas).

| Row | Meaning |
|---|---|
| This line: 2 tanks, 1 machines drawing, 1 supplying | What the line joins |
| Condition: 100   Valve: open | The square's condition and its valve, if any |
| **Repair this pipe** | Mend this square (shown under 100) |
| **Fit a shut-off valve** | Always shown, greyed with the reason when it can't be done |
| **Close the valve** / **Open the valve** | On a square with a valve |
| **Cut the pipe** | Breaks this square |

The machine's line menu also offers **Repair the pipe (x,y)** for the worst square on its lines, marked **BROKEN** or **worn**.

## Valves

Fit a valve on any sound pipe square without one (a broken square must be mended first: "Mend this pipe square before fitting a valve."). It shows as a brass ball valve on the pipe: its red lever lies **along the pipe when open** and **across it when closed**.

A closed valve stops the flow past it. Turning a valve needs no tools.

## Wear, breaks and mending

- **Outdoor** pipe squares lose condition while something stands on them: 4 a minute for each zombie, 25 a minute for a vehicle.
- At 0 the square **breaks**: its pipe disappears and the line stops there until it's mended.
- **Indoor** (overhead) pipes don't wear.
- **Repair** puts a square back to 100 for 1 Pipe Section.
- **Cut the pipe** breaks a square on purpose. It gives nothing back; mend it later the same way.

## Ice

With Dazed Climate loaded, a frozen pipe square passes nothing, like a closed valve, until it thaws. See [Ice and Dazed Climate](Ice-and-Dazed-Climate).
