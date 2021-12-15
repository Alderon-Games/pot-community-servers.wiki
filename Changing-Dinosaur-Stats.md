# Important Note: The server must be stopped / restarted for these changes to take effect.

The following are all the available server configuration options.

To change the configuration options, click on Files and navigate to the following path:
`Config/WindowsServer/Game.ini`

Click on `Game.ini` to begin editing the file. All of the lines entered into this file will affect your server. When you are happy with your server configuration options, click save.

**Note:** Each option must be on its own line or else it will not work.

![](https://camo.githubusercontent.com/cbda0789ee41375e648eb08e4c4ecbcc1cf1ffd225878cbd5fee321bf7ac5b3d/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3430353332363731333630323537323239332f3834333738303431303233363630303332302f756e6b6e6f776e2e706e67)

## Editing Dinosaur Stats

**Note: Each stat edit must be on it's own line and must be listed under the IGameSession header.**

`CurveOverrides=(CurveName="Styracosaurus.Core.MaxThirst",Values=(1000,2000,3000,4000,5000))`
To edit a dinosaurs stats without requiring mods, you must manually set each stat value for each dinosaur, including growth stages.
The format for stats are as follows:
`CurveOverrides=(CurveName="Styracosaurus.Core.MaxThirst",Values=(1000,2000,3000,4000,5000))`
Where the name of the dinosaur must correspond to the full name of the dino species, and the 5 numbers correspond to each growth stage of the dinosaur starting from Hatchling (Hatchling, Juvenile, Adolescent, Sub-Adult, Adult).

### All editable stats:

`MaxHealth` - Maximum health. Example: `150,250,350,500,650`

`MaxStamina` - Maximum stamina. Example: `100,100,100,100,100`

`CombatWeight`- The combat weight of a dinosaur that affects how much damage is taken from attacks. Heavy weights will take significantly less damaged compared to light weights. Example: `350,800,1100,2000,2700`

`Armor` - Additional damage reduction from combat. Example: `1,1,1,1,1`

`MovementSpeedMultiplier` - Adjusts all forms of movement speed. Example: `1,1,1,1,1`

`SprintingSpeedMultiplier` - Adjusts only sprinting speed. Example: `1,1,1,1,1`

`TrottingSpeedMultiplier` - Adjusts only trotting speed. Example: `1,1,1,1,1`

`BodyFoodAmount` - The amount of food the corpse of this dinosaur contains. Example: `100,200,300,400,500`

`MaxHunger` - Maximum food this dinosaur can eat until it's full. Example: `50,100,150,200,250`

`MaxThirst` - Maximum water this dinosaur can drink until it's full. Example: `50,100,150,200,250`

`HungerDepletionRate` - Hunger drained per second. Example: `0.03,0.07,0.10,0.13,0.17`

`ThirstDepletionRate` - Thirst drained per second. Example: `0.03,0.07,0.10,0.13,0.17` 

`FoodConsumptionRate` - Food ingested per second while eating from a food item. Example: `20,25,35,45,50`

`WaterConsumptionRate`- Water ingested per second while drinking from a water source. Example: `20,25,35,45,50`
 
`MaxOxygen` - Maximum oxygen when underwater. Example: `100,100,100,100,100`

`OxygenDepletionRate` - Oxygen drained per second when underwater. Example: `2,2,2,2,2`

`OxygenRecoveryRate` - Oxygen recovered when above water. Example: `5,5,5,5,5`

`FallingLegDamage` - Damage applied to the leg of a dinosaur when it falls hard enough to break a leg. Example: `10,50,50,50,50`

`LegHealRate` - Bone break damage healed per second. Example: `1,1,1,1,1`

`BleedingRate` - Amount of active bleeding per second. Should be kept at 0 Example: `0,0,0,0,0`

`BleedingHealRate` - Amount of bleeding healed per second. Example: `0.032,0.032,0.032,0.032,0.032`

`PoisonRate`- Amount of active poison damage per second. Should be kept at 0 Example: `0,0,0,0,0` 

`PoisonHealRate` - Amount of poison healed per second. Example: `0.032,0.032,0.032,0.032,0.032`

`VenomRate`- Amount of active venom damage per second. Should be kept at 0 Example: `0,0,0,0,0`

`VenomHealRate` - Amount of venom healed per second. Example: `0.016,0.016,0.016,0.016,0.016` 

`HungerDamage` - Damage per second applied when starving, as a percentage of total health. Example: `0.2,0.2,0.2,0.2,0.2`

`ThirstDamage` - Damage per second applied when dying of thirst, as a percentage of total health. Example: `0.2,0.2,0.2,0.2,0.2`

`OxygenDamage` - Damage per second applied when drowning, as a percentage of total health. Example: `6,6,6,6,6`

`PoisonDamage` - Damage per second applied when dying of poison, as a percentage of total health. Example: `0.2,0.2,0.2,0.2,0.2`

`LimpHealthThreshold` - Applies bone break when a dinosaur falls and has this amount or less of its total health bar. Example: `0.5,0.3,0.3,0.3,0.3`

`BodyFoodCorpseThreshold` - Currently unused.

`HealthRecoveryRate` - Health recovered per second when out of combat. Example: `0.83,1.19,1.46,1.67,1.83`

`StaminaRecoveryRate` - Stamina recovered per second when out of combat. Example: `3.33,2.96,2.67,2.42,2.22`

`GrowthPerSecond` - Allows you to change the incoming growth amount per dinosaur. Is also affected by Server Growth Multipliers and Passive Growth. Example: `1,1,1,1,1` (Default value for all dinosaurs)

`FallDeathSpeed` - Velocity at impact on ground that will kill this dinosaur. Example: `2600,2600,2600,2600,2600`

`TurnRadiusMultiplier` - Adjusts the turn radius of the dinosaur when moving, excluding precise movement. Example: `2,1.75,1.5,1.25,1`

`TurnInPlaceRadiusMultiplier` - Adjusts the turning speed when using precise movement. Example: `1,1,1,1,1`

## Example Contents of **Game.ini**

Note: Each line must be listed under the corresponding header.

TIP: You can use in-line comments (using a semicolon) to add notes about commands for better organization.

```
[/Script/PathOfTitans.IGameSession]
CurveOverrides=(CurveName="Styracosaurus.Core.MaxThirst",Values=(500,600,700,800,900))
CurveOverrides=(CurveName="Styracosaurus.Core.MaxHunger",Values=(1000,2000,3000,4000,5000))
CurveOverrides=(CurveName="Allosaurus.Core.MaxOxygen",Values=(100,200,300,400,500))
```