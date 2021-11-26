How to setup player roles on your community server. These roles can be used to give players access to specific commands, and give them unique colors in chat!

# Edit Commands.ini to modify player roles

## Important Note: The server must be stopped / restarted for these changes to take effect.

1. Select "Files" from the Tools panel:

![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

2. Enter the Config folder. If this folder does not exist, create a folder called `Config` by clicking "Options > Create folder" at the top right.
3. Enter the WindowsServer folder. If this folder does not exist, create a folder called `WindowsServer` by clicking "Options > Create folder" at the top right.
4. Inside the WindowsServer folder, edit the Commands.ini file. If this file does not exist, create a file called `Commands.ini` by clicking "Options > Create file"

Path:
`/Config/WindowsServer/Commands.ini`

5. Add some player roles. For each player role you must create a section with the title "[Role:RoleName]" where "RoleName" is the name of the role you want to create.
6. Add some command permissions to your player role so that someone with this role can execute those commands. In order to add a permission, you must add a line underneath your role like so: "+Permission=PermissionName", where "PermissionName" is the name of the command permission to allow. You can find a list of commands [here](https://github.com/Alderon-Games/pot-community-servers/wiki/Admin-Chat-Commands).
7. Add a custom color to your new role. Adding a color is similar to adding a command permission: "ChatColor={R=255,G=255,B=255,A=255}", where the R,G,B values range from 0 - 255 and combine to make up the color. Changing the "A" value will do nothing as it controls transparency and is locked to 255. The default color if left undefined is white.
8. Assign your new role to a player. You can do this by creating a new section "[PlayerRoles]", and underneath, you can enter the Alderon Games ID (AGID) of the player, followed by "=", followed by the role name. Alternatively, as a server admin, you can use the command "/promote (playername) (rolename)" and "/demote (playername)" in-game to assign or unassign player roles.
9. There is some additional customization you can add to your player role. Add these lines under your player role section and set their value:
```
OverrideAdminChatColor=True/False
Set to True to allow the specific player role chat color to override the default whitelisted admin chat color. Default value = False.

AllowSpectatorAccess=True/False
Set to True to allow the specific player role to access the "Spectator" mode and the admin panel. Default value = False.

ReservedSlot=True/False
Set to True to allow the specific player role to have a reserved slot in the server. Default value = False.

CreatorModeAccess=True/False
Set to True to allow creator mode access for a player. Default value = False.
```

## Example Commands.ini:
```
[Role:Teleporter]
+Permission=teleport
+Permission=teleportall
ChatColor=(R=0,G=255,B=0,A=255)
OverrideAdminChatColor=True
ReservedSlot=True

[PlayerRoles]
123-456-789=Teleporter
```