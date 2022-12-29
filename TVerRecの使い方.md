## Windows での実行方法

### 一括ダウンロード(全自動)

以下の手順でバッチファイルを実行してください。

1. TVerRec をダウロードして任意のディレクトリで解凍してください。

   * または、`git clone`してください。ただし、リリース版ではないため不具合が含まれている可能性があります。

2. [環境設定方法](#環境設定方法)、[ダウンロード対象番組の設定方法](#ダウンロード対象番組の設定方法)、[ダウンロード対象外の番組の設定方法](#ダウンロード対象外の番組の設定方法)を参照して環境設定、ダウンロード設定を行ってください。

3. Windows 環境では `win/start_tverrec.bat`を実行してください。

   * 処理が完了しても 60 分ごとに永遠にループして稼働し続けます。
   * 上記で PowerShell が起動しない場合は、PowerShell の実行ポリシーの RemoteSigned などに変更する必要があるかもしれません。
     ([参考](https://docs.microsoft.com/ja-jp/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.2))
   * Linux や MacOS も基本的に同じ使い方ですが、以下の章を参照してください。

4. TVerRec を `win/start_tverrec.bat`で起動した場合は、`win/stop_tverrec.bat`で TVerRec を停止できます。

   * 関連するダウンロード処理もすべて強制停止されるので注意してください。
   * ダウンロードを止めたくない場合は、tverec のウィンドウを閉じるボタンで閉じてください。(Linux や MacOS では、Ctrl + C でプロセスを止めてください)

### 一括ダウンロード(手動)

一括ダウンロードモードで実行している各ツールを個別に起動するために、`win/a.download_video.bat` / `win/b.delete_trash.bat` / `win/c.validate_video.bat` / `win/d.move_video.bat`を使うこともできます。
(全自動モードで実行する`win/start_tverrec.bat`はこれらを自動的に、且つ無限に実行します)
以下の手順でバッチファイルを実行してください。

* `win/a.download_video.bat`は番組のダウンロードのみ実行します
* `win/b.delete_trash.bat`はダウンロード対象外番組やダウンロード中断時のゴミファイルの削除のみ実行します
* `win/c.validate_video.bat`はダウンロードした番組の検証のみ実行します
* `win/d.move_video.bat`は番組の保存先への移動のみ行います

### 個別ダウンロード

番組を 1 本ずつダウンロードしたい場合は`win/z.download_single_video.bat`を実行し、番組の URL を 1 本ずつ指定してください。

* `win/b.validate.bat`を実行するとダウンロードできていないファイルがある場合(正確にはダウンロードしたファイルが破損している場合)に、ダウンロード履歴を削除するので、再度ダウンロードできるようになります。
* `win/b.delete_video.sh`を実行するとダウンロードが中断してしまった際のゴミファイルなどの掃除ができるので、定期的に実行するとディスク容量を節約できます。
* `win/d.move_video.sh`を実行すると、番組を最終保存先に移動することも可能です。

## Linux/Mac での実行方法

`ffmpeg`と`youtube-dl`を`bin`ディレクトリに配置するか、パスが通っている状態にしてください。
実行権限の付与を忘れずに行いましょう。

* Path が通っている状態になっていれば`conf/system_setting.ps1`にパスを記載する必要はありません。
* `conf/system_setting.ps1`にパスを記載する際は、**相対パス指定で**`ffmpeg`と`youtube-dl`のパスを記述してください。
* 上記の Windows 用の説明の`win/*.bat`は`unix/*.sh`に読み替えて実行してください。
