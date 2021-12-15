# Important Note: The server must be stopped / restarted for these changes to take effect.

The following are all the available server configuration options.

To change the configuration options, click on Files and navigate to the following path:
`Config/WindowsServer/Game.ini`

Click on `Game.ini` to begin editing the file. All of the lines entered into this file will affect your server. When you are happy with your server configuration options, click save.

**Note:** Each option must be on its own line or else it will not work.

![](https://camo.githubusercontent.com/cbda0789ee41375e648eb08e4c4ecbcc1cf1ffd225878cbd5fee321bf7ac5b3d/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3430353332363731333630323537323239332f3834333738303431303233363630303332302f756e6b6e6f776e2e706e67)

## Editing Dinosaur Stats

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

`HungerDepletionRate` - Amount of hunger drained per second. Example: `0.03,0.07,0.10,0.13,0.17`

`ThirstDepletionRate` - Amount of thirst drained per second. Example: `0.03,0.07,0.10,0.13,0.17` 

`FoodConsumptionRate` - Amount of food ingested per second while eating from a food item. Example: `20,25,35,45,50`

`WaterConsumptionRate`- Amount of water ingested per second while drinking from a water source. Example: `20,25,35,45,50`
 
`MaxOxygen` - Maximum oxygen when underwater. Example: `100,100,100,100,100`

`OxygenDepletionRate` - Amount of oxygen drained per second when underwater. Example: `2,2,2,2,2`

`OxygenRecoveryRate` - Amount of oxygen recovered when above water. Example: `5,5,5,5,5`
`FallingLegDamage`Example: 
`LegHealRate`Example: 
`BleedingRate`Example: 
`BleedingHealRate`Example: 
`PoisonRate`Example: 
`PoisonHealRate`Example: 
`VenomRate`Example: 
`VenomHealRate`Example: 
`HungerDamage`Example: 
`ThirstDamage`Example: 
`OxygenDamage`Example: 
`PoisonDamage`Example: 
`LimpHealthThreshold`Example: 
`BodyFoodCorpseThreshold`Example: 
`HealthRecoveryRate`Example: 
`StaminaRecoveryRate`Example: 
`GrowthPerSecond`Example: 
`FallDeathSpeed`Example: 
`TurnRadiusMultiplier`Example: 
`TurnInPlaceRadiusMultiplier`Example: 

## IGameSession Options
Note: Each line must be listed under the IGameSession header.
`CurveOverrides=(CurveName="Styracosaurus.Core.MaxThirst",Values=(1000.000000,2000.00000,3000.000000,4000.000000,5000.000000))`