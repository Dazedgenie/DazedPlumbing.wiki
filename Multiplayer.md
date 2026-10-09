# Multiplayer

Dazed Plumbing is built for multiplayer, with the server in charge of every tank, pipe and machine. It's designed for dedicated servers, but **it hasn't been tested on one yet**. If you run it on a server, please report how it goes (see [Troubleshooting](Troubleshooting#reporting-a-bug)), good or bad.

## Setting up a server

Add both mods to the server's settings, Dazed Core first. Mod IDs are case-sensitive:

```
Mods=DazedCore;DazedPlumbing
WorkshopItems=<Workshop IDs>
```

Players need both mods too. Dazed Power and the other Dazed mods are optional; add them the same way.

The sandbox options are set by the host. See [Sandbox options](Sandbox-options).

## How it works

- **The server is the authority.** Every change to tanks, pipes, valves, wells and links is made on the server. Your client asks; the server checks everything again against the world as it is, then answers.
- **The once-a-minute work runs on the server.** Leaks, rain, flow along the lines, pumps, the digester, the smoker and sprinklers are all worked out there. Crops are watered on the server, where the game's farming lives.
- **You have to be there.** Pouring, patching and laying pipe need you within 2 squares of the tank or machine (3 for work on a single pipe square). The water main's picker needs you within its reach.
- **Everyone sees the same pipes.** The pipe network, the wells and the water main connections are sent to every client when they change, and to a player when they join.
- **Refusals come back as notes.** If the server turns something down (no skill, no wrench, no route), it tells you why.
- **Smoked food is re-sent whole** so its new name and freshness show on every client.
- Only the player working a hand pump sees its handle move.

## Away from your base

| Thing | While nobody is near |
|---|---|
| Tank leaks | Paid for when the tank loads again, up to 72 hours |
| Rain on tanks and downspouts | Not counted |
| Ground water under a pump | Refills by the clock |
| Biogas digester, smoker | Catch up when they load again, up to 48 hours |
| Flow along pipes | Only between loaded tanks and machines |

## Admin options

**[Admin] Fill tank** shows on every tank for players with a staff access level on a server, or in single player in debug mode. It fills any tank, propane included (water tanks with clean water).
