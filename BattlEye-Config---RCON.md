## Important Note: The server must be stopped / restarted for these changes to take effect.

1. Select "Files" from the Tools panel:

![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

2. Enter the Config folder. If this folder does not exist, create a folder called `Config` by clicking "Options > Create folder" at the top right.
3. Enter the WindowsServer folder. If this folder does not exist, create a folder called `WindowsServer` by clicking "Options > Create folder" at the top right.
4. Inside the WindowsServer folder, edit the Game.ini file. If this file does not exist, create a file called `Game.ini` by clicking "Options > Create file"
5. Underneath the `[BattlEye]` header, create the entries specified in the below example.

Path:
`/Config/WindowsServer/Game.ini`

## Example Game.ini
```
[BattlEye]
; Enabled / true / false
bEnabled=true
; Logs eg PathOfTitans/Plugins/BattlEye/ThirdParty/Win64/BEServer_x64.log
bLogging=false
; Port Number for Rcon (0 = Auto Detect / Game Port + 2) eg 7779
; 7777 = Default Game Port
; 7778 = Default Query Port + 1
; 7779 = Default BattlEye Port + 2
; 7780 = Default Stats Port + 3
RconPort=0
; Rcon Password (Empty = Disabled)
RconPassword=""
; Max Ping (0 = Disabled)
MaxPing=0
```

## Connecting to RCON
- We reccomend installing a RCON Client, in this example we will use battleWarden RCON found here: https://battlewarden.net/downloads/

1. Create a server with the server manager, enter your RCON login details
![](https://cdn.discordapp.com/attachments/844259654058246174/845443274244358184/unknown.png)

2. Press connect and join your server, you will see yourself join in rcon eg:
```
(2021-05-22 | 09:27:35) : Player #0 AlderonMatt (XXX.XXX.XXX.XXX:2058) connected
(2021-05-22 | 09:27:46) : Player #0 AlderonMatt - BE GUID: 29688ed81c1e2c84a2d4503168163bc2
(2021-05-22 | 09:27:47) : Verified GUID (29688ed81c1e2c84a2d4503168163bc2) of player #0 AlderonMatt
(2021-05-22 | 09:27:47) : Connected to BE Master
```

3. You can use the UI to run commands, kick people. As this RCON is made for Arma 3. Not all commands will work for Path of Titans.
![](https://cdn.discordapp.com/attachments/844259654058246174/845443431207403580/unknown.png)

4. You can run commands on players and kick / ban them:
![](https://cdn.discordapp.com/attachments/844259654058246174/845443557296701471/unknown.png)

![](https://cdn.discordapp.com/attachments/844259654058246174/845441687371513897/unknown.png)