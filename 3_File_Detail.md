# ファイルごとの詳細な説明<br>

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


### 記述サンプル
--
> `vanilla/vanilla`<br>
> `pkszTH/pkszTH`<br>
> `Max/madax`<br>
> `AuthenticZBackpacks+/AuthenticZ`<br>
-- このサンプルでは、Madax Weaponと、AuthenticZを読み込むように設定してます

これでMODアイテムを追加する準備が整います<br>
MODアイテムは、ModIDに対応するMODがアクティブになっていないと読み込まれないので安心してください<br>












