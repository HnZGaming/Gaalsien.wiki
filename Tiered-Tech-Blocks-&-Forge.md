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
|Common|15%|6|20|
|Rare|15%|3|20|
|Exotic|15%|2|10|

Drop rate from `!reward`:

|Tier|Chance|Amount|
|---|--:|--:|
|Common|100%|10|
|Rare|25%|10|
|Exotic|10%|10|

## Forge Blocks

Forge can convert sources to techs. Spawns with boss NPCs.

![b](https://user-images.githubusercontent.com/5270319/164909589-5635aa69-0066-4b0a-928b-1e8c84922a89.jpg)

### Bosses

Block will spawn with following Boss NPCs:

|Tier|Faction Tag(s)|Location|
|---|---|---|
|Common|NORKS|Earth/Moon|
|Rare|PEAVERS|Space|
|Exotic|PORKS|Deep Space|

### Broadcasting

Bosses/Forge will broadcast their location to players in the world.

|Tier|Broadcast (KM)|
|---|--:|
|Common|400|
|Rare|Infinite|
|Exotic|infinite|

### Block invincibility

Block is immune to "mechanical" damage. This is to prevent losing forges during combat.
 
- Block will delete itself when brought into a safe zone.
- Block will delete itself when it's "used up" (*1). 
- `!grind` command can grind down forges.

(*1) -- Block can forge a limited number of techs:

|Tier|Max Forge Count|
|---|--:|
|Common|90|
|Rare|90|
|Exotic|90|

NOTE forge blocks can be used an "infinite shield" and the moderator team will delete any grids exploiting it that way.

## PvP

Forges are the main point of PvP. See [the PvP page](https://github.com/HnZGaming/Gaalsien/wiki/PvE-&-PvP) for rules.