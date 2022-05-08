[Tiered Tech Blocks](https://steamcommunity.com/sharedfiles/filedetails/?id=1682499145) are modded blocks that perform better than "vanilla" blocks in exchange for high-tier components that you can only obtain through challenges.

There are 3 tiers; the higher tier the better performance:

|Component name|Performance gain|Block name example|
|---:|:---:|---:|
|Common Tech|2x|Enhanced Jump Drive|
|Rare Tech|4x|Proficient Jump Drive|
|Exotic Tech|8x|Elite Jump Drive|

Tiered blocks allow you to get more works done in the limited resource cap of the server:

* Tiered refineries/assemblers will do 2/4/8x times more works at the same (negligible) cost of the server resource
* Tiered hydrogen tanks can buffer 2/4/8x times more H2 gas at the same conveyor network overhead
* Tiered Jump Drives can jump 2/4/8x times further

For exact numbers, see the [official spreadsheet](https://docs.google.com/spreadsheets/d/14hLLvhF2oVzO1EIZHHXmrlTfVTLQ1cb4-OL7TH3pd_U/edit#gid=0).

# HnZ Edition

We've edited the mod so that obtaining techs is further integrated into PvPvE:

1. Obtain "Tier Tech Source Components" from NPC loot
2. Bring them to the boss NPC who possesses a "Tier Forge Block"
3. Convert sources to techs using the forge block

![tier](https://user-images.githubusercontent.com/5270319/164908945-b726f0c7-7f56-41d0-8296-7f7b765f3967.png)

## Source Components

Sources can be "forged" into techs.
Can NOT be used to create tiered blocks.

![tiersource](https://user-images.githubusercontent.com/5270319/164909381-5122a7ad-62f3-4ee5-a15c-e61e3b9cbb48.png)

Sources can be obtained in following ways:

|Method|Difficulty|
|---|:---:|
|Looting NPC ships/stations|△|
|Trade with other players|o|
|Vote for the server (type `!v` then `!reward`)|◎|

Drop rate from NPC:

|Tier|Chance|Min Amount|Max Amount|
|---|--:|--:|--:|
|Common|15%|6|40|
|Rare|7%|3|20|
|Exotic|2%|2|10|

Drop rate from `!reward`:

|Tier|Chance|Amount|
|---|--:|--:|
|Common|100%|10|
|Rare|25%|10|
|Exotic|10%|10|

## Forge Blocks

Forge can convert sources to techs. Spawns with boss NPCs.

![b](https://user-images.githubusercontent.com/5270319/164909589-5635aa69-0066-4b0a-928b-1e8c84922a89.jpg)

Forge has following "special" properties as a block:

* indestructible until "compromised" (*1)
* will "vanish" when it enters a safe zone

(*1) -- "compromised" as following:
- Grid (or the forge itself) is "towed" by player grids via connectors, merge blocks, landing gears, etc.
- Grid's ownership has changed due to player's grinding & welding.

Forges spawn with following NPC:

|Tier|Faction Tag(s)|Chance|Location|
|---|---|--:|---|
|Common|NORKS|10%|Earth/Moon|
|Rare|PEAVERS|50%|Space|
|Exotic|PORKS|100%|Deep Space|

Some other properties:

|Tier|Use Per Block|Seconds Per Component|Broadcast (KM)|
|---|--:|--:|--:|
|Common|90|1.6|3|
|Rare|60|3.3|3|
|Exotic|30|5.0|infinite|

## PvP

Forges are the main point of PvP. See the PvP page for rules.