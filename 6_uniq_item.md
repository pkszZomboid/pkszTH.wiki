# About "Unique item generator"<br>

## How to make unique items appear
To make a unique item added, in the _loadout.text item, prepend the following words<br>
<br>
epic/<br>
<br>
Please note that you can only append "epic/" to the loadOut.txt file<br>
<br>
Make it unique using any of the following methods<br>
<br>
epic/Base.HuntingKnife = 1<br>
epic/random = fashion<br>
epic/random = random<br>
epic/randomGP = CivilRifle<br>
<br>
If a randomly selected item cannot be made unique, it will be ignored. <br>
<br>
## Edit name pattern
### nameList.txt
Name pattern can be edited<br>
A word list will be generated and saved in the USER folder<br>
 -> C:\Users\USER\Zomboid\Lua\pkszEpic\nameList.txt<br>
<br>
You can customize the name combinations by editing the list.<br>
If you delete this file, it will be automatically regenerated on next startup.<br>
You can also use dedicated lists for specific items.<br>
For this, please refer to [item:Base.Katana] in nameList.txt<br>
<br>

### _history.txt file
A log of unique items generated will be written here<br>
You can check the generation progress in this file<br>
I think it can also be used in linkage with web apps and Discord.<br>
<br>
## Admin Try Epic Tool
![image](https://github.com/pkszZomboid/pkszTH/assets/161173594/76c21b8e-9dd8-49bd-b14f-274f90ca3efc)
<br>
This feature is available by logging in as an administrator or by starting in debug mode.<br>
First, check "Administrator converts to epic" in the sandbox options.<br>
<br>
### Try EPIC
![image](https://github.com/pkszZomboid/pkszTH/assets/161173594/35a5166e-dadb-465c-b6eb-6fc456f490a5)
<br>
Select "Try EPIC" for unique items<br>
Items that cannot be unique will be automatically ignored<br>
<br>
This feature allows you to uniqueize the same item as many times as you like.<br>
Ability values are stacked instead of overwritten.<br>
<br>
### SandboxVars Reload
Reload sandbox configuration.<br>
No need to restart with multi-server<br>
You can instantly see your adjustments for sandbox options<br>
<br>
## Sandbox-Option
Unique item performance is randomly determined between SpecUm Min and Max<br>
<br>
- weapon<br>
 MaxRange<br>
 MaxDamage<br>
 (gun only)<br>
 Aiming Time<br>
 RecoilDelay<br><br>
- bag<br>
 Capacity<br>
 Weight Reduction<br><br>
- clothes<br>
 only the name changes<br>
<br>
It is possible that the weight reduction will be 100% for MOD bags etc.<br>
If the original performance of the bag is too good, it would be better not to make it Epic.<br>
<br>

## Other notes<br>
- Hints that appear in sessions where collect unique items will disappear when log out<br>
- Even if the hint is not displayed, the item's performance will be saved and continue.<br>
- This only changes the existing parameters, so no matter how many unique items there are, I think it will have little impact on the server.<br>
<br><br>

