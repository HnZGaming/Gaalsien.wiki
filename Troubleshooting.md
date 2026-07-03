## How to locate client logs

1. Open `%appdata%/SpaceEngineers`
2. Find a bunch of files like `SpaceEngineers_[date]_[time].log`
3. Pick the latest one

## Crash on joining a server/sector

Lower the graphics settings to the bottom & try again

## "Lost connection to the host"

- Reboot Steam.
- Reboot PC.
- Make sure your computer's clock is up to date.
- Try VPN or your phone's tethering network.

## "Server is not responding"

1. Try VPN or your phone's tethering network.
2. Give it 15 minutes of idle time then try reconnecting. Steam auth will invalidate your login status by then.

If none of that worked, apply this client-side fix:
https://wiki.sigmadraconis.games/en/support (find "Space Engineers Known Connection Bugs")

or

![image](https://user-images.githubusercontent.com/5270319/169655956-9030e579-f4af-4a74-9056-a165925882aa.png)

If that didn't work:

1. [Join Discord](https://discord.gg/jAG5E7uz) and see if the server is actually running (ping @Admin if not running!)
2. [Delete shader cache](https://steamcommunity.com/app/244850/discussions/6/144513248281506789/)
3. [Make sure Steam is set to allow downloads during gameplay](https://i.imgur.com/ew5m6jP.png)
4. [Change Steam Download Region](https://i.imgur.com/mCSUqgv.png)
5. [Clear download cache](https://help.steampowered.com/en/faqs/view/6AD7-820D-8BE5-E51F)
5. Clear mods: delete `workshop` folder in `C:\Program Files (x86)\Steam\steamapps`
6. [Verify Integrity of Game Files](https://i.imgur.com/rwydlBp.png)
7. [Log out of Steam using "Change Account"](https://i.imgur.com/EotNoOi.png) then completely quit Steam before logging back in

or the worst case:

![image](https://github.com/user-attachments/assets/b2204a3a-7917-49f3-be44-7b1dbc15a9a4)

Note that there might be a mod version mismatch in case some mod has updated after the last server reboot and your client has a newer version. Please ping the admin to reboot the server.

## Grids disappered

See [Cleanup Conditions](#cleanup-conditions), otherwise report to the moderator team.

## Cannot place new blocks

See [Building Limits](#building-limits)

## Weapons/turrets don't seem to be working after crossing the sector border

WeaponCore is known to malfunction after border-crossing. Press F5 to get it back working.