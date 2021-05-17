How to ban users on your community server!

# Edit Game.ini to Ban Players

## Important Note: The server must be stopped / restarted for these changes to take effect.

1. Select "Files" from the Tools panel:

![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

2. Enter the Config folder. If this folder does not exist, create a folder called `Config` by clicking "Options > Create folder" at the top right.
3. Enter the WindowsServer folder. If this folder does not exist, create a folder called `WindowsServer` by clicking "Options > Create folder" at the top right.
4. Inside the WindowsServer folder, edit the Game.ini file. If this file does not exist, create a file called `Game.ini` by clicking "Options > Create file"
5. Underneath the `[/Script/PathOfTitans.IGameSession]` header, enter the Alderon Games ID (AGID) of your banned players, one player per line. To unban a player, simply remove the line with their AGID.

Path:
`/Config/WindowsServer/Game.ini`

TIP: You can use in-line comments (using a semicolon) to list the usernames of the players for better organization.

## Example Game.ini
```
[/Script/PathOfTitans.IGameSession]
BannedUsers=123-456-789 
BannedUsers=543-226-532
BannedUsers=766-980-003 ;DinosaurLover543
```
# Banning Players In-Game

Log into your server and issue the following command: `/ban <playername> <kick reason>` Example: `/ban Jiggy Breaking rule 12`

You can leave the ban reason blank if desired.

