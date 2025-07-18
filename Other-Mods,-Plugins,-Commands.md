## Relative Top Speed

Lightweight grids can go fast, otherwise slow.

||Light|Medium|Heavy|
|---|---:|---:|---:|
|Small|250m/s|175m/s|100m/s|
|Large|200m/s|150m/s|100m/s|

||Light|Medium|Heavy|
|---|---:|---:|---:|
|Small|10,000kg|300,000kg|400,000kg|
|Large|200,000kg|5,000,000kg|8,000,000kg|

## Instant Grinder

Type `!grind this` on a cockpit to instantly shred the entire grid into components.

Remarks:

* Do NOT run this command on a large grid.
* Do NOT run this command on a "connected" grid.
* Loss of assets will NOT be restored by admin.

Components will be pushed to your character inventory. 
The character inventory will "expand" beyond the vanilla capacity in order to accomodate everything,
but there's a finite extent of the character inventory that leads to "nonretractable" state: about **60-70 slots**.
It is strongly recommended that you empty out the grid's inventories beforehand but ultimately there's no 100% safety with this command.

Command will attempt to process every other grid connected to the subject grid.
Make sure that your grid is neither connected to other grids via connector blocks nor merge blocks.

## Racing

[Command list in code](https://github.com/HnZGaming/TorchRacing/blob/main/TorchRacing/TorchRacing/RacingCommandModule.cs)
|Command|Parameters|Description|
|:--|:--|:--|
|`!race commands`||Show the list of all available commands|
|`!race createtrack`|Race ID (text)|Create/register a new race track|
|`!race deletetrack`||Delete/unregister a race track|
|`!race addcp`|Radius (number)<br>Use SafeZone or not (boolean)|Add a new checkpoint to the track at the current player position|
|`!race replacecp`|Checkpoint index (number)<br>Radius (number)<br>Use SafeZone or not (boolean)|Replace the current checkpoint's position|
|`!race deletecp`||Delete the current checkpoint in the current track|
|`!race deleteallcp`||Delete all the checkpoints in the current track|
|`!race showallcp`||Show all the checkpoints in the current track|
|`!race join`|Race ID (text)|Join a race|
|`!race exit`||Exit the race|
|`!race start`|Lap count (number)|Start a race on the current track|
|`!race reset`||Reset the current race|

## Other Chat Commands

|Command|Description|
|---|---|
|`!longhelp`|List up all the commands.|
|`!sc (keywords)`|Search commands by keywords.|
|`!motd`|Open this screen.|
|`!discord`|Join our discord.|
|`!lag profile`|See your server resource usage.|
|`!fixship`|Apply magic to a glitchy grid.|
|`!grind this`|Insta-grind a grid.|
|`!blocklimit mylimit`|List up your block limiter state. |
|`!v` then `!reward`|Vote for this server :)|