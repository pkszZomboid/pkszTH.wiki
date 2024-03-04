## Other tips

### Each group can share between files

Coordinate groups and loot settings set in vanilla can be used in another event pattern<br>

> `-- New event`<br>
> `eventID = Madax`<br>
> `eventDescription = Close Quarters Madax`<br>
> `eventNote = Risk : 3 hour time limit`<br>
> `eventType = nomal`<br>
> `eventTimeout = 18`<br>
> `HordeDensity = 26`<br>
> `InventoryItem = Base.Bag_GolfBag`<br>
> `loadOutSelectCD = madaxSpc`<br>
> `cordListSelectCD = common,civilWeapon`<br>
> `leaderOutfit = rogue`<br>

The above is a newly established event, but the coordinates and zombie outfit use vanilla event data.

<br><br>
### You do not need to have all event files available when adding them.

If you just want to add items, just overwrite vanilla's loadOut and it will be reflected<br>
<br>
File to add : madax_loadOutRandom.txt<br>
> `-- vanilla overwrite`<br>
> `loadOutRandomCD = melee`<br>
> `Base.Nightstick = 1`<br>
> `Base.MeatCleaver = 1`<br>
> `Base.HandAxe = 1`<br>
> `Base.Machete = 1`<br>
> `Base.Chainsaw = 1`<br>
> `Base.Katana = 1`<br>
> `Base.BaseballBat = 1`<br>
> `Base.Axe = 1`<br>
> `Base.WoodAxe = 1`<br>
> `Base.Sledgehammer = 1`<br>
> `MWPWeapons.muelahuntingknife = 1`<br>
> `MWPWeapons.cgcombattanto = 1`<br>
> `MWPWeapons.yangjangcolumbiabayonet = 1`<br>
> `MWPWeapons.assaultvknife = 1`<br>
> `MWPWeapons.khkcombatknife = 1`<br>
> `MWPWeapons.fatmaxbrickhammer = 1`<br>
> `MWPWeapons.oxnailhammer = 1`<br>
> `MWPWeapons.kabar1245tanto = 1`<br>
> `MWPWeapons.aitormonterobowieknife = 1`<br>
> `MWPWeapons.arliabutterflyknife = 1`<br>
> `MWPWeapons.reapertacsickle = 1`<br>
> `MWPWeapons.rexlerkunai = 1`<br>
> `MWPWeapons.britishp1856pioneers = 1`<br>
> `MWPWeapons.ontariookc10bayonet = 1`<br>
> `MWPWeapons.sogf19nelite = 1`<br>
> `MWPWeapons.m48tacticalwarhammer = 1`<br>
> `MWPWeapons.russianakmbayonet = 1`<br>
> `MWPWeapons.blitalianstiletto = 1`<br>
> `MWPWeapons.dmmiceaxe = 1`<br>

Overrides "loadOutRandomCD=melee".
Madax's melee weapon will now spawn in all events requested with "random=melee"<br>
No need to create other files<br>


### It's okay to edit vanilla files
However, the vanilla file must have all its components. <br>
If it is insufficient, event processing may not be performed normally<br>
<br><br>
### But it works even if the vanilla file doesn't exist
If at least one event pattern has all the components in place and that pattern is called first, no vanilla file is needed<br>



