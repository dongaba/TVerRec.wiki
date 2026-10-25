## 概要

TVer のマイページ(あとで見る/続きから見る/お気に入り/マイリスト)に表示されるコンテンツを取得することが可能。

TVer ID にログインしている場合は`member_sid`を、ログインしていない場合は`platform_uid`と`platform_token`を指定します。未ログイン(匿名)の場合は登録内容が無いため、`contents`は空になります。

## メソッド

GET

## エンドポイント

| 内容 | エンドポイント | `require_data` |
| --- | --- | --- |
| あとで見る | `https://{{ホスト}}/service/api/v2/callMyLater` | `later` |
| 続きから見る | `https://{{ホスト}}/service/api/v2/callMyResume` | `resume` |
| お気に入り(シリーズ・タレント・特集) | `https://{{ホスト}}/service/api/v2/callMyFavorite` | `mylist` |
| マイリスト(お気に入りの新着エピソード) | `https://{{ホスト}}/service/api/v2/callMylistDetail/{{UNIXタイム}}` | `mylist` |

- ログイン済み: `{ホスト}`は`member-api.tver.jp`
- 未ログイン: `{ホスト}`は`platform-api.tver.jp`
- `callMylistDetail`の末尾にはUNIXタイム(現在時刻の秒)を指定します。

## ヘッダ

| パラメータ | 値 | 備考 |
| --- | --- | --- |
| x-tver-platform-type | web | 必須 |

## パラメータ

| パラメータ | 値 | 備考 |
| --- | --- | --- |
| member_sid | {{member_sid}} | ログイン時のみ。「`.`(ドット)」を含む約100文字の文字列で、全体を指定する |
| platform_uid | {{platform_uid}} | 未ログイン時のみ。[[トークン取得API]]で取得した UID |
| platform_token | {{platform_token}} | 未ログイン時のみ。[[トークン取得API]]で取得したトークン |
| require_data | 上表の値 | 取得する内容の種別。TVerのWebサイトは`callMyLater`に`later,resume`(コンマ区切りで複数指定。URLエンコードすると`later%2Cresume`)を指定している |
| sort_key | created_at など | 並び順。TVerのWebサイトは`created_at`を指定している(省略可) |

`member_sid`の取得方法は[[platform_uid、platform_token、member_sidの取得]]を参照してください。

## サンプルコード

ログイン済みの場合:

    $headers = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
    $headers.Add("x-tver-platform-type", "web")
    $response = Invoke-RestMethod "https://member-api.tver.jp/service/api/v2/callMyLater?member_sid=$memberSID&require_data=later" -Method 'GET' -Headers $headers
    $response | ConvertTo-Json -Depth 10

未ログインの場合:

    $headers = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
    $headers.Add("x-tver-platform-type", "web")
    $response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v2/callMyLater?platform_uid=$platformUID&platform_token=$platformToken&require_data=later" -Method 'GET' -Headers $headers
    $response | ConvertTo-Json -Depth 10

## レスポンス

あとで見る(`callMyLater`)・続きから見る(`callMyResume`)・マイリスト(`callMylistDetail`)の`contents`には`type`が`episode`の要素が並び、続きから見る/マイリストの要素には視聴位置(`resume`)も含まれます。お気に入り(`callMyFavorite`)の`contents`には`type`が`series`、`talent`、`specialMain`の要素が並びます。

<details>
<summary>あとで見る・続きから見る(callMyLater / callMyResume)のレスポンス例はこちら</summary>

登録内容が無い場合は`contents`が空の配列になります。ID、タイトル、サムネイルは例に置き換えています。

    {
        "api_version": "",
        "code": 0,
        "message": "",
        "type": "hash",
        "result": {
            "contents": [
                {
                    "type": "episode",
                    "content": {
                        "id": "epxxxxxxxx",
                        "version": 8,
                        "title": "番組タイトル",
                        "seriesID": "srxxxxxxxx",
                        "duration": 2691,
                        "endAt": 1798729140,
                        "broadcastDateLabel": "10月21日(水)放送分",
                        "isNHKContent": false,
                        "isSubtitle": true,
                        "ribbonID": 0,
                        "seriesTitle": "シリーズ名",
                        "isAvailable": true,
                        "broadcasterName": "フジテレビ",
                        "productionProviderName": "フジテレビ",
                        "isEndingSoon": false,
                        "thumbnailPath": "/images/content/thumbnail/…",
                        "isChannelDefaultSeries": false
                    },
                    "resume": {
                        "lastViewedDuration": 616,
                        "contentDuration": 2691,
                        "completed": false
                    }
                }
            ]
        }
    }

</details>

<details>
<summary>お気に入り(callMyFavorite)のレスポンス例はこちら</summary>

`contents`の各種別の先頭1件のみ掲載しています。`counts`は種別ごとの登録数です。

    {
        "api_version": "",
        "code": 0,
        "message": "",
        "type": "hash",
        "result": {
            "contents": [
                {
                    "type": "talent",
                    "content": {
                        "id": "txxxxxx",
                        "version": 26,
                        "name": "名前",
                        "existsThumbnail": true,
                        "thumbnailPath": "/images/content/thumbnail/…"
                    }
                },
                {
                    "type": "specialMain",
                    "content": {
                        "id": "special-id",
                        "version": 125,
                        "title": "番組タイトル",
                        "allowOrder": [
                            {
                                "key": "recommend",
                                "name": "おすすめ"
                            }
                        ],
                        "thumbnailPath": "/images/content/thumbnail/…"
                    }
                },
                {
                    "type": "series",
                    "content": {
                        "id": "srxxxxxxxx",
                        "version": 18,
                        "title": "番組タイトル",
                        "isNHKContent": false,
                        "thumbnailPath": "/images/content/thumbnail/…"
                    }
                }
            ],
            "counts": {
                "series": 58,
                "special": 1,
                "talent": 69
            }
        }
    }

</details>

<details>
<summary>マイリスト(callMylistDetail)のレスポンス例はこちら</summary>

`contents`は先頭1件のみ掲載しています。

    {
        "api_version": "",
        "code": 0,
        "message": "",
        "type": "hash",
        "result": {
            "contents": [
                {
                    "type": "episode",
                    "content": {
                        "id": "epxxxxxxxx",
                        "version": 7,
                        "title": "番組タイトル",
                        "seriesID": "srxxxxxxxx",
                        "duration": 1467,
                        "endAt": 1794093900,
                        "broadcastDateLabel": "10月25日(日)放送分",
                        "isNHKContent": false,
                        "isSubtitle": false,
                        "ribbonID": 0,
                        "seriesTitle": "シリーズ名",
                        "isAvailable": true,
                        "broadcasterName": "フジテレビ",
                        "productionProviderName": "テレビ新広島",
                        "isEndingSoon": false,
                        "thumbnailPath": "/images/content/thumbnail/…",
                        "isChannelDefaultSeries": false
                    },
                    "isNew": false,
                    "resume": {
                        "lastViewedDuration": 0,
                        "contentDuration": 1467,
                        "completed": false
                    }
                }
            ],
            "filter": "",
            "isStandard": false,
            "lastViewedTime": 1792891640,
            "sortKey": "open_at"
        }
    }

</details>
