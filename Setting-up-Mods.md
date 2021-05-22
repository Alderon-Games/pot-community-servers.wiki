How to setup mods on your community server!

## Important Note: The server must be stopped / restarted for these changes to take effect.

1. Select "Files" from the Tools panel:

![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

## Setting up the mod to auto download and load on the server

2. Navigate to the following path: `Config/WindowsServer/GameUserSettings.ini`
3. Click on `GameUserSettings.ini` to begin editing the file. All of the lines entered into this file will affect your server. When you are happy with your server configuration options, click save.
4. Under the header `[PathOfTitans.Mods]` add the line `EnabledMods=1` where `1` is the number of the mod you want to use for your server. 1 is the unique identifier of the mod to enable which will automatically be downloaded and enabled on restart. You can add additional lines to enable more then one mod at once.

## If the mod uses a map you will need to change the default server map.
5. Navigate to the following path: `Config/WindowsServer/Engine.ini`
6. Click on `Engine.ini` to begin editing the file. All of the lines entered into this file will affect your server. When you are happy with your server configuration options, click save.
7. Under the header `[/Script/EngineSettings.GameMapsSettings]` add the line `ServerDefaultMap=TheGrimExpanse` where `TheGrimExpanse` is the map name of the mod you want to use for your server. 

![](https://cdn.discordapp.com/attachments/405326713602572293/843781018229145600/unknown.png)

# Example GameUserSettings.ini

Path:
`/Config/WindowsServer/GameUserSettings.ini`

```
[PathOfTitans.Mods]
; Mod Id 1 = TheGrimExpanse
EnabledMods=1
; Mod Id 2 = Stoneclaw Highlands (this is a example of mod stacking)
EnabledMods=2
```

# Example Engine.ini

Path:
`/Config/WindowsServer/Engine.ini`

```
[/Script/EngineSettings.GameMapsSettings]
ServerDefaultMap=TheGrimExpanse
```

Your mod should now show up when restarting your server and auto download for people joining:

![](https://cdn.discordapp.com/attachments/405326713602572293/843782909109469194/unknown.png)