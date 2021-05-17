# Important Note: The server must be stopped / restarted for these changes to take effect.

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

# Configure Restarts through the Automatic Restart Tool Panel

**NOTE:** The Automatic Restart Tool panel will NOT warn players in-game of restarts and can make it look like the server has crashed. We highly reccomend using the above methods instead of this panel. 

First, expand the Automatic Restart Tool panel.

![](https://cdn.discordapp.com/attachments/639424507806744609/843802200233082890/unknown.png)

### Daily Restarts:
This server will automatically restart at the specified time. 

### Timer:
If greater than zero, the server will automatically restart every specified hours after above time.

### Player Count Threshold:

If player count on server is greater than or equal to this value, the server restart will be delayed until player count falls below this threshold.  Set to '0' to disable. This is useful if you want to avoid interrupting your players for server restarts, or have consistently low player numbers during certain times of the day that can be slotted for restarts.