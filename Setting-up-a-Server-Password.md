How to setup Rules on your community server!

## Important Note: The server must be stopped / restarted for these changes to take effect.

Note: more information about server configuration options can be found here: https://github.com/Alderon-Games/pot-community-servers/wiki/Server-Configuration-Options

1. Select "Files" from the Tools panel:

![](https://cdn.discordapp.com/attachments/405326713602572293/843780410236600320/unknown.png)

2. Navigate to the following path: `Config/WindowsServer/Game.ini`
3. Click on `Game.ini` to begin editing the file. All of the lines entered into this file will affect your server. When you are happy with your server configuration options, click save.
4. Under the header `[/Script/PathOfTitans.IGameSession]` add the line `ServerPassword=Password123` where `Password123` is the password you want to use for your server.

**Note:** Each option must be on its own line or else it will not work.

## Example Contents of Game.ini
Note: Each line must be listed under the corresponding header.

```
[/Script/PathOfTitans.IGameSession]
ServerPassword=Password123
```