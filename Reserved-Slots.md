## Important Note: The server must be stopped / restarted for these changes to take effect.

How to enable and disable certain base game dinosaurs.

1. Select "Files" from the Tools panel:

![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

2. Navigate to the following path: `Config/WindowsServer`

3. Click on Game.ini to begin editing the file. All of the lines entered into this file will affect your server. When you are happy with your server configuration options, click save.

Game.ini - Setting Reserved Slot Limit
```
[/Script/PathOfTitans.IGameSession]
ReservedSlots=20
```

If the Player Limit is 100. This reserved slot line will let the server go up to 120 with 20 slots being reserved for admins. Currently 20 is the default so if you are fine with this you don't have to add this line.

You can set what roles should have reserved slots enabled in "Add or remove player roles" wiki page.

Commands.ini
```
[Role:Teleporter]
+Permission=teleport
ReservedSlot=True

[PlayerRoles]
123-456-789=Teleporter
```