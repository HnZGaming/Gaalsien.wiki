## Block Limiter

You can only build certain blocks to certain numbers, so that everyone gets to play lag-free.

|Category|Blocks|Per player|Per grid
|---|---|---:|---:|
|All Blocks|All Blocks|20,000|15,000|
|Subparts|Pistons + Rotors + Hinges|-|2 (\*1)|
|Assemblers|All Assemblers|10|-|
|Refineries|All Refineries|10|-|
|Production|Assemblers + Refineries + Generators|-|16|
|Welders|All Welders|10|10|
|Grinders|All Grinders|10|10|
|Drills|All Drills|12|12|
|BARS|All Build-And-Repair-System Blocks|1|1|
|Gas Tanks|All Gas Tanks|-|16|
|Reactors|All Reactors|-|10|
|Batteries|All Batteries|-|36|
|Gravity|All Gravity-Generating Blocks|-|3|
|Junctions|Junction Conveyors(\*2)|-|50|

* Programmable blocks will "overheat" if the computation takes 0.35ms per frame.
* Type `!blocklimit mylimit` to see your status.

(\*1): Subparts have additional conditions due to the game's physics performance issue:
- for grids with 500+ blocks, up to 1x subpart block can be placed.
- for grids with 1000+ blocks, no subpart blocks can be placed.

(\*2): Junction conveyors are the block with 6 ports, which usually come en masse with workshop BPs.

These limits exist for performance reasons. There are several ways to "cheat" the system (eg. connecting grids together as "cluster"), but that will result in a warning, removal of associated grids or other punishments.

## Auto Moderator

Player grids will be automatically "shut off" if they're consuming excess server resource beyond the threshold.

* All player grids are constantly monitored
* Players will receive a warning before any of their grids are getting shut off
* Players can profile themselves with the `!lag profile` command at any time

Following is some of general/typical measures to optimize your grids:

* Conveyor ports. Tubes (2x ports) are favorable to junctions (6x ports).
* Gas-related blocks. Vents, generators, tanks, hydrogen thrusters.
* Production blocks on a moving grid.
* Programmable blocks. For [Isy's Inventory Manager script](https://steamcommunity.com/sharedfiles/filedetails/?id=1216126863), set the max ms to `0.05`.

For technical details [see the GitHub page](https://github.com/HnZGaming/TorchAutoModerator).

## Underground Police

Following blocks will delete/explode when build/placed underground:

* Beacons
* Antennae
* Turrets
* Decoys

These blocks would've been used to exploit the PvP/PvE systems underground.