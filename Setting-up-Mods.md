How to setup mods on your community server!

## Important Note: The server must be stopped / restarted for these changes to take effect.

1. Select "Files" from the Tools panel:

![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

## Setting up the mod to auto download and load on the server

2. Navigate to the following path: `Config/WindowsServer/GameUserSettings.ini`
3. Click on `GameUserSettings.ini` to begin editing the file. All of the lines entered into this file will affect your server. When you are happy with your server configuration options, click save.
4. Under the header `[PathOfTitans.Mods]` add the line `EnabledMods=UGC_M_DYV7XYEGX2_SK` where `UGC_M_DYV7XYEGX2_SK` is the Mod ID of the mod you want to use for your server. UGC_M_DYV7XYEGX2_SK is the unique MOD ID identifier of the mod to enable which will automatically be downloaded and enabled on restart. You can add additional lines to enable more then one mod at once.

## If the mod uses a map you will need to change the default server map.
5. Navigate to the following path: `Config/WindowsServer/Game.ini`
6. Click on `Game.ini` to begin editing the file. All of the lines entered into this file will affect your server. When you are happy with your server configuration options, click save.
7. Under the header `[/Script/PathOfTitans.IGameSession]` add the line `ServerMap=TheGrimExpanse` where `TheGrimExpanse` is the map name of the mod you want to use for your server. 

![](https://cdn.discordapp.com/attachments/405326713602572293/843781018229145600/unknown.png)

# Finding Mod IDs

You can find the ID of mods by looking at their Mod ID in-game. Select the mod you are interested in, and note down the number on the page.

![](https://cdn.discordapp.com/attachments/193204194117681154/850136552441249833/unknown.png)

# Example GameUserSettings.ini

Path:
`/Config/WindowsServer/GameUserSettings.ini`

```
[PathOfTitans.Mods]
;TheGrimExpanse
EnabledMods="UGC_M_DYV7XYEGX2_SK"
;German Shepard Mod (this is a example of mod stacking)
EnabledMods="UGC_M_DYV7XYEGX2_SK"
```

# Example Game.ini

Path:
`/Config/WindowsServer/Game.ini`

```
[/Script/PathOfTitans.IGameSession]
ServerMap=TheGrimExpanse
```

Your mod should now show up when restarting your server and auto download for people joining:

![](https://cdn.discordapp.com/attachments/405326713602572293/843782909109469194/unknown.png)