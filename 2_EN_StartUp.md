**This page explains how to customize your event**<br>
<br>
Treasure Hunt Event<br>
https://steamcommunity.com/sharedfiles/filedetails/?id=3164318897 (steamworkshop)<br>
<br>
Project Zomboid<br>
https://store.steampowered.com/app/108600/Project_Zomboid/ (steam store)<br>
<br>
do you have any questions? feel free to ask.<br>
https://discord.gg/UxrHPCmM4V (discord)<br>
<br><br>

## Event file location

Event files are located in the USER folder<br>
ex.) C:\Users\USER\Zomboid\Lua<br>
<br>
It is a folder with the word pkszTH.<br>
The characters(No.) after pkszTH vary depending on the version of the configuration file, but at the time of writing the folder name is<br>
<br>
pkszTHv202403<br>
<br>
When opened it will look like this<br>
![](http://www.fmfc.jp/zomboid/pkszTH/folder.png)
<br>
This file will not be installed unless you enable the Treasure Hunt event MOD and visit Knox once.<br>
If it is not displayed, start Zomboid and start the game (just log out now OK)<br>
<br>
### Files
** Common file **
* **_eventMod.txt**<br>
Configure settings related to the event group to be read.<br>
The event pattern file for MOD will also be loaded by setting here.<br>
[-> detail](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#_eventmodtxt)

* **_history.txt**<br>
The history of events that occur will be recorded<br>
It can be used when you want to collect statistics for server management.<br>
This file is not automatically deleted, so you must delete it yourself if necessary<br>
* **_log.txt**<br>
Detailed logs of events are recorded<br>
All messages are logged, from normal operations to warnings when errors occur.<br>
If you have problems editing events, please check this file<br>
If you enable "LOG output to console" in the sandbox settings, the same will be recorded in the console.<br>
This file will be initialized when you restart Zomboid, so make sure to back it up if needed<br>

**Event pattern files**<br>
* **[ModHeaderName]_event.txt** ( = vanilla_event.txt )<br>
Set event pattern<br>
[-> detail](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#xxx_eventtxt)
* **[ModHeaderName]_cordinates.txt** ( = vanilla_cordinates.txt )<br>
Define the coordinates that will put the event<br>
Enter the "X coordinate, Y coordinate, Z coordinate, zombie spawn radius, and coordinate hint" separated by commas<br>
[-> detail](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#xxx_cordinatestxt)
* **[ModHeaderName]_loadOut.txt** ( = vanilla_loadOut.txt )<br>
Set the loot configuration<br>
There are two types of loot: those that are always included and those that are randomly included.<br>
[-> detail](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#xxx_loadouttxt)
* **[ModHeaderName]_loadOutRandom.txt** ( = vanilla_loadOutRandom.txt )<br>
Set random items included in the loot<br>
You can set up groups such as food, melee weapons, medical supplies, etc.<br>
[-> detail](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#xxx_loadoutrandomtxt)
* **[ModHeaderName]_loadOutRandomGP.txt** ( = vanilla_loadOutRandomGP.txt )<br>
Setup the items you want to spawn as a set products the random items included in the loot.<br>
For example, if you want to spawn a set of M-16 rifle, M16 magazine, and 5.56mm ammunition, set it here<br>
[-> detail](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#xxx_loadoutrandomgptxt)
* **[ModHeaderName]_zedOutfitGrp.txt** ( = vanilla_zedOutfitGrp.txt )<br>
Set the configuration of zombies that appear at treasure hunt coordinates<br>
[-> detail](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#xxx_zedoutfitgrptxt)

<br>
In the event pattern file, write the header name written in "_eventMod.txt" at the beginning<br>
vanilla is "vanilla_event.txt"<br>
For pkszTH "pkszTH_event.txt"<br>
<br>
For example, if you want to add Madax's Melee Weapons, do this<br>
![](http://www.fmfc.jp/zomboid/pkszTH/folderEx.png)

Madax Weapon -> https://steamcommunity.com/sharedfiles/filedetails/?id=2492565135
