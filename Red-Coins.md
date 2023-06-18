# Red Coins in SMG2

# Required Files
* /LayoutData/RedCoinCounter.arc (Custom)
* /LayoutData/RedCoinCounterPlayer.arc (Custom)
* /ObjectData/RedCoin.arc (Custom)
* /ObjectData/RedCoinSwitch.arc (Custom and Optional)

# Behavior
Red Coins activate an event when all of them are collected, typically 8.

# Setup and Usage
Red Coins must be linked to a Red Coin Controller through Group ID. Once all the linked Red Coins are collected, the `SW_A` event linked to the Red Coin Controller is activated. 

# Object Arguments (Red Coin)
* `Obj_arg0` float, `SW_B` activation launch velocity, Default: 250
* `Obj_arg1` bool, Use MapObjConnector, Default: false
* `Obj_arg2` bool, Use Air Bubble, Default: false
* `Obj_arg3` bool, Invalidate Shadows, Default: false
* `Obj_arg4` long, `SW_B` activation appear delay, Default: 0<br/>
* `Obj_arg5` bool, Red Coin Counter Number Position, Default: false (Red Coin position), Enabled: Mario's position<br/>
<br/>

![redcoinappear](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/43971d61-145c-4d2a-adfd-08b05aecd0d3)<br/>
This Red Coin is spawned using `SW_B` and is using the default `Obj_arg0` launch velocity value of 250.<br/>
The appearance can be delayed using `Obj_arg4`<br/>
Red Coins will never time out.<br/><br/>

![redcoinairbubble](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/2f3741f6-d0a3-45ff-838d-58c6055e3882)<br/>
This Red Coin is in an Air Bubble as `Obj_arg2` is set to true.<br/><br/>

![invalidateshadow](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/e6a9f215-1526-43fa-bd15-00d7426454e6)<br/>
`Obj_arg3` disables the creation of a shadow<br/><br/>



![redcoinlayoutpos](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/d3848851-1077-4c5c-a077-e4e2465126ca)<br/>
`Obj_arg5` determines the number layout behavior. The left Red Coin uses the default option (-1), which means the number will appear and follow the Red Coin's position. The second Red Coin has `Obj_arg5` set to 0, which causes the number to follow the player instead.


# Object Arguments (Red Coin Controller)
* `Obj_arg0` bool, Reward Coins, Default: true
* `Obj_arg1` long, Power Star Check, Default: 0
* `Obj_arg2` long, Picture Font Icon ID, Default: Power Star (55)

`Obj_arg0` determines if 2 coins should be rewarded when a Red Coin is collected. This is true by default.<br/><br/>

![redcoincounterstarindicator](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/1b18be4f-dba2-4e03-bd38-4c31ea0f04f0)<br/>
Object arguments 1 and 2 determine the small star icon. This icon only appears when the Star ID defined in `Obj_arg1` is collected. `Obj_arg2` determines the Picture Font Icon ID to display. The number must not be in hex.<br/>
If Icon 0x72 (Bronze Power Star) is desired, then 114 would be set in the `Obj_arg1` field.<br/>
This feature is entirely optional.