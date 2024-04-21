## platform_uidとplatform_tokenの取得方法には以下の2つがあります。
* ブラウザの開発者ツールを使う
* Chrome拡張機能のTVerRec Assistantを使う

## ブラウザの開発者ツールを使う
1. ブラウザで`https://tver.jp/`を開く
![image](https://github.com/dongaba/TVerRec/assets/83079591/d17d1d6e-317c-4087-a992-d56d22e2c004)

2. `F12`キーを押して開発者ツールを開く
すると以下のようなウィンドウが開きます。(ブラウザの画面が分割されてそこに表示されることもあります)
![image](https://github.com/dongaba/TVerRec/assets/83079591/00291faa-3d82-4f15-bb3e-515b6b936e59)

3. `ネットワークタブ`を開く
![image](https://github.com/dongaba/TVerRec/assets/83079591/daabd565-aa4f-42a6-9a9e-c2dab549c86a)

4. フィルタに`platform_`と入力し、`Fetch/XHR`を選択する
![image](https://github.com/dongaba/TVerRec/assets/83079591/d7d613a3-9913-4569-b4cc-32bc0c749d20)

5. ブラザでTVerのページを再読み込みする
すると開発者ツールにいくつかの通信が表示されます
![image](https://github.com/dongaba/TVerRec/assets/83079591/97af50cb-c9ca-4e34-b760-173a0ecf71dd)

6. 表示された通信のうちの任意の1つをクリックする
![image](https://github.com/dongaba/TVerRec/assets/83079591/4c8c946e-583e-4949-a291-2470b1b6cc24)

7. ペイロードタブを開く
すると`クエリ文字列パラメータ`の箇所にplatform_uidとplatform_tokenが表示されます。
![image](https://github.com/dongaba/TVerRec/assets/83079591/25537d66-07af-4d74-9b79-6c08135b7581)







## Chrome拡張機能のTVerRec Assistantを使う