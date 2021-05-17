How to setup admins on your community server!

# Edit Game.ini to add Server Admins

## Important Note: The server must be stopped / restarted for these changes to take effect.

1. Select "Files" from the Tools panel:

![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

2. Enter the Config folder. If this folder does not exist, create a folder called `Config` by clicking "Options > Create folder" at the top right.
3. Enter the WindowsServer folder. If this folder does not exist, create a folder called `WindowsServer` by clicking "Options > Create folder" at the top right.
4. Inside the WindowsServer folder, edit the Game.ini file. If this file does not exist, create a file called `Game.ini` by clicking "Options > Create file"
5. Underneath the `[/Script/PathOfTitans.IGameSession]` header, enter the Alderon Games ID (AGID) of your admins, one player per line. You can add additional lines to enable more then one admin at once. To remove an admin, simply remove the line with their AGID.

Path:
`/Config/WindowsServer/Game.ini`

TIP: You can use in-line comments (using a semicolon) to add notes about players for better organization.

## Example Game.ini
```
[/Script/PathOfTitans.IGameSession]
ServerAdmins=048-236-424
ServerAdmins=123-456-789 ;Best friends with KangarooBoing88
ServerAdmins=543-226-532
```