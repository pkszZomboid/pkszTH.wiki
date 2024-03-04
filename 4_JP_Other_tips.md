## その他のTips

### 各グループはファイル間で共有できます

vanillaで設定されている座標グループや、戦利品設定を、別のイベントパターンで流用することができます<br>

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

上記の例では、新しく作られたのは、loadOutSelectCD = madaxSpc のみで、<br>
座標や、ゾンビアウトフィットはvanillaデータを流用します<br>

<br><br>
### イベントファイルは全て揃っている必要はありません

単にアイテムだけを追加したいのであれば、vanillaのloadOutを上書きするだけで反映されます<br>
<br>
追加するファイル<br>
madax_loadOutRandom.txt<br>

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

これで、loadOutRandomCD = melee が上書きされ、Madaxの近接武器が、random = melee で指定されている箇所に出現します<br>
他のファイルを作る必要はありません<br>

### vanillaファイルを編集しても問題ありません
ただし、vanillaファイルは、すべての構成要素が揃っている必要があります。<br>
不足すると正常にイベント処理が行われなくなる可能性があります<br>
<br><br>
### vanillaファイルが存在しなくても動きます
少なくとも１つのイベントパターンにすべての構成要素が整備されており、そのパターンが先頭で呼ばれるのであれば、vanillaファイルは不要です<br>




