## 概要

特集ID(特集メイン)を使って、その特集に含まれる特集サブ(`specialContents`)の一覧を取得することが可能。

[[特集取得API]]で取得できる`specialMain`の`id`を指定します。


## メソッド

GET

## エンドポイント

`https://platform-api.tver.jp/service/api/v1/callSpecialContents/{特集ID}`

{特集ID}には[[特集取得API]]で取得できる`specialMain`の`id`(例: `nipponseries`)を指定します。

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
    $response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callSpecialContents/nipponseries?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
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

</details>
