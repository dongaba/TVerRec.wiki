![Logo](https://raw.githubusercontent.com/dongaba/TVerRec/master/resources/img/TVerRec-Logo.png)

TVerRecは、テレビ番組配信サイトTVerの番組をダウンロード保存するためのダウンローダー、ダウンロード支援ツールです。
番組のジャンルや出演タレント、番組名などを指定して一括ダウンロードする支援をします。
CMは入っていないため気に入った番組を配信終了後も残しておくことができます。
1 回起動すれば新しい番組が配信される度にダウンロードされます。

- **TVerRecはWindows PowerShellをサポートしません。PowerShell Coreでご利用ください。**
- TVerRecはPowerShell CoreをインストールしたWindows/Mac/Linuxで動作します。

## Windows GUI 版の動作イメージ

![GUIMain](https://github.com/user-attachments/assets/35d6e486-094a-4e7d-84fb-e8cdf88fbeb0)
![GUISetting](https://github.com/user-attachments/assets/1e53fcd8-55db-4429-9064-66cb4facbe30)

## Windows CUI 版の動作イメージ

![CUI](https://github.com/user-attachments/assets/728d618b-43ab-43fb-a4df-02108ca2e4fd)

## 主な機能

各機能の詳細は[主な機能](https://github.com/dongaba/TVerRec/wiki/%E4%B8%BB%E3%81%AA%E6%A9%9F%E8%83%BD)を参照してください。

1. 番組の**ジャンル**や**出演タレント**、**番組名**などの**キーワード指定**して**一括ダウンロード**します。
2. TVerの**マイページに登録した番組、特集など**からの一括ダウンロード
3. TVerの**全録**が可能です。
4. TVerの**番組サムネイルをダウンロードファイルに埋め込み**ます。
5. 字幕データが TVerにある場合は、**字幕情報もダウンロードファイルに埋め込み**ます。
6. 並列ダウンロードによる**高速ダウンロード**が可能です。(当方環境では 1Gbps の回線で 1Gbps でダウンロード可能)
7. もちろん**番組を 1 本ずつ指定したダウンロード**も可能です。
8. また、ダウンロードした**番組が破損していないかの検証**も行います。
9. ダウンロードされたファイルは、最終移動先に**自動的に整理**可能です。
10. 動作に必要な youtube-dl や ffmpeg などの必要コンポーネントは**自動的に最新版がダウンロード**されます。
11. トースト通知により動作状況を通知します。
12. TVerRecの安定版が更新されるとアップデートが通知されます。
13. Windows環境のみGUIも利用可能です。
14. 曜日時間帯別にダウンロードの実行可否を指定可能です。
15. Geo IPチェック回避としてProxyサーバを指定可能です。ProxyはGeo IPチェックの回避のみ使用されます。
