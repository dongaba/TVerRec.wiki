platform_uid、platform_token、member_sidの取得方法には以下の2つがあります。

* ブラウザの開発者ツールを使う
* Chrome拡張機能のTVerRec Assistantを使う

***

**Version 3.2.3からTVerIDにログインした状態でもマイページに登録した番組が取得できるようになりました。**

**以前のバージョンのTVerRec Assistantをご利用の方は、TVerRec Assistantを更新してください。**

**TVerIDを使用せず、匿名でTVerを使用する場合には、member_sidの情報は取得不要です。platform_uid、platform_tokenの値だけ取得してください。**

**TVerIDを使用する場合には、platform_uid、platform_tokenの情報は取得不要です。member_sidの値だけ取得してください。**

***

## ブラウザの開発者ツールを使う

1. ブラウザで`https://tver.jp/`を開く
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/d17d1d6e-317c-4087-a992-d56d22e2c004)

2. `F12`キーを押して開発者ツールを開く

    すると以下のようなウィンドウが開きます。(ブラウザの画面が分割されてそこに表示されることもあります)
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/9e61093d-859b-4eb0-a57c-709a2f8db0bb)

3. `ネットワーク`タブを開く

    ![image](https://github.com/dongaba/TVerRec/assets/83079591/daabd565-aa4f-42a6-9a9e-c2dab549c86a)

4. フィルタに`platform_`(member_sid取得時は`member_`)と入力し、`Fetch/XHR`を選択する

    ![image](https://github.com/dongaba/TVerRec/assets/83079591/d7d613a3-9913-4569-b4cc-32bc0c749d20)

5. ブラザでTVerのページを再読み込みする

    すると開発者ツールにいくつかの通信が表示されます
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/9f9752a3-ac80-4d95-b63e-2c5d98e505fc)

6. 表示された通信のうちの任意の1つをクリックする

    ![image](https://github.com/dongaba/TVerRec/assets/83079591/4c8c946e-583e-4949-a291-2470b1b6cc24)

7. `ペイロード`タブを開く

    すると`クエリ文字列パラメータ`の箇所にplatform_uidとplatform_token(member_sid取得時は`member_sid`)が表示されます。
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/25537d66-07af-4d74-9b79-6c08135b7581)

## Chrome拡張機能のTVerRec Assistantを使う

1. Google Chromeを開き、右上の三点リーダをクリック

    ![image](https://github.com/dongaba/TVerRec/assets/83079591/3ebe1c31-970a-437e-bd8b-178ef014a7c8)

2. `拡張機能`→`拡張機能を管理`を開く

    ![image](https://github.com/dongaba/TVerRec/assets/83079591/fd3ddebe-da03-4697-be46-24cbc430df2e)

3. `デベロッパーモード`をオンにする

    ![image](https://github.com/dongaba/TVerRec/assets/83079591/63046654-526b-491a-9ce1-d76843cfe3f0)

4. `パッケージ化されていない拡張機能を読み込む`をクリックする

    ファイル選択ダイアログが開くので、TVerRecフォルダ配下の`resources`→`crx`と辿り、`TVerRecAssistant`を選択する
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/a0438a43-dac9-41e0-8388-e534ee49ab1f)
    するとTVerRec Assistantが読み込まれます。

5. TVerRec Assistantをピン留めする

    ![image](https://github.com/dongaba/TVerRec/assets/83079591/ecdcdced-fb01-4ca5-9a58-ce7fbe03dc62)

6. ツールバーに追加されたTVerRec Assistantのアイコンをクリックし、ポップアップを表示する

    ![image](https://github.com/dongaba/TVerRec/assets/83079591/dc94e027-d6af-4cc9-a4ad-b604fc541fda)

7. `Refresh`ボタンをクリックする

    すると新規タブにTVerが自動的に開かれます。
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/6253d489-efe1-4966-80a2-c658e23614d2)

8. 以下のような画面が表示された場合は、`更新する`ボタンをクリックします。

    TVerRec Assistantは自動的に`更新する`ボタンをクリックするように作られていますが、うまくクリックできない場合があります。
    (自動クリックがうまく行った場合は以下の画面が一瞬表示されその後TVerのページが再読込されます。)
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/25029f40-557f-4d73-82fa-5e5c5c2e4ee2)

9. 再度ツールバーのTVerRec Assistantのアイコンをクリックすると、ポップアップにplatform_uid、platform_token、member_sidが表示されます。

    **TVerIDにログインしていない状態ではmember_sidは取得できません。**

    ![image](https://github.com/dongaba/TVerRec/assets/83079591/3385089b-8578-4475-a76b-1da632cd3475)
