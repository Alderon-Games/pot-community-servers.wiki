You can use Source RCON protocol to help moderate your server. You can configure and setup RCON with the following steps.

Important Note: The server must be stopped / restarted for these changes to take effect.

1. Inside the WindowsServer folder, edit the Game.ini file.
Path:
`/Config/WindowsServer/Game.ini`
2. Underneath the `[SourceRCON]` header, create the entries specified in the below example.

## Example Game.ini
```
[SourceRCON]
bEnabled=true
bLogging=true
Password="password"
Port=0
IP="0.0.0.0"
MaxFailedAttempts=5
```

## Config Information
- When IP is set to 0.0.0.0 will bind to all local addresses, if you want it to only bind to one adapter please insert that local address there instead.
- MaxFailedAttempts will ban the IP from RCON connections after this many failed attempts.
- A default port of 0 will auto determine the port which will be Game Server Port + 2.
```7777 = Default Game Port
7778 = Default Query Port + 1
7779 = Default Rcon Port + 2
7780 = Default Stats Port + 3
```

## Connecting to RCON
- We recommend installing an RCON Client, in this example we will use the mcrcon RCON found here: https://github.com/Tiiffi/mcrcon
- However you should be able to use any Source / Valve RCON compatible client. Some however might crash if they have implemented the protocol incorrectly.

1. Create a server with the server manager, enter your RCON login details
![](https://cdn.discordapp.com/attachments/844259654058246174/845443274244358184/unknown.png)

2. Press connect and join your server, you will see yourself join in RCON. Example:
```
(2021-05-22 | 09:27:35) : Player #0 AlderonMatt (XXX.XXX.XXX.XXX:2058) connected
(2021-05-22 | 09:27:46) : Player #0 AlderonMatt - BE GUID: 29688ed81c1e2c84a2d4503168163bc2
(2021-05-22 | 09:27:47) : Verified GUID (29688ed81c1e2c84a2d4503168163bc2) of player #0 AlderonMatt
(2021-05-22 | 09:27:47) : Connected to BE Master
```

3. You can use the UI to run commands, kick people, and more. Please Note: because this RCON is made for Arma 3, not all commands will work for Path of Titans.
![](https://cdn.discordapp.com/attachments/844259654058246174/845443431207403580/unknown.png)

4. You can run commands on players and kick / ban them:
![](https://cdn.discordapp.com/attachments/844259654058246174/845443557296701471/unknown.png)

![](https://cdn.discordapp.com/attachments/844259654058246174/845441687371513897/unknown.png)

# Executable Commands

You can execute chat commands through the BattlEye RCON client. The syntax for commands can differ depending on the type of command. The result of issued commands is displayed in the server console (not the BattlEye RCON client console).

### Standalone Commands 
Commands that don't require a player to be executed. These commands can be executed normally in the BattlEye RCON command line,
however the prefix is `#` rather than `/`.

Example: 
* `#teleportall talonspoint` will teleport all players to Talons Point.

### Normal Commands 
Any command that is not a standalone command. These are executed similarly to a standalone command but they must specify a player to execute from with the `$` character followed by their username, AGID or BattlEye ID.

Example:
* `#$123-456-789 heal` will heal the player with AGID `123-456-789`.
* `#$Dinoman setattr hunger 100` will set the hunger of the player with the username `Dinoman` to 100
* `#$0 goto TalonsPoint` will make the player with BattlEye ID 0 goto TalonsPoint.

### List of all Standalone Commands
The following commands are `Standalone Commands`, and all commands not listed here are normal commands. For detailed explanations of the commands, go to [Admin Commands](https://github.com/Alderon-Games/pot-community-servers/wiki/Admin-Chat-Commands).
* `#HealAll`
* `#ProfileServer [Start/Stop]`
* `#WaterQuality [Tag] [Quality]`
* `#WaystoneCooldown [Tag] [Cooldown]`
* `#Restart <Seconds>`
* `#CancelRestart`
* `#TimeOfDay [Time]`
* `#Day`
* `#Night`
* `#Morning`
* `#ClearBodies`
* `#Weather [Type]`
* `#Save`
* `#Load`
* `#Ban [Username] <Reason>`
* `#Unban [Username]`
* `#Kick [Username] <Reason>`
* `#Announce [Announcement]`
* `#TeleportAll [XYZ]`