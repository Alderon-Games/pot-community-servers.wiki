# List of Admin Chat Commands:

To use these commands, simply log into your server and open the text chat in-game. Type your command and hit "Enter" to execute the command. Text commands can also be used when in Spectator Mode.

## Everyone's Commands:
Commands in this section do not require permission to use.

`/rules` Lists the server's rules.

`/motd` Displays the server's Message of The Day.

`/help` Lists all the commands that player has access to with a short description of each.

`/clear` Clears the current chat channel.

`/mapbug` Copies the current player position to the clip board.

`/bugsnap` Loads a dialogue for submitting a bug snapshot.

`/respawn` Die and respawn.

`/mute <user>` Mutes the specified user.

`/unmute <user>` Unmutes the specified user.

## Teleports:

`/teleport (coordinates)`  Example: `/teleport (X=-91112.6875,Y=-176182.75,Z=13156.462891)`  Teleports yourself to the specified coordinates.

`/teleport <user> (coordinates)`  Example: `/teleport Jiggy (X=-91112.6875,Y=-176182.75,Z=13156.462891)`  Teleports the user to the specified coordinates.

`/teleport <POIname>`  Example: `/teleport talonspoint`  Teleports yourself to a point within the specified POI.

`/teleport <user> <POIname>`  Example: `/teleport Jiggy talonspoint`  Teleports the user to a point within the specified POI.

`/teleportall <POIname>`  Example: `/teleportall talonspoint`  Teleports all users on the server to a point within the specified POI.

`/teleportall (coordinates)`  Example: `/teleportall (X=-91112.6875,Y=-176182.75,Z=13156.462891)`  Teleports all users on the server to the specified coordinates.

## Change Stats:

`/setmarks <number>`   Example: `/setmarks 900`   Sets your marks to the specified number.

`/setmarks <user> <number>`   Example: `/setmarks Jiggy 900`   Sets a players marks to the specified number.

`/heal`   Heals yourself.

`/heal <user>`   Example: `/heal Jiggy`  Heals the specified player

`/godmode`   Apply godmode to yourself. Use this command to toggle it on/off.

`/godmode <user>` Example:`/godmode Jiggy` Apply godmode to a user. Use this command to toggle it on/off.

`/hunger 100` Sets your hunger to 100. Use `/hunger <user> 100` to set a user's stats.
Other examples: `/thirst 300`  `/stamina Jiggy 50` `/oxygen 20`

`/modattr <user> <attribute> <value>` Example: `/modattr Jiggy Stamina -100` Modifies the user's attribute by the value specified. This is additive, rather than `/setattr`, which overrides the value. Some common attributes are `Health` `MaxHealth` `Stamina` `Hunger` `MaxHunger`

`/setattr <user> <attribute> <value>` Example: `/setattr Jiggy Stamina 20` Sets the user's attribute to the value specified. 

`/givequest <user> <questname>` Example: `/givequest Jiggy Collect Mushrooms` Assigns the specified quest to that player.

## Admin Tools

`/save` Forces a server save.

`/promote <user> <adminrole>` Example: `/promote Jiggy dinomaster` Promotes the player to the specified admin role.

`/demote <user>` Example: `/demote Jiggy` Removes all admin roles of that player.

`/kick <user> <kickreason>` Example: `/kick Jiggy Spamming the chat.` Kicks the user with a message. You can optionally leave the message blank.

`/ban <user> <banreason>` Example: `/ban Jiggy Breaking rule number 12` Bans the user with a message. You can optionally leave the message blank.

`/restart <seconds>` Example: `/restart 120` Restarts the server after the specified number of seconds.

`/cancelrestart` Cancels the server restart.

`/announce <message>` Example: `/announce Everyone kill Jiggy for bonus points!` Makes an announcement to everyone on the server.

`/listpoi` Lists all the POIs on the current map.

`/listquests` Lists all quests currently available.

`/listroles` Lists all roles currently available.

`/weather <type>` Example: `/weather clearsky` Sets the weather to the specified weather type. Types available are: `ClearSky` `Overcast` `Fog` `Cloudy` `Rain` and `Storm`

`/timeofday <time>` Example: `/timeofday night` Sets the time of day. Available times are `morning` `night` `day` and optionally you can specify a number for more precise time, example: `/timeofday 2000`. Midday is 1200 and midnight is 2400 or 0.

`/night` Shorthand for `/timeofday night`. Other shorthand time commands are `/day` and `/morning` 