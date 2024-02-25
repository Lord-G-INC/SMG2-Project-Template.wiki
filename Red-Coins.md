# Required Files
|File Path and Name|Type|
|-|-|
|/LayoutData/RedCoinCounter.arc|Custom|
|/LayoutData/RedCoinCounterPlayer.arc|Custom|
|/ObjectData/RedCoin.arc|Custom|
|/ObjectData/RedCoinSwitch.arc|Custom|

# Behavior
Red Coins activate an event when all of them are collected, typically 8.

# Setup and Usage
Red Coins must be linked to a Red Coin Controller through Group ID. Once all the linked Red Coins are collected, the `SW_A` event linked to the Red Coin Controller is activated.<br/>

![redcoinall](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/6b8d00f7-fbaf-4400-b2b3-e5e721e83c5b)<br/>
Here, a [Power Star Spawner](https://github.com/Lord-G-INC/SMG2-Project-Template/wiki/Power-Star-Spawner) is linked to the Red Coin Controller.


# Parameters (Red Coin)
|Parameter Name|Type|Name|Default Value|Purpose|
|-|-|-|-|-|
|`Obj_arg0`|float|`SW_B` activation launch velocity|250|Defined below|
|`Obj_arg1`|bool|Use MapObjConnector|false|Defined below|
|`Obj_arg2`|bool|Use Air Bubble|false|Defined below|
|`Obj_arg3`|bool|Invalidate Shadows|false|Defined below|
|`Obj_arg4`|long|`SW_B` activation appear delay|0|Defined below|
|`Obj_arg5`|bool|Red Coin Counter Number Position|false|Defined below|
|`SW_APPEAR`|Switch (Read)|NA|NA|Appear|
|`SW_A`|Switch (Write)|NA|NA|Activates on coin collection|
|`SW_B`|Switch (Read)|NA|NA|Appear Pop|
|`GroupId`|long|Red Coin Group|NA|Links Red Coins to the Red Coin Controller|<br/><br/>

![redcoinappear](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/43971d61-145c-4d2a-adfd-08b05aecd0d3)<br/>
This Red Coin is spawned using `SW_B` and is using the default `Obj_arg0` launch velocity value of 250.<br/>
The appearance can be delayed using `Obj_arg4`<br/>
Red Coins will never time out.<br/><br/>


`Obj_arg1` determines if the Red Coin should move along with moving objects.<br/><br/>

![redcoinairbubble](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/2f3741f6-d0a3-45ff-838d-58c6055e3882)<br/>
This Red Coin is in an Air Bubble as `Obj_arg2` is set to true.<br/><br/>

![invalidateshadow](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/e6a9f215-1526-43fa-bd15-00d7426454e6)<br/>
`Obj_arg3` disables the creation of a shadow<br/><br/>

![redcoinlayoutpos](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/d3848851-1077-4c5c-a077-e4e2465126ca)<br/>
`Obj_arg5` determines the number layout behavior. The left Red Coin uses the default option (-1), which means the number will appear and follow the Red Coin's position. The right Red Coin has `Obj_arg5` set to 0, which causes the number to follow the player instead.

# Parameters  (Red Coin Controller)
|Parameter Name|Type|Name|Default Value|Purpose|
|-|-|-|-|-|
|`Obj_arg0`|bool|Reward Coins|true|Defined below|
|`Obj_arg1`|long|Power Star Check|0 (Disabled)|Defined below|
|`Obj_arg2`|long|Picture Font Icon ID|55 (Power Star)|Defined below|
|`Obj_arg3`|long|Layout Visibility Behavior|-1|Defined below|
|`Obj_arg3`|long|Layout Visibility Behavior|-1|Defined below|
|`Obj_arg3`|long|Layout Visibility Behavior|-1|Defined below|
|`Obj_arg7`|long|Layout Visibility Behavior|-1|Defined below|
|`SW_A`|Switch (Write)|NA|NA|Activates when all linked Red Coins are collected|
|`GroupId`|long|Red Coin Group|NA|Links Red Coins to the Red Coin Controller|

`Obj_arg0` determines if 2 coins should be rewarded when a Red Coin is collected. This is true by default.<br/><br/>

![redcoincounterstarindicator](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/1b18be4f-dba2-4e03-bd38-4c31ea0f04f0)<br/>
Object arguments 1 and 2 determine the small star icon. This icon only appears when the Star ID defined in `Obj_arg1` is collected. `Obj_arg2` determines the Picture Font Icon ID to display. The number must not be in hex.<br/>
If Icon 0x72 (Bronze Power Star) is desired, then 114 would be set in the `Obj_arg2` field.<br/>
This feature is entirely optional.

`Obj_arg3` determines the RedCoinCounter's visibility behavior. Default (-1) sets the layout to appear on collection of the first coin.<br/>
Setting it to 0 will cause the layout to be constantly visible, until all linked Red Coins are collected.