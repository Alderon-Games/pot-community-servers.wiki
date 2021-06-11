# List of Admin Chat Commands:

To use these commands, simply log into your server and open the text chat in-game. Type your command and hit "Enter" to execute the command. Text commands can also be used when in Spectator Mode.

Optional parameters can be added anywhere inside the command and will change the way the command works. Example is /teleport - By default, it teleports safely, making sure the player is on ground and not inside anything. But the keyword `unsafe` will stop the teleport from checking for a safe location. (Revision 13190)

When creating player roles, the permission to allow any command is the name of the command unless otherwise stated, for example, "/bring" relies on the "teleport" permission, so you would allow that permission. (In revision 13169)

## Everyone's Commands:
Commands in this section do not require permission to use.

`/rules`
> Lists the server's rules.

`/motd` 
> Displays the server's Message of The Day.

`/help` 
> Lists all the commands that player has access to with a short description of each.

`/clear` 
> Clears the current chat channel.

`/mapbug` 
> Copies the current player position to the clip board.

`/bugsnap` 
> Loads a dialogue for submitting a bug snapshot.

`/respawn` 
> Die and respawn.

`/mute <user>` 
> Mutes the specified user.

`/unmute <user>` 
> Unmutes the specified user.

## Teleports:

`/teleport (coordinates)`  
> Example: `/teleport (X=-91112.6875,Y=-176182.75,Z=13156.462891)` <br>
>  Teleports yourself to the specified coordinates. <br>
> `unsafe` Optional parameter, use to change from a safe teleport to an unsafe teleport

`/teleport <user> (coordinates)`  
> Example: `/teleport Jiggy (X=-91112.6875,Y=-176182.75,Z=13156.462891)`  <br>
> Teleports the user to the specified coordinates. <br>
> `unsafe` Optional parameter, use to change from a safe teleport to an unsafe teleport

`/teleport <user> <user>`  
> Example: `/teleport Bob Steve`  <br>
> Teleports the first user to the second user. <br>
> `unsafe` Optional parameter, use to change from a safe teleport to an unsafe teleport

`/teleport <POIname>`  
> Example: `/teleport talonspoint`  <br>
> Teleports yourself to a point within the specified POI. <br>
> `unsafe` Optional parameter, use to change from a safe teleport to an unsafe teleport

`/teleport <user> <POIname>`  
> Example: `/teleport Jiggy talonspoint` <br>
> Teleports the user to a point within the specified POI. <br>
> `unsafe` Optional parameter, use to change from a safe teleport to an unsafe teleport

`/bring <user>` 
> Example: `/bring Jiggy` Brings the user to your location. <br>
> `unsafe` Optional parameter, use to change from a safe teleport to an unsafe teleport <br>
> `+Permission=teleport` 

`/goto <location>` 
> Example `/goto talonspoint` <br>
> Teleports you to the target location. The location can be either a username, a POI, or coordinates. <br>
> `unsafe` Optional parameter, use to change from a safe teleport to an unsafe teleport <br>
> `+Permission=teleport`

`/teleportall <POIname>`  
> Example: `/teleportall talonspoint` <br>
> Teleports all users on the server to a point within the specified POI.

`/teleportall (coordinates)`  
> Example: `/teleportall (X=-91112.6875,Y=-176182.75,Z=13156.462891)`  <br>
> Teleports all users on the server to the specified coordinates.

## Change Stats:

`/setmarks <number>` 
> Example: `/setmarks 900` <br>
> Sets your marks to the specified number.

`/setmarks <user> <number>`
> Example: `/setmarks Jiggy 900` <br>
> Sets a players marks to the specified number.

`/heal`
> Heals yourself.

`/healall`
> Heals everyone.

`/heal <user>`
> Example: `/heal Jiggy` <br>
> Heals the specified player

`/godmode` 
> Apply godmode to yourself. Use this command to toggle it on/off.

`/godmode <user>` 
> Example:`/godmode Jiggy` <br>
> Apply godmode to a user. Use this command to toggle it on/off.

`/hunger 100` 
> Sets your hunger to 100. Use `/hunger <user> 100` to set a user's stats.
Other examples: `/thirst 300`  `/stamina Jiggy 50` `/oxygen 20`<br>
> `+Permission=modify attribute`

`/modattr <user> <attribute> <value>` 
> Example: `/modattr Jiggy Stamina -100` <br>
> Modifies the user's attribute by the value specified. This is additive, rather than `/setattr`, which overrides the value. Some common attributes are `Health` `MaxHealth` `Stamina` `Hunger` `MaxHunger` <br>
> `+Permission=modify attribute`

`/setattr <user> <attribute> <value>` 
> Example: `/setattr Jiggy Stamina 20` <br>
> Sets the user's attribute to the value specified. <br>
> `+Permission=modify attribute`

`/givequest <user> <questname>` 
> Example: `/givequest Jiggy Collect Mushrooms` <br>
> Assigns the specified quest to that player.

## Admin Tools:

`/save` 
> Forces a server save.

`/promote <user> <adminrole>` 
> Example: `/promote Jiggy dinomaster` <br>
> Promotes the player to the specified admin role.

`/demote <user>` 
> Example: `/demote Jiggy` <br>
> Removes all admin roles of that player.

`/kick <user> <kickreason>` 
> Example: `/kick Jiggy Spamming the chat.` <br>
> Kicks the user with a message. You can optionally leave the message blank.

`/ban <user> <banreason>` 
> Example: `/ban Jiggy Breaking rule number 12` <br>
> Bans the user with a message. You can optionally leave the message blank.

`/restart <seconds>` 
> Example: `/restart 120` <br>
> Restarts the server after the specified number of seconds.

`/cancelrestart` 
> Cancels the server restart. <br>
> `+Permission=restart`

`/announce <message>` 
> Example: `/announce Everyone kill Jiggy for bonus points!` <br>
> Makes an announcement to everyone on the server.

`/listpoi` 
> Lists all the POIs on the current map.

`/listquests` 
> Lists all quests currently available.

`/listroles` 
> Lists all roles currently available.

`/weather <type>` 
> Example: `/weather clearsky`<br>
> Sets the weather to the specified weather type. Types available are: `ClearSky` `Overcast` `Fog` `Cloudy` `Rain` and `Storm`

`/timeofday <time>` 
> Example: `/timeofday night` <br>
> Sets the time of day. Available times are `morning` `night` `day` and optionally you can specify a number for more precise time, example: `/timeofday 2000`. Midday is 1200 and midnight is 2400 or 0.<br>
> `+Permission=time of day`

`/night` 
> Shorthand for `/timeofday night`. Other shorthand time commands are `/day` and `/morning`<br>
> `+Permission=time of day` 

`/clearbodies` 
> Clears all dead bodies from the map.