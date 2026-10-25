TVerの「新着」「まもなく配信終了」「ランキング」ページに表示される、エピソードの一覧を取得するAPIです。いずれも`service-api.tver.jp`のAPIで、認証情報なしで呼び出せます。

共通事項(ヘッダ・認証情報・レスポンスの形式)は[[TVer APIリファレンス]]の「共通事項」を参照してください。

**このページのAPI**

- [新着取得API](#新着取得api)
- [まもなく配信終了取得API](#まもなく配信終了取得api)
- [総合ランキング取得API](#総合ランキング取得api)
- [ジャンル別ランキング取得API](#ジャンル別ランキング取得api)

## ジャンルの指定

新着・配信終了・ジャンル別ランキングは、エンドポイント末尾の`{ジャンル}`に次の値を指定してジャンルで絞り込めます。`all`は新着・配信終了でのみ指定できます。

| ジャンル | 指定する値 |
| --- | --- |
| すべて | `all` |
| ドラマ | `drama` |
| バラエティ | `variety` |
| アニメ | `anime` |
| 報道・ドキュメンタリー | `news_documentary` |
| スポーツ | `sports` |
| その他 | `other` |

## 新着取得API

TVerの「新着」ページ(https://tver.jp/newer)に表示されるエピソードの一覧を取得します。現状ではジャンルごとに100件のデータが返却されます。ページに表示されるコンテンツは基本的にすべて取得できます。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://service-api.tver.jp/api/v1/callNewerDetail/{ジャンル}` |
| ヘッダ | 共通ヘッダ |
| 認証 | 不要 |

※`platform-api.tver.jp`の同名API(`https://platform-api.tver.jp/service/api/v1/callNewerDetail`)にも、`platform_uid`と`platform_token`をクエリに付ければ同じ内容でアクセスできます。トークンなしでは使用できません。

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{ジャンル}` | [ジャンルの指定](#ジャンルの指定)の値 |  |

### サンプルコード

```powershell
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://service-api.tver.jp/api/v1/callNewerDetail/all" -Method 'GET' -Headers $headers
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
    "type": "hasharray",
    "result": {
        "contents": {
            "type": "newer",
            "content": {
                "id": "all",
                "version": 1,
                "title": "すべて"
            },
            "thumbnailType": "horizontal",
            "contents": [
                {
                    "type": "episode",
                    "content": {
                        "id": "epasik5zn1",
                        "version": 7,
                        "title": "第７話：酒盗にハートを盗まれて",
                        "endAt": 1673794740,
                        "broadcastDateLabel": "1月1日(日)放送分",
                        "isNHKContent": false,
                        "isSubtitle": false,
                        "ribbonID": 0,
                        "seriesTitle": "失恋めし",
                        "isAvailable": true,
                        "broadcasterName": "読売テレビ",
                        "productionProviderName": "読売テレビ"
                    },
                    "startAt": 1672594200,
                    "endAt": 1673794740
                }
            ]
        }
    }
}
```

</details>

## まもなく配信終了取得API

TVerの「まもなく配信終了」ページ(https://tver.jp/ender)に表示されるエピソードの一覧を取得します。現状ではジャンルごとに100件のデータが返却されます。ページに表示されるコンテンツは基本的にすべて取得できます。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://service-api.tver.jp/api/v1/callEnderDetail/{ジャンル}` |
| ヘッダ | 共通ヘッダ |
| 認証 | 不要 |

※`platform-api.tver.jp`の同名API(`https://platform-api.tver.jp/service/api/v1/callEnderDetail`)にも、`platform_uid`と`platform_token`をクエリに付ければ同じ内容でアクセスできます。トークンなしでは使用できません。

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{ジャンル}` | [ジャンルの指定](#ジャンルの指定)の値 |  |

### サンプルコード

```powershell
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://service-api.tver.jp/api/v1/callEnderDetail/all" -Method 'GET' -Headers $headers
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
    "type": "hasharray",
    "result": {
        "contents": {
            "type": "ender",
            "content": {
                "id": "all",
                "version": 1,
                "title": "すべて"
            },
            "thumbnailType": "horizontal",
            "contents": [
                {
                    "type": "episode",
                    "content": {
                        "id": "epkc1xqlfk",
                        "version": 11,
                        "title": "ぼる塾が冬の沖縄で大はしゃぎ！沖縄絶品グルメ＆高級ホテルの超高額スイートルームを大満喫！沖縄のスーパースターも登場！？",
                        "endAt": 1672613940,
                        "broadcastDateLabel": "12月26日(月)放送分",
                        "isNHKContent": false,
                        "isSubtitle": false,
                        "ribbonID": 0,
                        "seriesTitle": "ラヴィット！",
                        "isAvailable": true,
                        "broadcasterName": "TBS",
                        "productionProviderName": "TBS"
                    },
                    "startAt": 1672048800,
                    "endAt": 1672613940
                }
            ]
        }
    }
}
```

</details>

## 総合ランキング取得API

TVerの「ランキング」ページ(https://tver.jp/ranking)に表示される総合ランキングを取得します。現状では30件のデータが返却されます。ページに表示されるコンテンツは基本的にすべて取得できます。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://service-api.tver.jp/api/v1/callEpisodeRanking` |
| ヘッダ | 共通ヘッダ |
| 認証 | 不要 |

※`platform-api.tver.jp`の同名API(`https://platform-api.tver.jp/service/api/v1/callEpisodeRanking`)にも、`platform_uid`と`platform_token`をクエリに付ければ同じ内容でアクセスできます。トークンなしでは使用できません。

### パラメータ

なし。

### サンプルコード

```powershell
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod 'https://service-api.tver.jp/api/v1/callEpisodeRanking' -Method 'GET' -Headers $headers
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
                "type": "episodeRanking",
                "content": {
                    "id": "all",
                    "version": 1,
                    "title": "総合"
                },
                "thumbnailType": "horizontal",
                "contents": [
                    {
                        "type": "episode",
                        "content": {
                            "id": "eptkfsvhr8",
                            "version": 7,
                            "title": "1年を振り返るクイズを“年始に収録”し“年末に答え合わせ”",
                            "endAt": 1673620740,
                            "broadcastDateLabel": "12月30日(金)放送分",
                            "isNHKContent": false,
                            "isSubtitle": false,
                            "ribbonID": 0,
                            "seriesTitle": "クイズ☆正解は一年後 2022",
                            "isAvailable": true,
                            "broadcasterName": "TBS",
                            "productionProviderName": "TBS"
                        },
                        "rank": 1
                    }
                ]
            }
        ]
    }
}
```

</details>

## ジャンル別ランキング取得API

TVerの「ランキング」ページ(https://tver.jp/ranking)に表示されるジャンル別のランキングを取得します。現状ではジャンルごとに50件のデータが返却されます。ページに表示されるコンテンツは基本的にすべて取得できます。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://service-api.tver.jp/api/v1/callEpisodeRankingDetail/{ジャンル}` |
| ヘッダ | 共通ヘッダ |
| 認証 | 不要 |

※`platform-api.tver.jp`の同名API(`https://platform-api.tver.jp/service/api/v1/callEpisodeRankingDetail`)にも、`platform_uid`と`platform_token`をクエリに付ければ同じ内容でアクセスできます。トークンなしでは使用できません。

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{ジャンル}` | [ジャンルの指定](#ジャンルの指定)の値(`all`を除く) |  |

### サンプルコード

```powershell
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://service-api.tver.jp/api/v1/callEpisodeRankingDetail/drama" -Method 'GET' -Headers $headers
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
    "type": "hasharray",
    "result": {
        "contents": {
            "type": "episodeRanking",
            "content": {
                "id": "drama",
                "version": 1,
                "title": "ドラマ"
            },
            "thumbnailType": "horizontal",
            "contents": [
                {
                    "type": "episode",
                    "content": {
                        "id": "epxxx602mn",
                        "version": 5,
                        "title": "年忘れ、食の格闘技。カニの使いはあらたいへん。",
                        "endAt": 1673103599,
                        "broadcastDateLabel": "12月31日(土)放送分",
                        "isNHKContent": false,
                        "isSubtitle": false,
                        "ribbonID": 0,
                        "seriesTitle": "孤独のグルメ 大晦日スペシャル",
                        "isAvailable": true,
                        "broadcasterName": "テレビ東京",
                        "productionProviderName": "テレビ東京"
                    },
                    "rank": 1
                }
            ]
        }
    }
}
```

</details>
