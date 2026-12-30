# Version 1 assumptions

These are simplifications we chose on purpose to keep version 1 small. Each one says what it leaves out.

## Planned to change later

### There are always enough ships

If there is oil to load and room at the port, a tanker is available at the normal shipping rate. The rate does not change during a crisis.

- **What this leaves out:** longer trips tie ships up. Gulf to Japan is about 3 weeks at sea, but US Gulf Coast to Japan is about 7, so moving the same oil each week takes more than twice as many ships. In a real crisis, tankers get scarce and shipping prices jump. Version 1 probably understates the cost of long reroutes.
- **How it could change:** add a weekly limit, total oil at sea ≤ total fleet capacity. A fuller version would also count the empty trip back.

## May change later

### No fixed cost for using a route

Shipping cost depends only on how many barrels move and how many weeks they are at sea. There is no one-time charge for using a route.

- **What this leaves out:** costs that are the same however much oil moves. Without them, sending many tiny shipments costs no more than sending one big one.
- **How it could change:** add a fixed charge whenever a route is used. This needs yes/no variables in the optimizer, which makes it harder to solve.

### One planner acts for every country

A single player decides for all producers and importers, and tries to get the lowest total cost across all of them. When Hormuz is open or half open, its limit is one shared pool that the player can split among importers in any way.

- **What this leaves out:** real countries decide for themselves, compete for the same oil, and may get different permission to pass through the strait. This is probably the biggest simplification in the project.
- **How it could change:** give each country its own share of the strait, or make each importer a separate player.

### The strait has three states, with odds we chose

Hormuz is open, half open or closed, and the game starts open. Each week, the odds for next week depend only on this week's state. We designed these odds for the game. They are not estimated from data.

| This week | Open next week | Half open next week | Closed next week | Oil allowed through |
|---|---|---|---|---|
| **Open** | 85% | 0% | 15% | 100% |
| **Half open** | 33% | 57% | 10% | 50% |
| **Closed** | 0% | 15% | 85% | 0% |

- **What this leaves out:** warning signs. A calm week and a tense week look the same, and how long the strait has been closed does not change the odds.
- **How it could change:** add a "threatened" state with higher odds of closing.
- **For the write-up:** the strait stays open through week 6 in about 44% of games. We plan to test only on scenarios where it closes by week 6, so the tests are harsher than the odds players are told.

### Iraq, Iran, Kuwait and Qatar cannot get around Hormuz

When the strait is closed, these four ship nothing. Only Saudi Arabia (through Yanbu) and the UAE (through Fujairah) have a way around it.

- **What this leaves out:** Iraq's small pipeline to Turkey, Iran's pipeline to Jask, and trucking. All are small next to what these countries lose.
- **How it could change:** add a port row in `places.csv` for each extra route.

## No plan to change yet

### All crude oil is the same

Any importer can buy from any source. Sources differ only in time, cost and quantity.

- **What this leaves out:** refineries are built for certain types of crude, and sanctions limit who buys from Iran.

### Demand is the same every week

Each importer needs the same amount of oil in each of the 12 weeks, and every player knows it from the start. The only thing players cannot know ahead of time is what happens to the strait.

- **What this leaves out:** demand that moves with seasons, or falls when oil gets scarce and expensive.
- **How it could change:** let demand vary from week to week.

### The strait only changes between weeks, and no ship is lost

Each week the player sees the strait's state and decides, ships leave under that state, and then the state changes for next week. A ship that has left always arrives on time, even if the strait closes behind it.

- **What this leaves out:** a closure in the middle of a week, and tankers being attacked, delayed or turned around.

### Bypass ports always work, and their pipelines are instant and free

Yanbu and Fujairah keep their full capacity whatever happens to the strait. Oil moves from the producer to the port in no time and at no cost, and ships out the same week.

- **What this leaves out:** pipeline fees and travel time, and attacks on the ports. Fujairah was hit by drones in 2026.

### Getting oil from a Gulf producer to Hormuz is instant and free

The only travel time in the game is `weeks` in `routes.csv`, which runs from the origin (such as Hormuz or Yanbu) to the importer. Sailing from a Gulf port to the strait takes no time and costs nothing.

- **What this leaves out:** up to a few days of sailing inside the Gulf, which differs by producer.

### The game starts with ships already at sea

Before week 1 everything was running normally, so each importer has normal shipments due to arrive during its first weeks. The number of weeks covered equals its travel time from the Gulf.

- **What this leaves out:** any disruption, or any extra buying, before the game begins.

### Extra oil goes into the importer's reserve

If more oil arrives than a country needs that week, the rest is added to its reserve. It can be released in a later week, under the same `max_release_mbd` limit as the rest of the reserve.

- **What this leaves out:** the difference between government reserves and the tanks companies use day to day.

### Reserves have no storage limit

An importer can add as much oil to its reserve as it likes.

- **What this leaves out:** real tanks fill up.
- **How it could change:** add a maximum reserve size for each importer.

### Producers cannot store oil they do not ship

Oil that cannot be shipped this week stays in the ground. It does not add to what the producer can ship next week.

- **What this leaves out:** storage tanks at the producer, which could be emptied quickly once the strait reopens.
