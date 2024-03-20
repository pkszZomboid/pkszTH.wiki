# Detailed explanation for files<br>

## Preamble
All files can be commented out with --<br>
-- <- Please use it to make classification easier or to write notes. <br>
It's best to avoid empty lines because you don't know what will happen.<br>
I think spaces is probably okay...<br>

## _eventMod.txt

In the initial state, it is written as this<br>

> `--`<br>
> `vanilla/vanilla`<br>
> `pkszTH/pkszTH`<br>

<br>
It is written to load the vanilla pattern first, then the pkszTH pattern<br>
However, the pkszTH pattern does not exist in the initial state<br>
If you just want to edit something, it's a good idea to create a pattern using pkszTH. <br>
pkszTH is already loaded, right? That's true? hey?<br>

If you want to add a new entry, write it one line at a time using the following rules:
> [modID]/[HeaderName]


#### writing sample
> `--`<br>
> `vanilla/vanilla`<br>
> `pkszTH/pkszTH`<br>
> `Max/madax`<br>
> `AuthenticZBackpacks+/AuthenticZ`<br>
-- In this sample, Madax Weapon and AuthenticZ are set to be loaded.

You are now ready to add MOD items.<br>
<br>
[ tips ]<br>
- Rest assured that MOD items will not load unless the MOD corresponding to the ModID is active<br>
- By deleting "_eventMod.txt", all vanilla event data can be returned to the initial state the next time Zomboid is started<br>
- At that time, the _history file will also be deleted and a new one will be created.
- Even if the vanilla data is deleted by deleting "_eventMod.txt", the event data for the mod will be retained as is<br>
<br><br>

## [xxx]_event.txt
In this file configure the event pattern

> `eventID = food3`<br>
> `eventDescription = Junk food`<br>
> `eventNote = Risk : better hurry`<br>
> `eventType = nomal`<br>
> `eventTimeout = 24`<br>
> `HordeDensity = 12`<br>
> `InventoryItem = Base.Lunchbox`<br>
> `loadOutSelectCD = food3`<br>
> `cordListSelectCD = food,common`<br>
> `leaderOutfit = Police`<br>

* **eventID**<br>
Write a unique ID name<br>
If there are 20 IDs, the probability of one event occurring is 5%<br>
This ID is not linked anything. Don't worry about what happens next, just give it a name you like.<br>
(Avoid using whitespace characters)<br>
If the same ID exists in "_event.txt" that is read later, it will be overwritten<br>
Of course, you can intentionally overwrite the ID later.<br>
* **eventDescription**<br>
Set the event title displayed on the pager<br>
There is no character limit, but real pagers have strict character limits...<br>
If you want to pursue realistic phenomena, think of words with instantaneous power.
* **eventNote**<br>
Set the characters displayed on the third line of the pager<br>
There is no character limit here either, but since the display time is short, we recommend a number of characters that can be read instantly.<br>
By default, use risk notation, but I think you can use anything you like<br>
* **eventTimeout**<br>
Set the time limit for the event. <br>
1 corresponds to 10 minutes of game time (6 = 1 hour)<br>
You can adjust the magnification in the sandbox settings<br>
* **HordeDensity**<br>
Sets the number of zombies that appear at the target coordinates<br>
* **InventoryItem**<br>
Set up a container item to store your loot. <br>
Currently, only items that can be added to the inventory are bags, and unfortunately it is not possible to specify items such as wooden boxes. <br>
* **loadOutSelectCD**<br>
Specify the loot composition. Please also check "_loadOut" for details<br>
[ here -> ](https://github.com/pkszZomboid/pkszTH/wiki/3_EN_File_Detail#xxx_loadouttxt)
* **cordListSelectCD**<br>
Sets the coordinate group that will cause this event to occur. <br>
You can set multiple groups separated by commas<br>
[ here -> ](https://github.com/pkszZomboid/pkszTH/wiki/3_EN_File_Detail#xxx_cordinatestxt)
* **leaderOutfit**<br>
Set the outfit of the leader zombie at the coordinate point. (Leader zombie is usually sleeping)<br>
<br>
If the same eventID exists in "_event.txt" that is read later, it will be overwritten<br>
Also, if there is a vanilla event that you do not want to appear, it is a good idea to delete it from "vanilla_event.txt" or comment it out<br>

<br><br>
## [xxx]_cordinates.txt
This file sets the coordinates where the event will occur<br>
Coordinates are organized into groups<br>
Coordinates are randomly selected from the group (cordListSelectCD) specified by the event pattern<br>

> `cordListCD = food`<br>
> `13946,2245,0,1,None,Kept in the stockroom`<br>
> `13248,1698,1,1,None,Find the president's office`<br>

Write the coordinate data separated by commas as this<br>

* **cordListCD = [unique name]**<br>
Set a unique name to call this coordinate group
<br>
> X , Y , Z , radius , Outfit , hint

* **X**<br>
horizontal axis coordinate<br>
* **Y**<br>
vertical axis coordinate<br>
* **Z**<br>
Floor layer. ground is 0. 2F is 1.<br>
* **Zombies spawn radius**<br>
It's square, not circular<br>
The acceptable range is 1 to 10, beyond which you may experience issues with your gaming experience. <br>
(This does not mean that it cannot be setting.)
* **coordinate hint**<br>
Write a coordinate hint. Appears next to the marker when you open the map.

<br>
This site is useful for finding coordinates.

https://map.projectzomboid.com/

<br>
Since coordinates inside a building require precision, recommend teleporting in debug mode to check.<br>
<br>
[ Tips ] <br>
- Please note that if you set the coordinates above water or in the air, the event will not be able to be cleared until the time runs out<br>
- Increasing the zombie spawn radius near water will result in unkillable zombies spawning above water<br>
- If you spawn zombies in a small private room with a spawn radius of 1, a very dangerous event will occur (usually the door will be broken first)<br>
- <s>Currently, there is no function to exclude Safe-Houses, so we avoid houses as much as possible in vanilla coordinate data</s><br>
- Safehouses are now avoided (24/03/20)<br>

<br><br>
## [xxx]_loadOut.txt
This file sets the loot pattern<br>
They are organized into groups, and you can set two types: <br>
 those that are always included and <br>
 those that are randomly included.<br>

> `loadOutCD = WeaponMix`<br>
> `Base.Pop = 2`<br>
> `random = junkfood`<br>
> `random = Liquor`<br>
> `random = melee`<br>
> `random = melee`<br>
> `random = melee`<br>
> `random = civilVest`<br>
> `random = militalyMisc`<br>
> `random = weaponPart`<br>
> `random = ammo`<br>
> `random = boots`<br>
> `random = gloves`<br>
> `random = random`<br>
> `randomGP = MilitaryMix`<br>

* **loadOutCD** = [unique name]<br>
Set a unique loot pattern code<br>

**There are four ways to add items:**

* **[itemID] = [quantity]**<br>
The number of items specified in [Quantity] will always spawn<br>
* **random = [random group cd]**<br>
One of the random groups with matching code will spawn randomly<br>
* **random = random**<br>
One will spawn randomly from all random groups<br>
* **randomGP = [loadOutRandomGPCD]**<br>
One set will spawn at set items from a random set group with matching CDs.

Same items can be duplicated within a group<br>
--<br>
loadOutCD = boo<br>
random = melee<br>
random = melee<br>
--<br>
With a write like this, you can spawn two random melee weapons<br>
<br>
Unique items can now be set as loot<br>
Please check here for more details<br>
https://steamcommunity.com/workshop/filedetails/discussion/3164318897/7204143093508315371/<br>

<br><br>
## [xxx]_loadOutRandom.txt
This file sets the random elements of the loot<br>
One item will be selected from the items registered in the group and placed in the bag.<br>
Specify and use of there groups CD in loadOut<br>

> `--- = `<br>
> `loadOutRandomCD = civilmix`<br>
> `Base.HuntingKnife = 1`<br>
> `Base.MeatCleaver = 1`<br>
> `Base.HandAxe = 1`<br>
> `Base.PickAxe = 1`<br>
> `Base.BaseballBat = 1`<br>
> `randomGP = Revolver`<br>
> `randomGP = Pistol`<br>
> `randomGP = CivilRifle`<br>

* **loadOutRandomCD = [unique name]**<br>
Set a unique random group code<br>

There are two ways to add items.
* **[itemID] = [quantity]**<br>
Spawn [itemID] as many times as [quantity]<br>
Since it does not need to be unique, you can control the probability by setting multiple numbers<br>
By doing this, you can also variation in quantities<br>
---<br>
loadOutRandomCD = MenyMoney<br>
Base.Money = 10<br>
Base.Money = 6<br>
Base.Money = 3<br>
---<br>
* **randomGP = [loadOutRandomGPCD]**<br>
One set will spawn at set items from a random set group with matching CDs.
<br>
[ Tips ]<br>
- Cannot set a random group within a random group.<br>

<br><br>
## [xxx]_loadOutRandomGP.txt
In this file, set the items you want to spawn as a set<br>
Used with guns and corresponding magazines and ammunition<br>
It might be a good idea to title it "That cake" and set its ingredients<br>

> `loadOutRandomGPCD = MilitaryMix`<br>
> `Base.AssaultRifle = 1;Base.556Box = 2;Base.556Clip = 2`<br>
> `Base.AssaultRifle2 = 1;Base.308Box = 2;Base.M14Clip = 2`<br>
> `Base.Pistol = 1;Base.Bullets9mmBox = 2;Base.Base.9mmClip = 2`<br>
> `Base.Pistol2 = 1;Base.Bullets45Box = 2;Base.45Clip = 2`<br>

* **loadOutRandomGPCD = [unique name]**<br>
Set unique set group CD<br>
When called with randomGP = anything, one of the set items registered in the group will be selected and placed in the bag.<br>
<br>

* **[itemID] = [quantity];[itemID] = [quantity];[itemID] = [quantity];...**<br>
Sets are separated by semicolons<br>
In the example below, a set of M-16, magazine, and ammunition is set and spawned as a set.<br>
"Base.AssaultRifle = 1;Base.556Box = 2;Base.556Clip = 2"<br>

<br><br>
## [xxx]_zedOutfitGrp.txt
Set spawn of zombie outfit group<br>
The outfit types of one leader zombie and multiple zombies set in "HordeDensity" are determined<br>

> `outfitGrpCD = Mix`<br>
> `Student = 50`<br>
> `Young = 50`<br>
> `DressLong = 100`<br>
> `DressNormal = 100`<br>
> `DressShort = 100`<br>
> `Priest = 0`<br>

* **outfitGrpCD = [unique name]<br>
Set up an outfit group CD<br>
[outfitID] = [femaleChance]<br>
outfitIDPlease omit the detailed explanation.<br>
( Is there a place that explains it in detail? )<br>
This is the same as what is displayed in the pulldown when HordSpawn is selected, such as in debug mode<br>
If set to None, zombies that are present will automatically spawn in multiplayer environments.<br>
 -> A police officer is a police officer, a prison is a prisoner, etc.<br>
(In single play, if you spawn as None, you'll end up with an underwear zombie, so we force it to Mix in the MOD.)<br>
<br>
I will also omit a detailed explanation of "femaleChance". <br>
( Is there a place that explains it in detail.....? )<br>
The closer it is to 0, the more male zombies there are. The closer it gets to 100, the more female zombies there will be. <br>
If you set the number of female-only zombies to 50, only half will be cast<br>
<br>
The leader zombie is set to one Outfit from the Outfit group<br>
Other zombies will appear randomly selected from the group each time.<br>
<br>

