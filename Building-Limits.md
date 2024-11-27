You can only build certain blocks to certain numbers, so that everyone gets to play lag-free.

## Block Limits (Main Sector)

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
|Weapons|Any weapons|-|25|
|Homing missile weapons|Missile turrets etc|-|5|

* Programmable blocks will "overheat" if the computation takes 0.35ms per frame.
* Type `!blocklimit mylimit` to see your status.

(\*1): Subparts have additional conditions due to the game's physics performance issue:
- for grids with 500+ blocks, up to 1x subpart block can be placed.
- for grids with 1000+ blocks, no subpart blocks can be placed.

(\*2): Junction conveyors are the block with 6 ports, which usually come en masse with workshop BPs.

These limits exist for performance reasons. There are several ways to "cheat" the system (eg. connecting grids together as "cluster"), but that will result in a warning, removal of associated grids or other punishments.

## Anti-patterns

Following constructions may be swiftly removed by admins.
|Description|Image|
|:--|:--|
|Auto-rotating solar panels|![image](https://github.com/user-attachments/assets/045f5920-63c4-43bd-a642-ce6060699245)|
|Multi-piston boring rigs|![image](https://github.com/user-attachments/assets/182b829c-f801-47b4-89d6-775e4fee8cf4)|

## Auto Moderator

Grids will be "shut off" as a preemptive measure for the server to prevent excess server resource use by a minority of big players.

* All player grids are constantly monitored
* Players will receive a warning before any of their grids are getting shut off
* Players can profile themselves with the `!lag profile` command at any time

Creative server allows you to paste in and profile a grid before you build it in the survival server.
Note that there are per-grid and per-player measurements, both set to the same threshold, so the creative server doesn't guarantee your success unless you paste in all your existing grids along with the new grid.

See [Server-Lags-and-Optimizations Page](https://github.com/HnZGaming/Gaalsien/wiki/Server-Lags-and-Optimizations) for general tips to optimize your grids. For technical details of the automod plugin, [see the GitHub page](https://github.com/HnZGaming/TorchAutoModerator).

## Underground Police

Following blocks will delete/explode when build/placed underground:

* Beacons
* Antennae
* Turrets
* Decoys

These blocks would've been used to exploit the PvP/PvE systems underground.