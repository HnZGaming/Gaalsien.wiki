Space Engineers is a laggy game by its nature and it's part your responsibility to optimize your grids so that the other players can play the game lag-free. Here I'm listing up some of basic tips that you can easily apply to your gameplay, which are not enforced, but recommended nonetheless. For "enforced" tips (a.k.a. "rules"), see [block limits](https://github.com/HnZGaming/Gaalsien/wiki/Building-Limits).

## Make your grid "station" instead of "ship".

Grids can be in either station mode or ship mode. Stations cannot move unlike ships, but they perform less physics computation in the server. You can toggle the mode on/off from the info tab. You should keep your grids in the station mode whenever they're not moving.

![image](https://user-images.githubusercontent.com/5270319/210473038-91431541-2358-4999-8370-ab2a960c08f8.png)

## Use less rotating blocks.

Blocks like rotors, pistons and hinges perform a lot of physics computation in the server, especially when they're acting in the same grid group (image below). The block limiter enforces minimum use of them per grid.

![image](https://user-images.githubusercontent.com/5270319/210473387-ce9e33c6-13b7-472a-ac0f-af60c540fa75.png)

## Don't use multiple BARS blocks in an overlapping area.

They will kill the server.

## Use Instant Projector instead of BARS.

Instant Projector perform significant less server-side computation. See [the mod page](https://steamcommunity.com/sharedfiles/filedetails/?id=2096677783) for how to use them.

## Use less conveyor blocks.

Each conveyor/production block has "ports" (the yellow part) which are open to other blocks to form a conveyor network. The less "ports", the less server-side computation takes place in the conveyor network. Simply think of it as following:

```
C roughly equals to N times Q, where
C -- Server-side computation performed in the conveyor network
N -- Number of "ports" that exist in the conveyor network
Q -- Number of queries that are performed by functional blocks in the conveyor network 
```

Generally you'd want to reduce the number of conveyors as well as production blocks, as following:

* Use longer tubes such as 5x1 instead of 1x1.
* Use the modded blocks instead of vanilla conveyor junctions (list below).
* Detach inactive grids from a large conveyor network.
* Use [Tiered blocks](https://github.com/HnZGaming/Gaalsien/wiki/Tiered-Tech-Blocks-&-Forge) to make less number of queries yet get more work done.

|Block|Port|Good?|
|--|--|--|
|Conveyor Tube|2|o|
|Conveyor Junction|6|x|
|Straight Conveyor Armor|2|o|
|T Conveyor Armor|3|o|
|Long Conveyor Tube|2|o|

# Common Programmable Block Scripts

For [Isy's Inventory Manager script](https://steamcommunity.com/sharedfiles/filedetails/?id=1216126863), set the max ms to `0.05`.
