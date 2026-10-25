## 概要

特集サブID(`specialContents`の`id`)を使って、特集ページに表示されるエピソード等のコンテンツを取得することが可能。


## メソッド

GET

## エンドポイント

`https://platform-api.tver.jp/service/api/v1/callSpecialContentsDetail/{特集サブID}`

{特集サブID}には[[特集コンテンツ取得API]]で取得できる`specialContents`の`id`(例: `niseries-all`)を指定します。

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
    $response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callSpecialContentsDetail/niseries-all?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
    $response | ConvertTo-Json -Depth 10

※特集メインのID(`nipponseries`など)ではなく、特集サブIDを指定してください。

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

</details>
