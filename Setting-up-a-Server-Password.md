<a href="https://imgbb.com/"><img src="https://i.ibb.co/XFwwWJs/image-5.png" alt="image-5" border="0" width="100%"></a>
> [!CAUTION]
> We have moved our documentation to a new location! Please visit [Server Password](https://hosting.pathoftitans.wiki/setup/server-password) for the most up-to-date information for this page.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/XFwwWJs/image-5.png" alt="image-5" border="0" width="100%"></a>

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