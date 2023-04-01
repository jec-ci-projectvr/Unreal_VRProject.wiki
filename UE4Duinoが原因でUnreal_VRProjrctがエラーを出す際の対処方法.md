**最新データをダウンロードした際に起こるエラーの対処方法**

**・エラーウィンドウ**


![image](https://user-images.githubusercontent.com/95622701/187180333-32ff0348-1e58-4a92-a3f3-25f1202b853b.png)

![image](https://user-images.githubusercontent.com/95622701/187180402-ca3e81e7-117e-4433-a10c-836ba9102e79.png)

↑UEProjectを開く際に、上記のエラーが表示されると開発出来ないので、その対処を下記を参考に解決してください。


**解決方法**

１．VisualStudioのオプションインストール

![image](https://user-images.githubusercontent.com/95622701/187181435-5ca6885a-1d87-4da5-9263-e5fef35c04ba.png)

黄色枠で囲ってある部分にチェックを入れてインストールをする。

２．EPICGameLancherからエンジンのオプション設定を変更
![image](https://user-images.githubusercontent.com/95622701/187183231-7e9e6b36-3db6-4741-ad2f-cff20df0c17d.png)

UnrealEngine＞ライブラリ＞自分の使っているエンジン＞起動ボタンの右にある「▽ボタン」を押し、オプションを押す。

３．オプション「デバッグに必要なエディタシンボル」にチェックを入れ、アップデートを行う。

![image](https://user-images.githubusercontent.com/95622701/187185866-f434673c-fcfd-4b3a-8abb-2849e04f4182.png)

４.完成