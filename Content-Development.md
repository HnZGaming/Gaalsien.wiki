# Editing Orks

## Editing prefabs

In case you want to edit `Deff Ship`:

1. Create a local world based on the vanilla world `Star System`
2. Add the following mods:
    - [HnZ Orks](https://steamcommunity.com/sharedfiles/filedetails/?id=3371461789)
    - [Modular Encounters System](https://steamcommunity.com/workshop/filedetails/?id=1521905890)
3. Enable copy & paste in the world configuration
4. Enable admin mode from `F10` menu
5. Open File Explorer in `$YourSteamInstallation\steamapps\workshop\content\244850\3371461789\Data\Encounters\SpawnGroups`
6. Find the `Deff Ship` spawn group by looking up a `<SpawnGroup>` element with its `Id/SubtypeId` being `Orks-SpawnGroup-Ship-DeffShip`
7. Find the `Deff Ship` prefab name by looking up the spawn group's `Prefabs/Prefab` element with its `SubtypeId` attribute (which is `(NPC-ORK) Deff Ship`)
3. In the game, type in `/MES.Spawn.Prefab.(NPC-ORK) Deff Ship` and make sure the Deff Ship is spawned in front of your character
4. ✨Do your edit on the prefab✨
5. Press `Ctrl + C` to copy the prefab into the clipboard
6. In `F11` menu, press `Export clipboard to file` button
7. Submit the file to the organizer

## Editing behaviors

TBD