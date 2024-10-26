# Backup & Reimbursement

Things in the game are backed up in the disk and can be retrieved for later rollbacks, as follows:

|Subject|Backup Interval|Storage Duration|Retrieval|
|:--|:--|:--|:--|
|World data|Every 30 minutes|7 days|Server crash rollback|
|Player grids|Every 3 hours|2 days|Player request|

Player assets may be retrieved from the backup upon request, under the following conditions:

|Cause|Reimbursement|Examples|
|:--|:--:|:--|
|Admin error|o|Erratic cleanup logic|
|Game error|o|Grids slipping through voxels|
|Player error\*|x|Player action, command, client network issues|
|"Harsh reality"\*|x|Server crash, server sim/network issues, "feature" bugs|

Note that admin team can decline player requests for any reasons that are not listed here, but such cases will be documented and shared to the community.

## Player Errors

We won't recover things that are lost in the normal gameplay or for failing to acknowledge warnings. Following is some more examples:

* Failing to secure grids on server restart, despite warnings
* Faction members's "mischief"; considered as a HR error

## "Harsh reality"

In other words, "it is what it is"; following is a few examples:

### Server crash

A small team of admins cannot reimburse for every player on every server crash. There are "vanilla server crashes" which are just bound to happen, whatever we try. Admin team is constantly inspecting and addressing the causes.

### Server sim/network issues

Server resource is finite and can't scale on the fly, or predict the sum of player activity beforehand. Players are advised to play carefully when the server is peaked, and requested to help upgrade the server by donation. Admin team is hard at server optimization under the hood. 

### "Feature" bugs

There are well-known game bugs that KSH has either declared as a feature or ignored for years. Admins *may* reimburse for these bugs in case they feel pity for players with less than 100 hours into the game.