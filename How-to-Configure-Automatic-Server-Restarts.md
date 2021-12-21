Important Note: The server must be stopped while editing server files. You must save your edits and restart your server for any edits to take effect.

# Configure Restarts through the Game.ini

To change the configuration options, click on Files and navigate to the following path:
`Config/WindowsServer/Game.ini`

Click on `Game.ini` to begin editing the file. Type out the server configurations options (below) to enable them. All of the lines entered into this file will affect your server. When you are happy with your server configuration options, click save. This method of setting server restarts is highly recommended, as it will warn players in-game when the player is going to restart.

**Note:** Each option must be on its own line or else it will not work.

`bServerAutoRestart=false` - Enables automatic server restarts.

`RestartLengthInSeconds=10800` - Specifies the time between automatic server restarts in seconds. Players will be warned every 2,1 hours - 30,10,5,1 minutes - 10,5,4,3,2,1 seconds before restart.

### Example Contents of **Game.ini**
```
[/Script/PathOfTitans.IGameSession]
bServerAutoRestart=false
RestartLengthInSeconds=10800
```