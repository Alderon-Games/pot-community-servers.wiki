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

TIP: You can use in-line comments (using a semicolon) to add notes about players for better organization.

Note: the Username here does not have to be correct. Bans are only compared to the Alderon Games ID (UniqueID). This means the player can change their name and the ban still applies, or you can type the username wrong and it will still work as long as the UniqueID is correct.

## Example Game.ini
```
[/Script/PathOfTitans.IGameSession]
BannedUsers=(Username="DinoBoy445",UniqueID="123-456-789") 
BannedUsers=(Username="CupcakePanda",UniqueID="543-226-532")
BannedUsers=(Username="KangarooBoing88",UniqueID="766-980-003") ;Broke rule 12 and was very rude.
```
# Banning Players In-Game

## Via Chat Commands

### Ban A User
Log into your server and issue the following command: `/ban <playername> <kick reason>` Example: `/ban Jiggy Breaking rule 12`

You can leave the ban reason blank if desired.

### Unban A User
`/unban PlayerID` - Unbans the user.

## Via Spectator Tool

While in Spectator Mode, you are able to click "Ban" next to the player's name to ban them from the server. Upon banning a player, it will prompt you for a ban reason. This is optional, and can be left blank if desired.

![](https://camo.githubusercontent.com/4a10e6549aed7ba01a89940633931e3ab10ad6746f727430cb5cece0c8ed6db1/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3633393432343530373830363734343630392f3834333830393331333035393633353230302f756e6b6e6f776e2e706e67)