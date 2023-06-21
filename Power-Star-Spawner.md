# Behavior
An object that spawns a Power Star through a switch.

# Note
Although this object spawns a Power Star, the `AppearPowerStarObj` setting is not used. It is entirely determined by `Obj_arg0`.<br/>

# Parameters

|Parameter Name|Type|Name|Default Value|Purpose|
|-|-|-|-|-|
|`Obj_arg0`|long|Target Star ID|1|Defined below|
|`Obj_arg1`|long|Spawn Mode|-1|Defined below|
|`Obj_arg2`|long|Spawn Delay|0|Delay between `SW_A` activation and star spawn|
|`Obj_arg3`|bool|Spawn Sound Effect|false|Defined below|
|`Obj_arg4`|bool|Start Star Spawn at Player|false|Defined below|
|`Obj_arg5`|long|Spawn Condition|-1|List defined below|
|`SW_A`|Switch (Read)|Start Appear|NA|Activate to spawn star|<br/><br/>

ActionSound.bcsv Entry Name: `OjPowerStarSpawnerSpawn`<br/>

`Obj_arg1`
|Case|Behavior|
|-|-|
|-1 (Default)|Standard Appear|
|0|Instant Appear|
|1||
|2||
|3||




