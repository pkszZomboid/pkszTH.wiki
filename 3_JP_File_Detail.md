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

<br>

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
- _eventMod.txtを削除すると、次回のZomboid起動時に、vanillaイベントパターンをすべて初期状態に戻すことができます<br>
- その際に、_historyファイルも削除され新しく生成されます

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














