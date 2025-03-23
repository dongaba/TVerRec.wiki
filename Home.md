![Logo](https://raw.githubusercontent.com/dongaba/TVerRec/master/resources/img/TVerRec-Logo.png)

TVerRec は、テレビ番組配信サイト TVer(ティーバー<https://tver.jp/>)の番組をダウンロード保存するためのダウンローダー、ダウンロード支援ツールです。

- TVerRec は PowerShell Core をインストールした Windows/MacOS/Linux で動作します。
- TVerRec の動作には youtube-dl(またはそのクローン)と ffmpeg が必要です。

- 動作に必要なツールは自動的にダウンロードされますが、うまくいかない場合は以下から取得してください。
  - [yt-dlp](https://github.com/yt-dlp/yt-dlp/releases)
  - [ffmpeg(公式)](https://www.ffmpeg.org/download.html)
  - [ffmpeg(yt-dlp 版)](https://github.com/yt-dlp/FFmpeg-Builds/releases) (Windows と Linux のみ)

### Windows GUI 版の動作イメージ

<img src="https://github.com/dongaba/TVerRec/assets/83079591/a170ace1-7ec0-40df-bb33-d7fa92a2e780" height="700">
<img src="https://github.com/dongaba/TVerRec/assets/83079591/0b787ffc-05e7-409b-a958-cb42501210d6" height="700">

### Windows CUI 版の動作イメージ

<img src="https://github.com/dongaba/TVerRec/assets/83079591/e9f5b227-4b59-45f8-875b-3d60b24e46a9">

## 主な機能

各機能の詳細は[主な機能](https://github.com/dongaba/TVerRec/wiki/%E4%B8%BB%E3%81%AA%E6%A9%9F%E8%83%BD)を参照してください。

1. 番組の**ジャンル**や**出演タレント**、**番組名**などの**キーワード指定**して**一括ダウンロード**します。
2. TVer の**全録**が可能です。(厳密には録画ではなくダウンロード)
3. TVer の**番組サムネイルをダウンロードファイルに埋め込み**ます。
4. 字幕データが TVer にある場合は、**字幕情報もダウンロードファイルに埋め込み**ます。
5. 並列ダウンロードによる**高速ダウンロード**が可能です。(当方環境では 1Gbps の回線で 1Gbps でダウンロード可能)
6. もちろん**番組を 1 本ずつ指定したダウンロード**も可能です。
7. また、ダウンロードした**番組が破損していないかの検証**も行います。
8. ダウンロードされたファイルは、最終移動先に**自動的に整理**可能です。
9. 動作に必要な youtube-dl や ffmpeg などの必要コンポーネントは**自動的に最新版がダウンロード**されます。
10. トースト通知により動作状況を通知します。
11. ~~**日本国外からも VPN 不要**で利用することができます。~~
12. TVerRec の安定版が更新されるとアップデートが通知されます。
13. Windows 環境のみ GUI も利用可能です。
14. 曜日時間帯別にダウンロードの実行可否を指定可能です。
