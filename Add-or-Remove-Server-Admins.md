How to setup admins on your community server!

## Important Note: The server must be stopped / restarted for these changes to take effect.

1. Select Files:
![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

2. Create a folder called Config if it doesn't exist.
3. Create a folder called WindowsServer
4. Create a file called Game.ini
5. Place the following contents in the file and change the admin ids to the one you want.

![](https://cdn.discordapp.com/attachments/405326713602572293/843781018229145600/unknown.png)

Path:
`/Config/WindowsServer/Game.ini`

GameUserSettings.ini
```
[/Script/PathOfTitans.IGameSession]
ServerAdmins=048-236-424
```

You can add additional lines to enable more then one admin at once. For example:

```
[/Script/PathOfTitans.IGameSession]
ServerAdmins=048-236-424
ServerAdmins=603-047-747
```


