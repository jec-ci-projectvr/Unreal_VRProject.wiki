## Oculus Air Link
Oculus Air Link を使ってワイヤレスでゲームを遊ぶことができます。今回UnrealEngine5のデバッグをワイヤレスで試してみましょう。
1. とりあえず、SteamVRが動いていないかどうか確認してください。UE5はOculusのアプリを使っているために、同時にSteamVRとOculusのアプリが動くと処理が非常に低くなるので注意してください。
2. OculusQuestをAirLinkを使って、パソコンに接続してください。
3. 今開発しているプロジェクトを開いてください。問題が無ければ、VRPreviewを選べます。

![image](https://user-images.githubusercontent.com/94443037/177452349-8863baf4-88ea-4baa-806e-93ff5a457fd7.png)

注意：最初のデバッグをする時に、処理が低い可能性が高いです。ちょっと待ったら問題がなくなります。

### 繋げられないとき
* Questはデヴェロッパーモードに入っているかどうか確認してください。
* もしくはSteamVRは自動的についている場合、このツールを使って強引にOculusにOpenXRを変えられます。

https://github.com/maluoi/openxr-explorer/releases

![image](https://user-images.githubusercontent.com/94443037/177453680-f8d43db1-1b09-4ed8-81c8-3ba86e385ae7.png)

* 必ずQuestでパソコンに接続してから、Unrealを開いてください。