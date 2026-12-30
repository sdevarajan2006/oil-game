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

## No plan to change yet

### All crude oil is the same

Any importer can buy from any source. Sources differ only in time, cost and quantity.

- **What this leaves out:** refineries are built for certain types of crude, and sanctions limit who buys from Iran.

### Demand is the same every week

Each importer needs the same amount of oil in each of the 12 weeks, and every player knows it from the start. The only thing players cannot know ahead of time is what happens to the strait.

- **What this leaves out:** demand that moves with seasons, or falls when oil gets scarce and expensive.
- **How it could change:** let demand vary from week to week.
