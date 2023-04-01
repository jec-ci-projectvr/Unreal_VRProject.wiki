## OSC
OpenSound Control（OSC）とは、電子楽器（特にシンセサイザー）やコンピュータなどの機器において音楽演奏データをネットワーク経由でリアルタイムに共有するための通信プロトコルである。
## 作り方
1．とりあえずOSCプラグインをインストールする必要があります。
 
![image](https://user-images.githubusercontent.com/94443037/177439116-4d01c1a6-98fe-460d-b4d1-cc27944b41ff.png)

2. OSCサーバーを立てます。

![image](https://user-images.githubusercontent.com/94443037/177439146-8e3e360e-50e0-4d96-93e2-6ff36564c6f6.png)

*CreateOSCServer*と*SET*は**OSCサーバー**の初期化です。

*UnbindAllEventsFromOSCBundleReceived*はサーバーを作ったときに、サーバーには保存された情報を破棄します。

*BindEventToOSCMessageReceived*は**全ての入力をイベントとして扱っています**。そのためにサーバーがもらっているイベントを*CreateEvent*で作成する必要があります。

3.入力イベントの作成

![image](https://user-images.githubusercontent.com/94443037/177439909-769699ec-305c-4043-92f2-7613e9e2b7c3.png)

*OSCMessageReceived*で入力をもらって*GetOSCAddressとConvertOSCAddressToString*でボタンの名前が出力できます。

## テスト
テストをスマホで行うことができます。そのためにOSCControllerというアプリケーションが必要です。
Androidの場合、このアプリはお勧めです。
![image](https://user-images.githubusercontent.com/94443037/177441732-03b8f32e-58b4-402f-b81d-4cea6d3a707b.png)

Appleの場合、実際に使ったことがありませんが、このアプリを試してみてください。

![image](https://user-images.githubusercontent.com/94443037/177441986-3dafd98e-fb50-4bcd-8b07-1d2c9c98dda5.png)

このアプリに入ったら、設定で接続するパソコンのロカルIPとポートを入れます。

例：![image](https://user-images.githubusercontent.com/94443037/177442891-96c13bca-7b7b-467b-a5c9-f055b7bfcef4.png)

ロカルIPAddressの見つけ方：

![image](https://user-images.githubusercontent.com/94443037/177444155-6b5f95fe-ebb3-416b-9500-928b1a17e2b9.png)

ポートはサーバーを初期化したときに、ブループリントで書いてあります。

その後にサーバーに接続して、パソコンでゲームに入って見てください。
アプリでボタンを押すときに左上にはメッセージが出るようです。

![image](https://user-images.githubusercontent.com/94443037/177445739-4943d93f-ecf0-4b53-92df-24a70f09661e.png)

### メッセージがでない場合
* ロカルIPとポートが正しいかどうか確認してください。
* ブループリントはシーンで配置してあるかどうか。
* ブループリントは正しく作ってあるかどうか。
## 外部サイト
「英語」OSCの作り方と使い方
_https://www.youtube.com/watch?v=9CkKPCBys44_

「日本語」ロカルIP
_http://raining.bear-life.com/windows/windows%E3%81%A7%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%ABip%E3%82%A2%E3%83%89%E3%83%AC%E3%82%B9%E3%81%AE%E7%A2%BA%E8%AA%8D%E6%96%B9%E6%B3%95_




