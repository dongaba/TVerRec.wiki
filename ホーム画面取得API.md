## 概要

https://tver.jp/ にアクセスした際に表示されるホームページのコンテンツを取得することが可能。
基本的にホームページに表示されるコンテンツの全てが取得可能。

**`v1/callHome`は空の`result`(`{}`)を返します。`v2/callHome`を使用してください。**

## メソッド

GET

## エンドポイント

`https://platform-api.tver.jp/service/api/v2/callHome`

(参考)`https://contents-api.tver.jp/contents/api/v1/callHome`でも取得できます。詳細は[[Contents APIリファレンス]]を参照してください。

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
    $response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v2/callHome?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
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

</details>

(参考) v1 のレスポンス:

    {"api_version":"","code":0,"message":"","type":"hash","result":{}}
