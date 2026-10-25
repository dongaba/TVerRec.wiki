シリーズ・シーズン・エピソード・タレントの各IDを指定して、それぞれの情報や関連する情報を取得するAPIです。いずれも`platform-api.tver.jp`のAPIで、認証情報が必要です。

各IDの形式は次のとおりです。

| ID | 形式 | 例 |
| --- | --- | --- |
| シリーズID | `sr`で始まる10文字 | `sr7x3ce7ak` |
| シーズンID | `s`で始まる8文字、または`ss`で始まる10文字 | `s0000035` |
| エピソードID | `ep`で始まる10文字 | `ep1rebtxqr` |
| タレントID | `t`で始まる7文字 | `t00fe57` |

シリーズ・シーズン・エピソード・タレントの関係は[[TVer APIリファレンス]]の「TVerの番組データ構造」を参照してください。

共通事項(ヘッダ・認証情報・レスポンスの形式)は[[TVer APIリファレンス]]の「共通事項」を参照してください。

**このページのAPI**

- [シリーズ情報取得API](#シリーズ情報取得api)
- [シリーズからシーズン取得API](#シリーズからシーズン取得api)
- [シーズンからエピソード取得API](#シーズンからエピソード取得api)
- [番組情報取得API](#番組情報取得api)
- [番組出演タレント取得API](#番組出演タレント取得api)
- [タレント情報取得API](#タレント情報取得api)
- [タレント出演番組取得API](#タレント出演番組取得api)

## シリーズ情報取得API

シリーズIDを指定して、番組シリーズの情報を取得します。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://platform-api.tver.jp/service/api/v1/callSeries/{シリーズID}` |
| ヘッダ | 共通ヘッダ |
| 認証 | `platform_uid`・`platform_token` |

シリーズの説明やオフィシャルサイトの情報は、[シリーズ説明](TVer-API-静的情報と映像再生#シリーズ説明)でのみ取得できます。

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{シリーズID}` | `sr7x3ce7ak`など |  |

### サンプルコード

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callSeries/sr7x3ce7ak?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
$response | ConvertTo-Json -Depth 10
```

### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

```json
{
    "api_version": "",
    "code": 0,
    "message": "",
    "type": "hash",
    "result": {
        "type": "series",
        "content": {
            "id": "sr7x3ce7ak",
            "version": 3,
            "title": "ガイアの夜明け",
            "isNHKContent": false
        },
        "isFavorite": false,
        "favoriteCount": 201912
    }
}
```

</details>

## シリーズからシーズン取得API

シリーズIDを指定して、そのシリーズに含まれるシーズンの一覧を取得します。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://platform-api.tver.jp/service/api/v1/callSeriesSeasons/{シリーズID}` |
| ヘッダ | 共通ヘッダ |
| 認証 | `platform_uid`・`platform_token` |

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{シリーズID}` | `sr7x3ce7ak`など |  |

### サンプルコード

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callSeriesSeasons/sr7x3ce7ak?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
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
                "type": "season",
                "content": {
                    "id": "s0400035",
                    "version": 2,
                    "title": "オリジナル"
                }
            }
        ]
    }
}
```

</details>

## シーズンからエピソード取得API

シーズンIDを指定して、そのシーズンに含まれるエピソードの一覧を取得します。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://platform-api.tver.jp/service/api/v1/callSeasonEpisodes/{シーズンID}` |
| ヘッダ | 共通ヘッダ |
| 認証 | `platform_uid`・`platform_token` |

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{シーズンID}` | `s0000035`など | `s`で始まる8文字、または`ss`で始まる10文字のシーズンID |

### サンプルコード

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callSeasonEpisodes/s0000035?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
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
                "type": "episode",
                "content": {
                    "id": "ep7954enjn",
                    "version": 3,
                    "title": "10分で届く“超速”宅配スーパーの秘密【傑作選】",
                    "endAt": 1673621999,
                    "broadcastDateLabel": "2月25日(金)放送分",
                    "isNHKContent": false,
                    "isSubtitle": false,
                    "ribbonID": 0,
                    "seriesTitle": "ガイアの夜明け",
                    "isAvailable": true,
                    "broadcasterName": "テレビ東京",
                    "productionProviderName": "テレビ東京"
                },
                "isLater": false,
                "favoriteCount": 201914,
                "endAt": 1673621999
            },
            {
                "type": "live",
                "content": {
                    "id": "le23xnn7ta",
                    "version": 3,
                    "title": "ガイアの夜明け【回転寿司サバイバル！～脱100円と新たな挑戦～】",
                    "startAt": 1673010000,
                    "endAt": 1673013240,
                    "liveType": 1,
                    "dvr": {
                        "isDVR": false,
                        "startAt": 0,
                        "endAt": 0
                    },
                    "isNHKContent": false,
                    "onairStartAt": 1673010000,
                    "onairEndAt": 1673013240,
                    "seriesTitle": "ガイアの夜明け",
                    "isDVRNow": false
                },
                "favoriteCount": 201914
            }
        ]
    }
}
```

</details>

## 番組情報取得API

エピソードIDを指定して、番組(エピソード)の情報を取得します。エピソードの基本的な情報のほか、そのエピソードが属するシリーズ・シーズンの情報も取得できます。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://platform-api.tver.jp/service/api/v1/callEpisode/{エピソードID}` |
| ヘッダ | 共通ヘッダ |
| 認証 | `platform_uid`・`platform_token` |

[番組説明](TVer-API-静的情報と映像再生#番組説明)と類似していますが、シリーズ名・シーズン名・LikeのカウントはこのAPIでしか取得できません。一方で番組の説明は取得できないため、一長一短です。

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{エピソードID}` | `ep1rebtxqr`など |  |

### サンプルコード

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callEpisode/ep1rebtxqr?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
$response | ConvertTo-Json -Depth 10
```

### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

```json
{
    "api_version": "",
    "code": 0,
    "message": "",
    "type": "hasharray",
    "result": {
        "episode": {
            "type": "episode",
            "content": {
                "id": "ep1rebtxqr",
                "version": 2,
                "title": "常識を破る異色のスーパー　昭和スタイル？肉がなぜ格安？",
                "endAt": 1673013239,
                "broadcastDateLabel": "12月16日(金)放送分",
                "isNHKContent": false,
                "isSubtitle": false,
                "ribbonID": 0,
                "seriesTitle": "ガイアの夜明け",
                "isAvailable": true,
                "broadcasterName": "テレビ東京",
                "productionProviderName": "テレビ東京"
            }
        },
        "favoriteCount": 201549,
        "goodCount": 136,
        "isFavorite": false,
        "isGood": false,
        "isLater": false,
        "resume": {
            "lastViewedDuration": 0,
            "contentDuration": 2638,
            "completed": false
        },
        "season": {
            "type": "season",
            "content": {
                "id": "s0000035",
                "version": 3,
                "title": "本編"
            }
        },
        "series": {
            "type": "series",
            "content": {
                "id": "sr7x3ce7ak",
                "version": 3,
                "title": "ガイアの夜明け",
                "isNHKContent": false
            }
        }
    }
}
```

</details>

## 番組出演タレント取得API

エピソードIDを指定して、その番組に出演しているタレントの情報を取得します。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://platform-api.tver.jp/service/api/v1/callEpisodeTalent/{エピソードID}` |
| ヘッダ | 共通ヘッダ |
| 認証 | `platform_uid`・`platform_token` |

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{エピソードID}` | `ep1rebtxqr`など |  |

### サンプルコード

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callEpisodeTalent/ep1rebtxqr?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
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
                "type": "talent",
                "content": {
                    "id": "t00fe57",
                    "version": 21,
                    "name": "松下　奈緒",
                    "existsThumbnail": true
                },
                "isFavorite": false
            }
        ]
    }
}
```

</details>

## タレント情報取得API

タレントIDを指定して、タレントの情報を取得します。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://platform-api.tver.jp/service/api/v1/callTalent/{タレントID}` |
| ヘッダ | 共通ヘッダ |
| 認証 | `platform_uid`・`platform_token` |

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{タレントID}` | `t00fe57`など |  |

### サンプルコード

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callTalent/t00fe57?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
$response | ConvertTo-Json -Depth 10
```

### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

```json
{
    "api_version": "",
    "code": 0,
    "message": "",
    "type": "hash",
    "result": {
        "type": "talent",
        "content": {
            "id": "t00fe57",
            "version": 21,
            "name": "松下　奈緒",
            "existsThumbnail": true
        },
        "isFavorite": false
    }
}
```

</details>

## タレント出演番組取得API

タレントIDを指定して、そのタレントが出演している番組(エピソード)の一覧を取得します。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://platform-api.tver.jp/service/api/v1/callTalentEpisode/{タレントID}` |
| ヘッダ | 共通ヘッダ |
| 認証 | `platform_uid`・`platform_token` |

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{タレントID}` | `t00fe57`など |  |

### サンプルコード

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callTalentEpisode/t00fe57?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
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
                "type": "episode",
                "content": {
                    "id": "ep073gt7rx",
                    "version": 5,
                    "title": "ワークマン知られざる闘いテント4900円…開発の裏側へ【傑作選】",
                    "endAt": 1673017199,
                    "broadcastDateLabel": "3月4日(金)放送分",
                    "isNHKContent": false,
                    "isSubtitle": false,
                    "ribbonID": 0,
                    "seriesTitle": "ガイアの夜明け",
                    "isAvailable": true,
                    "broadcasterName": "テレビ東京",
                    "productionProviderName": "テレビ東京"
                },
                "isLater": false,
                "favoriteCount": 201914,
                "endAt": 1673017199
            }
        ]
    }
}
```

</details>
