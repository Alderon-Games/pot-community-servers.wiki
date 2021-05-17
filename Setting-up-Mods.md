How to setup mods on your community server!

## Important Note: The server must be stopped / restarted for these changes to take effect.

1. Select Files:
![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

2. Create a folder called Config if it doesn't exist.
3. Create a folder called WindowsServer
4. Create a file called GameUserSettings.ini
5. Place the following contents in the file and change the mod id to the one you want.

![](https://cdn.discordapp.com/attachments/405326713602572293/843781018229145600/unknown.png)

Path:
`/Config/WindowsServer/GameUserSettings.ini`

GameUserSettings.ini
`[PathOfTitans.Mods]
EnabledMods=1`

1 is the unique identifier of the mod to enable which will automatically be downloaded and enabled on restart.
You can add additional lines to enable more then one mod at once. For example:

`[PathOfTitans.Mods]
EnabledMods=1
EnabledMods=2
`

Your mod should now show up when restarting your server and auto download for people joining:
![](https://cdn.discordapp.com/attachments/405326713602572293/843782909109469194/unknown.png)




