How to ban users on your community server!

## Important Note: The server must be stopped / restarted for these changes to take effect.

1. Select "Files" from the Tools panel:

![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

2. Enter the Config folder. If this folder does not exist, create a folder called `Config` by clicking "Options > Create folder" at the top right.
3. Inside the Config folder, create a folder called `WindowsServer` by clicking "Options > Create folder" at the top right.
4. Inside the WindowsServer folder, create a file called `Game.ini` by clicking "Options > Create file"
5. Place the following contents in the file and change the player IDs to your desired users.

![](https://cdn.discordapp.com/attachments/405326713602572293/843781018229145600/unknown.png)

Path:
`/Config/WindowsServer/Game.ini`

GameUserSettings.ini
```
[/Script/PathOfTitans.IGameSession]
BannedUsers=048-236-424
```

You can add additional lines to enable more then one banned user at once. For example:

```
[/Script/PathOfTitans.IGameSession]
BannedUsers=048-236-424
BannedUsers=603-047-747
```


TODO: add /ban <playerid>
/unban.
