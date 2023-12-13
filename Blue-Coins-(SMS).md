# Super Mario Sunshine Blue Coins
This feature of PTD is currently exclusive under the `-smss` compiler flag.
This is a recreation of Super Mario Sunshine's Blue Coin system in SMG2.<br/>

#  Edited files
|File Path|Modification Type|Target Project|
|-|-|-|
|/LayoutData/BlueCoinBoard.arc|Custom|SMSS|
|/LayoutData/BlueCoinCounterInStage.arc|Custom|NA|
|/LayoutData/FileInfo.arc|Modified|NA|
|/LayoutData/PauseMenu.arc|Modified|NA|
|/ObjectData/BlueCoin.arc|Custom|NA|
|/ObjectData/BlueCoinClear.arc|Custom|NA|
|/SystemData/BlueCoinIDRangeTable.arc|Custom|NA|

# Saving
Blue Coin collection data saves to a file named `BlueCoinData.bin` in the game's save data.<br/>
There can be *no more* than 255 Blue Coins.

# Setup and Behavior
Blue Coins are tracked using an ID based system. This ID is defined by the Blue Coin's `Obj_arg0`.<br/>
Once a Blue Coin is collected, that ID is marked as collected. All Blue Coins with that ID will use a clear model instead of the standard Blue Coin model.

# Purpose
The purpose of Blue Coins in the Super Mario Starshine project is that they unlock extra levels. This is handled by the Blue Coin Board, a custom layout that is made for spending Blue Coins.

# Counters and the ID Range Table
The Blue Coin system adds four unique Blue Coin counters to the game's menus and HUD.<br/>

* Two on the Pause Menu
* One under the star counter
* One on File Select

The Blue Coin counter on the top of the Pause Menu screen displays the number of collected Blue Coins in the current stage. This is defined the Blue Coin ID Range Table BCSV file.<br/>
![bluecoinidrangetable](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/35037e56-ab70-4e12-b6de-0ed5caa1e889)<br/>
(This is the table seen in Super Mario Starshine)<br/>
<br/>
For example, the `RedBlueExGalaxy` entry is set to ID #30 through ID #59 (or 30 Blue Coin IDs). This means that the Pause Menu counter will only count up for Blue Coins collected in that ID range.<br/>
![bluecoincounterpausemenu](https://github.com/Lord-G-INC/SMG2-Project-Template/assets/74565954/d59bb0c8-c15c-42c2-ad4d-8ffbb18a6993)<br/>
In this example, 4 of the 30 Blue Coins in the 30-59 range are collected.<br/>
This also defines the `/XX` texture to the right of the counter.<br/>
The other three counters display the total number of collected Blue Coins in the entire game.

# Purpose
Blue Coins do not yet have a programmed purpose. They can not be spent.
