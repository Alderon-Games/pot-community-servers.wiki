`Config/WindowsServer/Game.ini`

```
[/Script/PathOfTitans.IGameSession]
ServerName=Server
ServerPassword=
bServerPaidUsersOnly=false
bServerAllowChat=true
bServerGlobalChat=true
bServerBattleye=true
bServerFish=true
bServerWaterQualitySystem=true
bServerWaystoneCooldownRemoval=true
bServerFallDamage=true
ServerDiscord=
; 3 hour auto restarts
; Notification at: 2,1 hours - 30,10,5,1 minutes - 10,5,4,3,2,1 seconds before restart
bServerAutoRestart=false
RestartLengthInSeconds=10800
```

```
[/Script/PathOfTitans.IGameMode]
; Time of Day that the game starts with 0-2400
ServerStartingTime=1350
; Use Dynamic Time Of Day (Animated Day Night Cycle)
bServerDynamicTimeOfDay=1
; Length in Minutes of a Full Day Cycle
ServerDayLength=240

MaxGroupSize=10
MaxGroupLeaderCommunicationDistance=50000
```
