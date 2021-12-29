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
- We recommend installing an RCON Client, in this example we will use the `mcrcon` RCON found here: https://github.com/Tiiffi/mcrcon
- However you should be able to use any Source / Valve RCON compatible client. Some however might crash if they have implemented the protocol incorrectly.

`mcrcon` is a command line tool, you will need to run it via command prompt. By default it will output text and automatically close so clicking the executable won't work.

- Please replace 127.0.0.1 with your servers external IP address
```
./mcrcon -H 127.0.0.1 -P 7778 -p password
```

- After connecting you can run the help command to list what commands you can run.

![](https://cdn.discordapp.com/attachments/829916984849727488/925162388439830528/unknown.png)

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