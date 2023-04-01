**GIT語彙 **

コミット　― Commit　―　ロカルに情報を保存すること。 

プシュ 　―　Push 　　―　サーバーにロカルである情報をアップする 

フェッチ　―　Fetch　　―　ロカルとサーバーの情報が同じか確認する 

プル　　―　Pull　　―　　サーバーからロカルに情報をダウンロードする 

 

 

GITの使い方（SourceTree） 

**1.Issueを選んで、新しいブランチを作る。** 

　a. 「Create a branch」　を選ぶ。 
![image](https://user-images.githubusercontent.com/95622701/176483596-76118be6-fafe-4723-afa5-75b131ec63ff.png)

 

 

  b. ブランチを名付けて、「Create Branch」　を押す。 

![image](https://user-images.githubusercontent.com/95622701/176483739-5d9e826d-7bcf-467b-9923-28d5187a1314.png)

　 

 

 

 

 

 

c. 今から管理ツールによって作業が異なる可能性があります 

　　Remotesの中で、作ったブランチを選んだ状態で右クリックして、 

　　Checkout origin/「ブランチ名」　を押す。 

 
![image](https://user-images.githubusercontent.com/95622701/176483812-6046ae9b-8ae3-41b8-a08a-de71ddf5bcdc.png)


そうしたら、新しいロカルブランチを作れます。今から作業はそのブランチで行います 

![image](https://user-images.githubusercontent.com/95622701/176483892-d3ece133-5d79-4419-8a6d-3fda8d6af583.png)


 

**2.新しいブランチをチェックアウトする**。 
![image](https://user-images.githubusercontent.com/95622701/176483954-1680c4b9-40a7-4453-8e9e-445fa89bf7c2.png)

 

 

**3.作業を分けて、だんだんコミットする。 **
![image](https://user-images.githubusercontent.com/95622701/176484212-163f7def-be3f-4938-abac-dcb469811402.png)

 

 

 

 

 

 

 

ブランチでの作業が終わったときにFetchしてから情報をPushする。 

必ずPush先とロカルブランチは揃えているかどうか確認する！ 
![image](https://user-images.githubusercontent.com/95622701/176484257-4d8709d6-8605-48b3-a1ee-389279262184.png)

 

**4.プルリクエストの作り方 **

ネットでプロジェクトを開く。そこではこのような画面が出ると思います。 
![image](https://user-images.githubusercontent.com/95622701/176484306-36740cc7-34df-46c5-8348-612cd1140937.png)

 

自分のブランチのところで「Compare＆pull request」を押す。 

※自分のブランチをGitにPushする場合、プルリクが0件のみPushをOKとする。

次の画面ではリクエスト名とコメントを書いて、「Create pull request」を押す。 
![image](https://user-images.githubusercontent.com/95622701/176484509-22264a35-4644-4390-b463-0a69dca0f36f.png)

 

この画面に移動したら、終わり: 
![image](https://user-images.githubusercontent.com/95622701/176484606-830eac9f-0096-4a96-a45a-e8050bef95a5.png)

　 

 



























今からリーダーはコードを 
確認します。 

**※ローカルルール **


・マスターブランチでの作業はNG 

・ブランチのマージはすべてリーダーが行う 

・SourceTree、コマンドプロンプト等は個人で選択してください。 

・issueは立てた人がクローズする 

・issueのTagが”TODO”ならゲーム開発、”検証”なら検証し、Wikiに上げる

・自分の作業したisuueが終了した際、assignmentを作業者→リーダーに変更
