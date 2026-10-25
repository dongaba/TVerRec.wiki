TVerのホーム画面、カテゴリ(ジャンル)ごとのホーム画面、特集ページに表示されるコンテンツを取得するAPIです。

特集は「特集メイン → 特集サブ → コンテンツ」の階層になっており、[特集取得API](#特集取得api)で取得した特集メインのIDを[特集コンテンツ取得API](#特集コンテンツ取得api)に、そこで取得した特集サブのIDを[特集詳細取得API](#特集詳細取得api)に順に指定して辿ります。

共通事項(ヘッダ・認証情報・レスポンスの形式)は[[TVer APIリファレンス]]の「共通事項」を参照してください。

**このページのAPI**

- [ホーム画面取得API](#ホーム画面取得api)
- [カテゴリホーム取得API](#カテゴリホーム取得api)
- [特集取得API](#特集取得api)
- [特集コンテンツ取得API](#特集コンテンツ取得api)
- [特集詳細取得API](#特集詳細取得api)

## ホーム画面取得API

TVerのホーム画面(https://tver.jp/)に表示されるコンテンツを取得します。ホームページに表示されるコンテンツは基本的にすべて取得できます。

**`v1/callHome`は空の`result`(`{}`)を返します。`v2/callHome`を使用してください。**

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://platform-api.tver.jp/service/api/v2/callHome` |
| ヘッダ | 共通ヘッダ |
| 認証 | `platform_uid`・`platform_token` |

(参考)`https://contents-api.tver.jp/contents/api/v1/callHome`でも取得できます。詳細は[[Contents APIリファレンス]]を参照してください。

### パラメータ

なし。

### サンプルコード

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v2/callHome?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
$response | ConvertTo-Json -Depth 10
```

### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

```json
{
    "api_version": "",
    "code": 0,
    "message": "",
    "type": "hash",
    "result": {
        "latestNews": {
            "id": 1337,
            "title": "TVer IDのログイン時に「メールアドレス認証」「パスワード再設定」が求められる場合について",
            "label": "お知らせ",
            "thumbnailURL": "",
            "targetURL": "https://help.tver.jp/hc/ja/articles/62991658232217",
            "ankerText": "ヘルプページはこちら",
            "anchorText": "ヘルプページはこちら",
            "openAt": 1791446400,
            "updatedAt": 1791447125,
            "thumbnailPath": ""
        },
        "popup": null,
        "components": [
            {
                "componentID": "billboard.",
                "type": "billboard",
                "label": "BILLBOARD",
                "contents": [
                    {
                        "content": {
                            "broadcastDateLabel": "10月16日(金)放送分",
                            "broadcasterName": "TBS",
                            "canPreview": true,
                            "contentDuration": 30,
                            "duration": 3167,
                            "endAt": 1800622799,
                            "id": "epa4w61gy3",
                            "isAvailable": true,
                            "isChannelDefaultSeries": false,
                            "isEndingSoon": false,
                            "isNHKContent": false,
                            "isSubtitle": true,
                            "previewStartTime": 3003,
                            "productionProviderName": "TBS",
                            "ribbonID": 0,
                            "seriesID": "sroognf1ih",
                            "seriesTitle": "LOST10",
                            "stVideoRefID": "29097_2120430_1000169799",
                            "thumbnailPath": "/images/content/thumbnail/episode/xlarge/epa4w61gy3.jpg?v=370412da",
                            "title": "＃1 Lost Way",
                            "version": 6
                        },
                        "type": "episode"
                    }
                ],
                "optional": {
                    "thv": {
                        "refID": "prod_thv",
                        "visible": true
                    }
                }
            }
        ],
        "categoryTabs": [
            {
                "id": "drama",
                "name": "ドラマ"
            }
        ],
        "tags": [
            {
                "name": "報道・ドキュメンタリー",
                "link": "/tags/news_documentary"
            }
        ],
        "useFavoritedFlag": false
    }
}
```

</details>

(参考) v1 のレスポンス:

```json
{
    "api_version": "",
    "code": 0,
    "message": "",
    "type": "hash",
    "result": {}
}
```

## カテゴリホーム取得API

カテゴリ(ジャンル)のホーム画面(例: https://tver.jp/categories/drama)に表示されるコンテンツを取得します。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://platform-api.tver.jp/service/api/v1/callCategoryHome/{カテゴリ}` |
| ヘッダ | 共通ヘッダ |
| 認証 | `platform_uid`・`platform_token` |

TVerRecでは、[サイトマップ](TVer-API-静的情報と映像再生#サイトマップ)から取得したカテゴリIDを使って呼び出しています。

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{カテゴリ}` | `drama`、`variety`、`anime`、`news_documentary`、`sports`、`other`など | TVerのカテゴリID |

### サンプルコード

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callCategoryHome/drama?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
$response | ConvertTo-Json -Depth 10
```

### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

```json
{
    "api_version": "",
    "code": 0,
    "message": "",
    "type": "hash",
    "result": {
        "activeTabID": "drama",
        "categoryTabs": [
            {
                "id": "drama",
                "name": "ドラマ"
            }
        ],
        "components": [
            {
                "componentID": "billboard.",
                "type": "billboard",
                "label": "BILLBOARD",
                "contents": [
                    {
                        "content": {
                            "broadcasterName": "TBS",
                            "copyright": "(C)TBSスパークル／TBS",
                            "description": "主演・横浜流星×小栗旬！映画『国宝』でも横浜とタッグを組んだ脚本家の奥寺佐渡子、『Ｎのために』『最愛』の制作陣が贈る完全オリジナルのヒューマ…",
                            "id": "sroognf1ih",
                            "isNHKContent": false,
                            "productionProviderName": "TBS",
                            "thumbnailPath": "/images/content/thumbnail/series/xlarge/sroognf1ih.jpg?v=445af1be",
                            "title": "LOST10",
                            "version": 14
                        },
                        "type": "series"
                    }
                ],
                "optional": {
                    "thv": {
                        "refID": "",
                        "visible": false
                    }
                }
            }
        ],
        "tags": [
            {
                "name": "報道・ドキュメンタリー",
                "link": "/tags/news_documentary"
            }
        ]
    }
}
```

</details>

## 特集取得API

TVerの特集ページ(https://tver.jp/specials)に表示されるコンテンツを取得します。ページに表示されるコンテンツは基本的にすべて取得できます。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://service-api.tver.jp/api/v1/callSpecial` |
| ヘッダ | 共通ヘッダ |
| 認証 | 不要 |

### パラメータ

なし。

### サンプルコード

```powershell
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://service-api.tver.jp/api/v1/callSpecial" -Method 'GET' -Headers $headers
$response | ConvertTo-Json -Depth 10
```

### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

配列は種別ごとの先頭1要素のみ、長い文字列は省略して掲載しています。

```json
{
    "api_version": "",
    "code": 0,
    "message": "",
    "type": "hash",
    "result": {
        "contents": [
            {
                "type": "specialMain",
                "content": {
                    "id": "tv-crossing22",
                    "version": 9,
                    "title": "テレビ５系列横断！TVer独占祭り",
                    "allowOrder": [
                        {
                            "key": "newer",
                            "name": "新着順"
                        }
                    ]
                }
            }
        ]
    }
}
```

</details>

## 特集コンテンツ取得API

特集ID(特集メイン)を指定して、その特集に含まれる特集サブ(`specialContents`)の一覧を取得します。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://platform-api.tver.jp/service/api/v1/callSpecialContents/{特集ID}` |
| ヘッダ | 共通ヘッダ |
| 認証 | `platform_uid`・`platform_token` |

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{特集ID}` | `nipponseries`など | [特集取得API](#特集取得api)で取得できる`specialMain`の`id` |

### サンプルコード

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callSpecialContents/nipponseries?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
$response | ConvertTo-Json -Depth 10
```

### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

```json
{
    "api_version": "",
    "code": 0,
    "message": "",
    "type": "hash",
    "result": {
        "specialContents": [
            {
                "type": "special",
                "content": {
                    "id": "niseries-all",
                    "version": 6,
                    "title": "SMBC 日本シリーズ 2026",
                    "label": "SMBC 日本シリーズ 2026",
                    "specialMainID": "nipponseries",
                    "thumbnailPath": "/images/content/thumbnail/special/xlarge/niseries-all.jpg?v=5696b757",
                    "specialMainTitle": "SMBC 日本シリーズ 2026"
                }
            }
        ],
        "specialMain": {
            "type": "specialMain",
            "content": {
                "id": "nipponseries",
                "version": 3,
                "title": "SMBC 日本シリーズ 2026",
                "allowOrder": [
                    {
                        "key": "recommend",
                        "name": "おすすめ"
                    }
                ],
                "thumbnailPath": "/images/content/thumbnail/specialMain/xlarge/nipponseries.jpg?v=ed9ded…"
            },
            "isFavorite": false,
            "favoriteCount": 3567
        }
    }
}
```

</details>

## 特集詳細取得API

特集サブID(`specialContents`の`id`)を指定して、特集ページに表示されるエピソード等のコンテンツを取得します。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://platform-api.tver.jp/service/api/v1/callSpecialContentsDetail/{特集サブID}` |
| ヘッダ | 共通ヘッダ |
| 認証 | `platform_uid`・`platform_token` |

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{特集サブID}` | `niseries-all`など | [特集コンテンツ取得API](#特集コンテンツ取得api)で取得できる`specialContents`の`id`。特集メインのID(`nipponseries`など)ではなく特集サブIDを指定する |

### サンプルコード

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callSpecialContentsDetail/niseries-all?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
$response | ConvertTo-Json -Depth 10
```

※特集メインのID(`nipponseries`など)ではなく、特集サブIDを指定してください。

### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

```json
{
    "api_version": "",
    "code": 0,
    "message": "",
    "type": "hash",
    "result": {
        "contents": {
            "type": "special",
            "content": {
                "id": "niseries-all",
                "version": 6,
                "title": "SMBC 日本シリーズ 2026",
                "label": "SMBC 日本シリーズ 2026",
                "specialMainID": "nipponseries",
                "thumbnailPath": "/images/content/thumbnail/special/xlarge/niseries-all.jpg?v=5696b757",
                "specialMainTitle": "SMBC 日本シリーズ 2026",
                "contents": [
                    {
                        "type": "live",
                        "content": {
                            "id": "letj1u5ij1",
                            "version": 16,
                            "title": "第2戦「ＤｅＮＡｖｓソフトバンク」",
                            "startAt": 1792917000,
                            "endAt": 1792940340,
                            "liveType": 2,
                            "dvr": {
                                "isDVR": false,
                                "startAt": 0,
                                "endAt": 0,
                                "allowPlatforms": []
                            },
                            "isNHKContent": false,
                            "onairStartAt": 1792917900,
                            "onairEndAt": 1792940340,
                            "allowPlatforms": [
                                "ios"
                            ],
                            "episodeCc": "",
                            "thumbnailPath": "/images/content/thumbnail/live/xlarge/letj1u5ij1.jpg?v=3ecc656f",
                            "seriesTitle": "SMBC日本シリーズ2026",
                            "isDVRNow": false
                        },
                        "favoriteCount": 131599
                    }
                ]
            }
        },
        "sortKey": "recommend"
    }
}
```

</details>
