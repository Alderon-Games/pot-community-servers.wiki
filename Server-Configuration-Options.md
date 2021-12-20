# Important Note: The server must be stopped / restarted for these changes to take effect.

The following are all the available server configuration options.

To change the configuration options, click on Files and navigate to the following path:
`Config/WindowsServer/Game.ini`

Click on `Game.ini` to begin editing the file. All of the lines entered into this file will affect your server. When you are happy with your server configuration options, click save.

**Note:** Each option must be on its own line or else it will not work.

![](https://camo.githubusercontent.com/cbda0789ee41375e648eb08e4c4ecbcc1cf1ffd225878cbd5fee321bf7ac5b3d/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3430353332363731333630323537323239332f3834333738303431303233363630303332302f756e6b6e6f776e2e706e67)

## IGameSession Options
Note: Each line must be listed under the corresponding header.

`ServerName=My_Server` - Specifies the public name of the server. Note: To have a space in your server name, you must use underscores `_` as spaces.

`MaxPlayers=100` - Sets the max number of players on a server.

`ServerPassword=Password123` - Sets a password to enter the server.

`bServerPaidUsersOnly=false` - Specifies if the server allows free-to-play users to join.

`bServerAllowChat=true` - Enables or disables text chat for the entire server.

`bServerGlobalChat=true` - Enables or disables the global chat channel on the server.

`bServerFish=true` - Enables or disables fish spawning.

`bServerWaterQualitySystem=true` - Enables or disables the water quality system.

`bServerWaystoneCooldownRemoval=true` - Enables or disables the ability for players to spend marks to insta-cooldown Waystones.

`OverrideWaystoneCooldown=-1` - Overrides the cooldown timer for Waystones in seconds. -1 will use the default cooldown timer.

`bServerFallDamage=true` - Enables or disables fall damage for all users on the server.

`ServerDiscord=aY5CzgZk` - Specifies the connected community Discord server. This must be only the letters/numbers after the discord.gg part of the server invite link. Example: `https://discord.gg/aY5CzgZk` should only use `aY5CzgZk` Be sure to use a permanent invite link, or else it will expire.

`bServerAutoRestart=false` - Enables automatic server restarts.

`RestartLengthInSeconds=10800` - Specifies the time between automatic server restarts in seconds. Players will be warned every 2,1 hours - 30,10,5,1 minutes - 10,5,4,3,2,1 seconds before restart.

`ServerDeadBodyTime=0` - Specifies how long a dead body will persist for in seconds. A value of 0 means it will persist forever. 

`bServerAllowMap=true` - Enables or disables the map and minimap for the entire server.

`+AllowedCharacters=DinosaurName` - Disables all dinosaurs except the listed dinosaurs. [More information here.](https://github.com/Alderon-Games/pot-community-servers/wiki/Enabling-and-Disabling-Dinosaurs)

`bServerHomeCaves=true` - Enables or disables home caves on your server.

`bServerEditAbilitiesInHomeCaves=true` - If true, players can only edit abilities in their home caves. If false, players can edit their abilities anywhere so long as they are sleeping. Recommended to be set to `true` if you also enable home caves on your server.

`bServerHatchlingCaves=true` - Enables/Disables the tutorial Hatchling Caves. If this is enabled, players will spawn in a tutorial area at `0` growth, and completing quests will bring them to `0.3` growth by the time they exit. If this is disabled, players will spawn in the world at `0.3` growth and completely skip the tutorial.

`bServerGrowth=true` - Enables/Disables Growth on your server. If disabled, all dinosaurs will spawn as Adults, and all existing characters will be bumped up to Adult.

`GlobalPassiveGrowthPerMinute=0` - Adds additional passive growth per second to all dinosaurs. Remember, full growth = `1` so a good value for this might be `0.005`, which means a player would take 200 minutes (3.3 hours) to reach adulthood. Growth amount currently applies equally across all dinosaurs. Setting this to `0` disables passive growth.

`QuestGrowthMultiplier=1` - Allows you to adjust the rate of growth earned by players when they complete quests. If you want to disable growth from quests, set this value to `0`.

## IGameMode Options
Note: Each line must be listed under the corresponding header.

`ServerStartingTime=1350` - Specifies the time of day the server begins at after a restart. Time is scaled between 0-2400. Example: `100` = 1:00 AM, `1200` = 12:00 PM, and `1800` = 6:00 PM

`bServerDynamicTimeOfDay=1` - Specifies if the server uses a fixed or dynamic time of day.

`bServerRestrictCarnivoreGrouping=false` - Specifies if the server restricts carnivore grouping to the same species. (Revision 13324)

`ServerDayLength=240` - Specified the length (in minutes) of a full day cycle.

`MaxGroupSize=10` - Sets the maximum number of slots allowed for player groups.

`MaxGroupLeaderCommunicationDistance=50000` - Sets the distance (in meters) for players to be able to see their other group members.

## BattlEye Options
`bEnabled=true` - Enables or disables BattlEye anti-cheat.

## Example Contents of **Game.ini**

Note: Each line must be listed under the corresponding header.

TIP: You can use in-line comments (using a semicolon) to add notes about commands for better organization.

```
[/Script/PathOfTitans.IGameSession]
ServerName=Server
MaxPlayers=100
ServerPassword=Password123
bServerPaidUsersOnly=false
bServerAllowChat=true
bServerGlobalChat=true
bServerFish=true
bServerWaterQualitySystem=true
bServerWaystoneCooldownRemoval=true
bServerFallDamage=true
ServerDiscord=
bServerAutoRestart=false
RestartLengthInSeconds=10800
ServerDeadBodyTime=0

[/Script/PathOfTitans.IGameMode]
; Time of Day that the game starts with 0-2400
ServerStartingTime=1350
; Use Dynamic Time Of Day (Animated Day Night Cycle)
bServerDynamicTimeOfDay=1
; Length in Minutes of a Full Day Cycle
ServerDayLength=240
MaxGroupSize=10
MaxGroupLeaderCommunicationDistance=50000

[BattlEye]
bEnabled=true
```