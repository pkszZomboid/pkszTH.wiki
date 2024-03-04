**このページではイベントのカスタマイズ方法について説明しています**<br>
<br>
Modの公開ページはこちら<br>
https://steamcommunity.com/sharedfiles/filedetails/?id=3164318897 (steamworkshop)<br>
<br>
Project Zomboidはこちら<br>
https://store.steampowered.com/app/108600/Project_Zomboid/ (steam store)<br>
<br>
質問は、Discordまで(お気軽にどうぞ)<br>
https://discord.gg/UxrHPCmM4V (discord)<br>
<br><br>

## イベントファイル保存場所

イベントファイルはUSERフォルダに存在しています<br>
例) C:\Users\USER\Zomboid\Lua<br>
<br>
この中に、pkszTHと文字があるフォルダです<br>
pkszTH以降の文字は、設定ファイルのバージョンによって異なりますが、これを書いている時点でのフォルダー名は<br>
<br>
pkszTHv202403<br>
<br>
開くと次のようになっていると思います<br>
![](http://www.fmfc.jp/zomboid/pkszTH/folder.png)
<br>
このファイルは、トレジャーハントイベントMODを有効化し、１度ノックスに訪れないと設置されません。<br>
表示されいない場合は、Zomboidを起動しゲームをスタートさせてください ( すぐログアウトでOK )<br>
<br>
### ファイル構成
**共通ファイル**
* **_eventMod.txt**<br>
読み込むイベントグループに関する設定をします<br>
MOD用のイベントパターンファイルもここで設定することで読み込まれるようになります<br>
[-> _eventMod.txt](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#xxx_zedoutfitgrptxt)

* **_history.txt**<br>
発生したイベント履歴が記録されます<br>
サーバ管理する上で統計を取りたいときなどに利用できます<br>
このファイルは自動で削除されないため、必要に応じて自分で削除する必要があります<br>
* **_log.txt**<br>
イベントの詳細なログが記録されます<br>
正常な稼働の記録から、エラーが起きたときの警告まで、あらゆるメッセージが記録されます<br>
イベント編集に際して問題が発生した場合は、このファイルを確認してください<br>
サンドボックス設定の、"LOG output to console" を有効にすると、consoleにも同じものが記録されます<br>
このファイルは、Zomboidを再起動すると初期化されるため、必要な場合はバックアップを取ってください<br>

**イベントパターンファイル**<br>
* **[ModHeaderName]_event.txt** ( = vanilla_event.txt )<br>
イベントパターンを設定します<br>
[-> 詳しく](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#xxx_eventtxt)
* **[ModHeaderName]_cordinates.txt** ( = vanilla_cordinates.txt )<br>
イベントを発生させる座標を設定します<br>
X座標、Y座標、Z座標、ゾンビスポーン半径、座標ヒント をコンマ区切りで記述していきます<br>
[-> 詳しく](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#xxx_cordinatestxt)
* **[ModHeaderName]_loadOut.txt** ( = vanilla_loadOut.txt )<br>
戦利品の構成を設定します<br>
戦利品には必ず含まれるものと、ランダムで含むものの２種類があります<br>
[-> 詳しく](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#xxx_loadouttxt)
* **[ModHeaderName]_loadOutRandom.txt** ( = vanilla_loadOutRandom.txt )<br>
戦利品に含まれるランダムなアイテムを設定します<br>
食品や、近接武器、医療品など、グループに分けて設定できます<br>
[-> 詳しく](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#xxx_loadoutrandomtxt)
* **[ModHeaderName]_loadOutRandomGP.txt** ( = vanilla_loadOutRandomGP.txt )<br>
戦利品に含まれるランダムアイテムにおいて、セットでスポーンさせたいアイテムを登録します<br>
例えば、M-16ライフル、M16マガジン、5.56mm弾薬をセットでスポーンさせたいときはここで設定します<br>
[-> 詳しく](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#xxx_loadoutrandomgptxt)
* **[ModHeaderName]_zedOutfitGrp.txt** ( = vanilla_zedOutfitGrp.txt )<br>
トレジャー座標に出現するゾンビの構成を設定します<br>
[-> 詳しく](https://github.com/pkszZomboid/pkszTH/wiki/3_JP_File_Detail#xxx_zedoutfitgrptxt)

<br>
イベントパターンファイルには、_eventMod.txtに記述した、ヘッダーネームを先頭に記述します<br>
vanillaは、vanilla_event.txt<br>
pkszTHであれば plszTH__event.txt<br>
という記述になります<br>
<br>
たとえば、Madax's Melee Weapons
を追加するのであれば、このように…<br>

![](http://www.fmfc.jp/zomboid/pkszTH/folderEx.png)

Madax Weapon -> https://steamcommunity.com/sharedfiles/filedetails/?id=2492565135












