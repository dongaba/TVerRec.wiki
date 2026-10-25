`statics.tver.jp`などから取得できる静的な情報と、映像(HLS/M3U8)のURLを得るための情報を扱います。静的情報は認証情報もヘッダも不要で、GETするだけで取得できます。

共通事項(ヘッダ・認証情報・レスポンスの形式)は[[TVer APIリファレンス]]の「共通事項」を参照してください。

**このページのAPI**

- [シリーズ説明](#シリーズ説明)
- [番組説明](#番組説明)
- [検索辞書](#検索辞書)
- [サイトマップ](#サイトマップ)
- [映像再生情報取得](#映像再生情報取得)

## シリーズ説明

シリーズIDを指定して、シリーズの説明を取得します。[シリーズ情報取得API](TVer-API-番組情報#シリーズ情報取得api)と類似していますが、シリーズの説明やオフィシャルサイトの情報はこの方法でのみ取得できます。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://statics.tver.jp/content/series/{シリーズID}.json` |
| ヘッダ | 不要 |
| 認証 | 不要 |

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{シリーズID}` | `sr7x3ce7ak`など | `sr`で始まる10文字のシリーズID |

### サンプルコード

```powershell
$response = Invoke-RestMethod 'https://statics.tver.jp/content/series/sr7x3ce7ak.json' -Method 'GET'
$response | ConvertTo-Json -Depth 10
```

### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

配列は種別ごとの先頭1要素のみ、長い文字列は省略して掲載しています。

```json
{
    "id": "sr7x3ce7ak",
    "version": 3,
    "title": "ガイアの夜明け",
    "startDateLabel": "",
    "description": "「ガイアの夜明け」では、ニッポンの再生を目指し奮闘する人たちを追い続けていきます。事実はニュースで、真実はガイアで。",
    "broadcastProvider": {
        "name": "テレビ東京",
        "copyright": "Copyright(c)TV TOKYO Corporation All rights reserved."
    },
    "official": {
        "siteURL": "https://www.tv-tokyo.co.jp/gaia/",
        "twitterURL": ""
    },
    "share": {
        "text": "ガイアの夜明け\n#TVer",
        "url": "https://tver.jp/lp/series/sr7x3ce7ak"
    },
    "svod": [
        {
            "name": "Paravi（パラビ）",
            "url": "https://www.paravi.jp/title/20166?utm_source=tver_tx&utm_medium=groupsite&utm_campaign=banner&utm_content=gaia"
        }
    ],
    "viewStartAt": 0,
    "isNHKContent": false
}
```

</details>

## 番組説明

エピソードIDを指定して、番組の説明を取得します。[番組情報取得API](TVer-API-番組情報#番組情報取得api)と類似していますが、エピソード番号や番組の説明はこの方法でのみ取得できます。一方でシリーズ名などは取得できないため、一長一短です。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://statics.tver.jp/content/episode/{エピソードID}.json` |
| ヘッダ | 不要 |
| 認証 | 不要 |

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{エピソードID}` | `ep1rebtxqr`など | `ep`で始まる10文字のエピソードID |

### サンプルコード

```powershell
$response = Invoke-RestMethod 'https://statics.tver.jp/content/episode/ep1rebtxqr.json' -Method 'GET'
$response | ConvertTo-Json -Depth 10
```

### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

配列は種別ごとの先頭1要素のみ、長い文字列は省略して掲載しています。

```json
{
    "id": "ep1rebtxqr",
    "version": 2,
    "video": {
        "videoID": "6317690347112",
        "accountID": "3971130137001",
        "playerID": "Eyc2R2Jow",
        "channelID": "tx"
    },
    "title": "常識を破る異色のスーパー　昭和スタイル？肉がなぜ格安？",
    "seriesID": "sr7x3ce7ak",
    "seasonID": "s0000035",
    "description": "食品スーパーが進化▽「売り切れ御免」で激安実現の店。次なる挑戦は、肉のすべての部位を売り切る専門店▽「量り売り」でロスゼ…",
    "no": 1044,
    "broadcastProviderLabel": "テレビ東京",
    "productionProviderLabel": "テレビ東京",
    "broadcastDateLabel": "12月16日(金)放送分",
    "broadcastProviderID": "tx",
    "isSubtitle": false,
    "copyright": "Copyright(c)TV TOKYO Corporation All rights reserved.",
    "viewStatus": {
        "startAt": 1671803640,
        "endAt": 1673013239
    },
    "isAllowCast": true,
    "share": {
        "text": "ガイアの夜明け\n#TVer",
        "url": "https://tver.jp/lp/episodes/ep1rebtxqr"
    },
    "tags": {},
    "isNHKContent": false,
    "svod": [
        {
            "name": "Paravi（パラビ）",
            "url": "https://www.paravi.jp/title/20166?utm_source=tver_tx&utm_medium=groupsite&utm_campaign=banner&utm_content=gaia"
        }
    ]
}
```

</details>

## 検索辞書

TVerの検索ページ(https://tver.jp/search)で使用されていると思われる検索用の辞書を取得します。主要な番組のシリーズ情報が、さまざまな検索ワード(読み方)とともに返却されます。現状では1000件のデータが返却されます。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://statics.tver.jp/content/suggest/dictionary.json` |
| ヘッダ | 不要 |
| 認証 | 不要 |

### パラメータ

なし。

### サンプルコード

```powershell
$response = Invoke-RestMethod 'https://statics.tver.jp/content/suggest/dictionary.json' -Method 'GET'
$response | ConvertTo-Json -Depth 10
```

### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

配列は種別ごとの先頭1要素のみ、長い文字列は省略して掲載しています。

```json
{
    "contents": [
        {
            "name": "さらば青春の光の東ブクロとデビュー作",
            "i1": "さらば青春の光の東ブクロとデビュー作|さらば青春の光の東ぶくろとでびゅー作|さらば青春の光の東ブクロとデビュー作|さらば…",
            "o1": 1
        },
        {
            "name": "にけつッ!!",
            "i1": "にけつッ!!|にけつっ!!|にけつッ!!|にけつッ!!|ニケツッ!!|にけつっ!!|ニケツッ!!|ニケツッ!!",
            "o1": 2
        },
        {
            "name": "年貢芸人",
            "i1": "年貢芸人|年貢芸人|年貢芸人|年貢芸人|ネングゲイニン|ねんぐげいにん|ネングゲイニン|ネングゲイニン",
            "o1": 3
        }
    ]
}
```

</details>

## サイトマップ

TVerの全コンテンツへのリンクの一覧と思われるサイトマップを取得します。他のAPIや静的情報と異なり、JSONではなくXML形式で返却されます。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://tver.jp/sitemap.xml` |
| ヘッダ | 不要 |
| 認証 | 不要 |

### パラメータ

なし。

### サンプルコード

```powershell
$response = Invoke-RestMethod 'https://tver.jp/sitemap.xml' -Method 'GET'
$response | ConvertTo-Json -Depth 10
```

### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

先頭の数件のみ掲載しています。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">
    <url>
        <loc>https://tver.jp/</loc>
        <priority>1.0</priority>
        <changefreq>always</changefreq>
    </url>
    <url>
        <loc>https://tver.jp/specials</loc>
        <priority>0.7</priority>
        <changefreq>hourly</changefreq>
    </url>
    <url>
        <loc>https://tver.jp/live/special</loc>
        <priority>0.7</priority>
        <changefreq>always</changefreq>
    </url>
    ...
</urlset>
```

</details>

## 映像再生情報取得

番組の映像(HLS/M3U8)のURLを得るまでに呼び出されるAPIの整理です。TVerの映像配信は**Streaks**と**Brightcove**を使っており、エピソードごとの静的JSON([番組説明](#番組説明))に必要な識別子が含まれます。

現行のTVerRecは、これらを自前では呼び出さず、yt-dlpに番組ページのURLを渡して映像を取得しています(`tver_functions.ps1`内のStreaks/Brightcove取得処理はコメントアウトされています)。以下は過去の実装と確認結果をまとめたものです。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | 下記の各手順を参照 |
| ヘッダ | 手順ごとに異なる(下記参照。`statics.tver.jp`は不要) |
| 認証 | 不要 |

### 手順

#### 1. エピソードの静的JSON

`https://statics.tver.jp/content/episode/{エピソードID}.json?v={version}`

`version`は[番組情報取得API](TVer-API-番組情報#番組情報取得api)の`result.episode.content.version`で取得できます。詳細は[番組説明](#番組説明)を参照してください。このJSONには次のような項目が含まれます。

```json
{
    "streaks": {
        "videoRefID": "bs8______ephjp6o5lv",
        "mediaID": "e2888770664f41ebbd53144d11672151",
        "projectID": "tver-mcc"
    },
    "video": {
        "videoRefID": "bs8______ephjp6o5lv",
        "accountID": "6415476078001",
        "playerID": "KouR89v2n",
        "channelID": "local"
    },
    "isSubtitle": false
}
```

#### 2. Streaks

StreaksのAPIキー(`ati`)を取得して再生情報を問い合わせます。

- キー: `https://player.tver.jp/player/ad_template.json` — プロジェクトID(`streaks.projectID`)をキーに、端末種別(`pc`など)ごとの値が返ります(値は公開されている設定値のためここには記載しません)。
- 再生情報: `https://playback.api.streaks.jp/v1/projects/{projectID}/medias/ref:{videoRefID}?ati={ati}`
  - `Origin: https://tver.jp`と`Referer: https://tver.jp/`ヘッダが必要です。
  - レスポンスの`sources[].src`がM3U8のURLです。
  - 日本国外のIPなどでは、`この動画の視聴は許可されていません。`というエラーが返ります。
- 参考: `https://player.tver.jp/player/streaks_info_v2.json`(Streaks関連の設定)

#### 3. Brightcove(旧方式)

- プレイヤーJS: `https://players.brightcove.net/{accountID}/{playerID}_default/index.min.js` — この中の`policyKey:"..."`がポリシーキーです。
- 再生情報: `https://edge.api.brightcove.com/playback/v1/accounts/{accountID}/videos/{videoID または ref%3A{videoRefID}}`
  - `Accept: application/json;pk={ポリシーキー}`ヘッダが必要です。
  - `sources`のうち`type`が`*mpeg*`で`ext_x_version`が4のものがHLS(M3U8)です。

### サンプルコード

```powershell
# 1. エピソードの静的JSON
$info = Invoke-RestMethod "https://statics.tver.jp/content/episode/ep38ukvulo.json?v=4"
# 2. Streaks
$ati = (Invoke-RestMethod "https://player.tver.jp/player/ad_template.json").($info.streaks.projectID).pc
$h = @{ Origin = "https://tver.jp"; Referer = "https://tver.jp/" }
$m = Invoke-RestMethod ("https://playback.api.streaks.jp/v1/projects/{0}/medias/ref:{1}?ati={2}" -f $info.streaks.projectID, $info.streaks.videoRefID, $ati) -Headers $h
$m.sources.src
```

### レスポンス

手順1のエピソード静的JSONの例を参照してください。
