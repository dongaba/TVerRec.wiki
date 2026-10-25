## 概要

https://tver.jp/categories/drama のように、カテゴリ(ジャンル)のホーム画面に表示されるコンテンツを取得することが可能。


## メソッド

GET

## エンドポイント

`https://platform-api.tver.jp/service/api/v1/callCategoryHome/{カテゴリ}`

{カテゴリ}には`drama`、`variety`、`anime`、`news_documentary`、`sports`、`other`など、TVerのカテゴリIDを指定します。

TVerRecでは、サイトマップ([[サイトマップ]])から取得したカテゴリIDを使って呼び出しています。

## ヘッダ

| パラメータ | 値 | 備考 |
| --- | --- | --- |
| x-tver-platform-type | web | 必須 |

## パラメータ

| パラメータ | 値 | 備考 |
| --- | --- | --- |
| platform_uid | {platform_uid} | [[トークン取得API]]で取得した UID |
| platform_token | {platform_token} | [[トークン取得API]]で取得したトークン |

## サンプルコード

    $headers = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
    $headers.Add("x-tver-platform-type", "web")
    $response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callCategoryHome/drama?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
    $response | ConvertTo-Json -Depth 10

## レスポンス

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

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

</details>
