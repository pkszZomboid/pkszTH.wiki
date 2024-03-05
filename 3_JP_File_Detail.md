# ファイルごとの詳細な説明<br>

## 前提
全てのファイルは、-- でコメントアウトすることができます<br>
分類しやすくしたり、メモを書くのに利用してください。<br>
空行はなにが起こるかわからないので避けたほうが良いでしょう<br>
スペースはたぶん大丈夫だと思いますが…<br>

## _eventMod.txt

初期状態では、以下のように記述されています<br>

> `--`<br>
> `vanilla/vanilla`<br>
> `pkszTH/pkszTH`<br>

<br>
最初にバニラパターンを読込み、そのあとにpkszTHのパターンを読み込むように書かれています<br>
しかし、pkszTHパターンは初期状態では存在していません<br>
なんでもいいから、とりあえず編集してみたいというときは、pkszTHを使ってパターンを作ると良いでしょう。<br>

新しく追記する場合は、次のルールで１行ごとに記述します
> [modID]/[HeaderName]


#### 記述サンプル
> `--`<br>
> `vanilla/vanilla`<br>
> `pkszTH/pkszTH`<br>
> `Max/madax`<br>
> `AuthenticZBackpacks+/AuthenticZ`<br>
-- このサンプルでは、Madax Weaponと、AuthenticZを読み込むように設定してます

これでMODアイテムを追加する準備が整います<br>
<br>
[ tips ]<br>
- MODアイテムは、ModIDに対応するMODがアクティブになっていないと読み込まれないので安心してください<br>
- _eventMod.txtを削除すると、次回のZomboid起動時にvanillaイベントデータをすべて初期状態に戻すことができます<br>
- その際に、_historyファイルも削除され新しく生成されます
- _eventMod.txt削除で、vanillaデータが削除されてもMod用のイベントデータはそのまま保持されます<br>

<br><br>

## [xxx]_event.txt
このファイルでは、イベントパターンを設定します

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
ユニークなID名を記述します<br>
IDが２０種なら、１つのイベントが発生する確率は５％になります<br>
このIDが何かに紐づくことはありません。<br>
あとから読み込まれる_event.txtに同じIDが存在すれば上書きされます<br>
* **eventDescription**<br>
ポケベルに表示されるイベントタイトルを設定します<br>
文字数制限はありませんが、現実のポケベルには厳しい文字数制限があります…<br>
* **eventNote**<br>
ポケベルの３行目に表示される文字を設定します<br>
ここにも文字数制限はありませんが、表示時間が短いので瞬時に読み切れる字数を推奨します<br>
デフォルトではリスク表記をしていますが、どんなものでも良いと思います<br>
* **eventTimeout**<br>
イベントの制限時間を設定します。<br>
1がゲーム時間の10分に相当します(6なら1時間)<br>
サンドボックス設定で、倍率を調整することができます<br>
* **HordeDensity**<br>
ターゲット座標に出現するゾンビの数を設定します<br>
* **InventoryItem**<br>
戦利品を収納するコンテナアイテムを設定します。<br>
現状はバッグ系のインベントリにできるアイテムのみで、木箱などを指定することは残念ながらできません。<br>
* **loadOutSelectCD**<br>
戦利品の構成を指定します。詳しくは_loadOutも確認してください<br>
* **cordListSelectCD**<br>
このイベントを発生させる座標グループを設定します。<br>
コンマ区切りで複数のグループを設定することができます<br>
* **leaderOutfit**<br>
座標地点にいるリーダーゾンビの服装を設定します。（このゾンビは通常寝ています）<br>
<br>
あとから読み込まれる_event.txtに同じeventIDが存在すれば上書きされます<br>
また、vanillaイベントで、出したくないイベントがあるなら、vanilla_event.txtから削除するかコメントアウトすると良いでしょう<br>

<br><br>
## [xxx]_cordinates.txt
このファイルではイベントを発生させる座標を設定します<br>
座標はグループごとにまとめます<br>
座標はイベントパターンで指定されたグループ ( cordListSelectCD ) の中からランダムで選出されます<br>

> `cordListCD = food`<br>
> `13946,2245,0,1,None,Kept in the stockroom`<br>
> `13248,1698,1,1,None,Find the president's office`<br>

* **cordListCD = [ユニークな座標グループコード]**

座標データーは次のようにコンマ区切りで記述します<br>
<br>
> X , Y , Z , 半径 , Outfit , ヒント

* **X座標**<br>
横軸座標です<br>
* **Y座標**<br>
縦軸座標です<br>
* **Z座標**<br>
階層です。地面は0、2Fは1です<br>
* **ゾンビスポーン半径**<br>
円形ではなく四角形です<br>
1～10の範囲を想定しており、それ以上だとゲーム体験に問題が発生することがあります<br>
* **座標ヒント**<br>
座標のヒントを記述します。マップを開いたときにマーカーの横に表示されます<br>

<br>
座標を調べるにはこちらのサイトが便利です

https://map.projectzomboid.com/

<br>
建物内の座標は正確性が求められるため、デバッグモードでテレポートして確認することを推奨します<br>
<br>
[ 注意点 ] <br>
- 水上や空中だと時間切れまでクリアできないイベントになってしまうので注意してください<br>
- 水辺の近くでゾンビスポーン半径を広くすると、水上に倒せないゾンビがスポーンすることになります<br>
- 狭い個室に、スポーン半径１でゾンビをスポーンさせると非常に危険なイベントにまります（大抵は先にドアが壊されると思いますが）<br>
- スポーン半径が広すぎると逆に意味のないものになります<br>
- 現在はセーフハウスを除外する機能が無いのでバニラ座標データでは住宅は極力避けています<br>

<br><br>
## [xxx]_loadOut.txt
このファイルでは戦利品パターンを設定します<br>
グループごとにまとめられており、必ず含まれるものと、ランダムで含むものの２種類を設定することができます<br>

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

* **loadOutCD** = [ユニークなCD]
ユニークな戦利品パターンコードを設定します

アイテムの登録方法は以下の４種類です

* **[itemID] = 数量**<br>
数量で指定された数のアイテムが必ずスポーンします<br>
* **random = [ランダムグループCD]**<br>
CDが一致するグループの中から１つがランダムでスポーンします<br>
* **random = random**<br>
すべてのグループの構成アイテムの中から１つがランダムでスポーンします<br>
* **randomGP = [ランダムセットグループCD]**<br>
CDが一致するセットグループの中から１セットがランダムでスポーンします<br>

グループ内では同じアイテムを重複させることができます<br>
random = melee<br>
random = melee<br>
このような記述で、ランダムな近接武器を２つスポーンさせることができます<br>

<br><br>
## [xxx]_loadOutRandom.txt
このファイルでは戦利品のランダム要素を設定します<br>
グループに登録されたアイテムの中から１つが選ばれてバッグに入ります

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

* **loadOutRandomCD**<br>
ユニークなランダム戦利品グループコードを設定します<br>

アイテムの登録方法は以下の２種類です
* **[itemID] = 数量**<br>
数量で指定された数のアイテムを設定します。ユニークである必要は無いため複数設定することで確率を制御できます<br>
このようにすることで、数量にバラツキをもたせることもできます<br>
Base.Money = 10<br>
Base.Money = 6<br>
Base.Money = 3<br>
* **randomGP = [ランダムセットグループCD]**<br>
CDが一致するセットグループの中から１セットがランダムでスポーンします<br>
<br>
[ Tips ]<br>
- ランダムグループの中でランダムグループを設定することはできません<br>

<br><br>
## [xxx]_loadOutRandomGP.txt
このファイルではセットでスポーンさせたいアイテムを設定します<br>
銃と対応するマガジンと弾薬などで利用します<br>
〇〇ケーキと題して、その材料を設定するのも良いかもしれません<br>

> `loadOutRandomGPCD = MilitaryMix`<br>
> `Base.AssaultRifle = 1;Base.556Box = 2;Base.556Clip = 2`<br>
> `Base.AssaultRifle2 = 1;Base.308Box = 2;Base.M14Clip = 2`<br>
> `Base.Pistol = 1;Base.Bullets9mmBox = 2;Base.Base.9mmClip = 2`<br>
> `Base.Pistol2 = 1;Base.Bullets45Box = 2;Base.45Clip = 2`<br>

* **loadOutRandomGPCD = [ユニークなセットグループCD]**<br>
ユニークなセットグループCDを設定します<br>
グループに登録されたセットアイテムの中から１つが選ばれてバッグに入ります<br>
* **[itemID] = 数量;[itemID] = 数量;[itemID] = 数量;...**<br>
セットは、セミコロンで区切ります<br>
以下の例でM-16とマガジン、弾薬のセットが設定され、セットでスポーンします<br>
Base.AssaultRifle = 1;Base.556Box = 2;Base.556Clip = 2<br>

<br><br>
## [xxx]_zedOutfitGrp.txt
スポーンさせるゾンビアウトフィットグループを設定します<br>
リーダーゾンビ１体とHordeDensityで設定した複数体のゾンビの種類が決定されます<br>

> `outfitGrpCD = Mix`
> `Student = 50`
> `Young = 50`
> `DressLong = 100`
> `DressNormal = 100`
> `DressShort = 100`
> `Priest = 0`

* **outfitGrpCD = [アウトフィットグループCD]<br>
ユニークなアウトフィットグループCDを設定します<br>
[outfitID] = [femaleChance]<br>
outfitID について、ここで詳しく解説することは避けさせてください<br>
デバッグモードなどで、HordSpawnを選択したときにプルダウンで表示されるものと同じです<br>
Noneに設定すると、マルチ環境ではその場にあったゾンビが自動でスポーンします<br>
(シングルプレイでは、Noneでスポーンさせると下着ゾンビになってしまうので、MOD内でMixに強制しています)<br>
<br>
femaleChance についても詳しい解説は省きます。<br>
0に近づけると男性ゾンビ、100に近づけると女性ゾンビの割合が多くなります<br>
女性しかいないゾンビを50にすると、指定した数の半数しかスポーンしなくなります<br>
<br>
リーダーゾンビに設定されているCDは、グループの中からどれか１種<br>
座標に設定されているCDは、HordeDensityで設定した複数体のゾンビがグループの中から毎回ランダムで選ばれて出現します<br>
<br>

