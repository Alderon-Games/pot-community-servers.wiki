Setting up a password on your server is encouraged if you intend to play with just your friends or with a closed community.

**Important Note:** The server must be stopped while editing server files. You must save your edits and restart your server for any edits to take effect.

Note: more information about server configuration options can be found here: https://github.com/Alderon-Games/pot-community-servers/wiki/Server-Configuration-Options

To add a password you must add the `ServerPassword` line in your `Game.ini` file, under the `[/Script/PathOfTitans.IGameSession]` header.

Path: `Config/WindowsServer/Game.ini`
## Example Contents of Game.ini
```
[/Script/PathOfTitans.IGameSession]
ServerPassword=Password123
```