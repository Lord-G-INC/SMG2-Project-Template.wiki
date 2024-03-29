The Blue Coin Board is a custom layout with the purpose of trading Blue Coins for bonus stages.<br/>
This project was made by Evanbowl for SPG64's project Super Mario Starshine.

# Files
|File Path|Modification Type|Target Project|
|-|-|-|
|/LayoutData/BlueCoinBoard.arc|Custom|SMSS|
|/SystemData/BlueCoinBoardDataTable.arc|Custom|SMSS|

# Setup and Behavior
This layout is accessed by interacting with a BlueCoinSign with the proper MSBF setup.<br/>

![bluecoinsign](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/dc34fb08-c3ee-4877-92a8-ae381e3625d2)<br/>
The BlueCoinSign. Currently visually identical to the "StarListBoard" object from the original game.<br/>

![BlueCoinBoard](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/2cb26869-493a-4a6b-87be-89b847897581)<br/>
The custom layout. This is where the player is prompted to select a stage.<br/>
The stage's name is not revealed to the player until that stage's button is unlocked.<br/>

# Blue Coin Board Data Table
This BCSV table determines the destination stage and scenario for each buttons, as well as the price for each button.<br/>

![bluecoinboarddatatable](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/448783fa-ba25-44e6-8608-c7983e28f99d)<br/>
Each button can have its own price. Here, they are all set to 30, as used in Super Mario Starshine.

# Blue Coin Board Data Table Customization Example
![BlueCoinBoardCustomPrices](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/d8ac6c34-2837-4a5c-8804-bb8ac50eda9d)<br/>
Example of custom pricing.

![bluecoinboarddatatable2](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/3c553a3b-3068-4803-930a-a87672457ad1)<br/>
The BCSV table looks like this. However, the amount of Blue Coins to unlock all 8 levels in this example would be 278, a value that is not achievable with the Blue Coin System, as the maximum Blue Coins per save file is 255.

# MSBT Text Information
The Blue Coin Board's text data is stored in this location:<br/>
    Archive: /LocalizeData/Language/MessageData/LayoutMessage.arc<br/>
    File: /LayoutMessage.arc/Layout_BlueCoinBoard.msbt

Note: [galaxymsbt](https://github.com/SunakazeKun/galaxymsbt) might throw an error when opening this file due to the usage of additional text icons. If so, additional icon entries will need to be added in the configurations.

|Text Name|Number Arg Indices|String Arg Indices|Usage Description|
|-|-|-|-|
|BoardButton_Locked|0|1|Used by locked buttons|
|BoardButton_UnlockedCleared|NA|0|Used by unlocked, and cleared buttons|
|BoardButton_UnlockedUncleared|NA|0|Used by unlocked, and uncleared buttons|
|BoardInfoWindow_ConfirmPlayStage|NA|0|Confirmation window to play selected stage|
|BoardInfoWindow_ConfirmPlayStageNo|NA|NA|Play confirmation window "No" option|
|BoardInfoWindow_ConfirmPlayStageYes|NA|NA|Play confirmation window "Yes" option|
|BoardInfoWindow_ConfirmUnlockStage|0, 1|NA|Confirmation window to unlock selected stage|
|BoardInfoWindow_ConfirmUnlockStageNo|NA|NA|Unlock confirmation window "No" option|
|BoardInfoWindow_ConfirmUnlockStageYes|NA|NA|Unlock confirmation window "Yes" option|
|BoardInfoWindow_NotEnoughBlueCoins|NA|NA|Warning message for not having enough Blue Coins|
|BoardTitle|NA|NA|Title text, placed on the upper portion of the screen|
|WinBase_AllSpent|NA|NA|Used by the side window, replaces the Blue Coin Counter when all 8 buttons are unlocked|
|WinBase_Complete|NA|NA|Used by the side window, replaces the Blue Coin Counter when all 8 buttons are unlocked and cleared|
|WinBase_Locked|0|1|Used by the side window, appears when pointing over a locked button|
|WinBase_NoSelection|NA|NA|Used by the side window, appears when not pointing at a button|
|WinBase_Unlocked|NA|0|Used by the side window, appears when pointing at an unlocked, but not cleared button|
|WinBase_Unlocked|NA|0|Used by the side window, appears when pointing at an unlocked and cleared button|

# Technical Details
The Blue Coin Board saves to the first 8 of the 32 existing Blue Coin Flags.
