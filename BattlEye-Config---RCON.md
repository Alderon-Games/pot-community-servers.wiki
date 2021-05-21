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
; Port Number for Rcon (Leave this commented out unless you are using your own server hardware)
;RconPort=7778
; Rcon Password (Empty = Disabled)
RconPassword=""
; Max Ping (0 = Disabled)
MaxPing=0
```

## Connecting to RCON



