番組をタグやキーワードで検索するためのAPIです。TVerRecのキーワードファイルで指定するタグは、[検索フィルタ取得API](#検索フィルタ取得api)と[タグ検索API](#タグ検索api)が関係します。

共通事項(ヘッダ・認証情報・レスポンスの形式)は[[TVer APIリファレンス]]の「共通事項」を参照してください。

**このページのAPI**

- [検索フィルタ取得API](#検索フィルタ取得api)
- [タグ検索API](#タグ検索api)
- [フリーワード検索API](#フリーワード検索api)

## 検索フィルタ取得API

TVerの検索ページ(https://tver.jp/search)に表示される検索フィルタの条件を取得します。主要なジャンルやTV局のタグが返却されるため、キーワードファイルで指定すれば検索結果と同等の番組をダウンロードできるはずです。ページに表示される検索フィルタは基本的にすべて取得できます。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://service-api.tver.jp/api/v1/callSearchFilter` |
| ヘッダ | 共通ヘッダ |
| 認証 | 不要 |

### パラメータ

なし。

### サンプルコード

```powershell
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://service-api.tver.jp/api/v1/callSearchFilter" -Method 'GET' -Headers $headers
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
                "id": "genre",
                "name": "ジャンル",
                "tags": [
                    {
                        "id": "drama",
                        "name": "ドラマ"
                    }
                ]
            }
        ],
        "suggestVersion": 1672606840
    }
}
```

</details>

## タグ検索API

TVerがコンテンツ管理に使用しているタグを指定して、番組を検索します。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://platform-api.tver.jp/service/api/v1/callTagSearch/{タグ}` |
| ヘッダ | 共通ヘッダ |
| 認証 | `platform_uid`・`platform_token` |

`{タグ}`には次のようなタグを指定できます。

| ジャンル | `{タグ}`に指定する値 |
| --- | --- |
| ドラマ | `drama` |
| バラエティ | `variety` |
| アニメ | `anime` |
| 報道・ドキュメンタリー | `news_documentary` |
| スポーツ | `sports` |
| その他 | `other` |

タグは他にもあり、[検索フィルタ取得API](#検索フィルタ取得api)で`tags`として取得できるフィルタ条件(`id`部分)などが指定できます。現状では、指定可能なタグの全数を調べる方法は見つけられていません。

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| パス | `{タグ}` | 上表のタグなど |  |

### サンプルコード

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v1/callTagSearch/drama?platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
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
                    "id": "ep7l4t7n52",
                    "version": 6,
                    "title": "第８話：塩っぱい焼きそばパン",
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
                "isLater": false
            }
        ],
        "filterKey": null,
        "resultCount": 948,
        "sortKey": "open_at",
        "tag": {
            "id": "drama",
            "name": "ドラマ"
        }
    }
}
```

</details>

## フリーワード検索API

フリーワードで番組を検索します。ただし、TVerの仕様からか検索の精度が低いことも多くあります。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | `https://platform-api.tver.jp/service/api/v2/callKeywordSearch` |
| ヘッダ | 共通ヘッダ |
| 認証 | `platform_uid`・`platform_token` |

※`v1/callKeywordSearch`も動作し、同じ形式の結果が返ります(TVerRecは`v2`を使用)。

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| クエリ | `keyword` | 任意の値 | [検索辞書](TVer-API-静的情報と映像再生#検索辞書)の用語は検索結果の精度が高め |

### サンプルコード

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v2/callKeywordSearch?keyword=%E3%83%89%E3%83%A9%E3%83%9E&platform_uid=$platformUID&platform_token=$platformToken" -Method 'GET' -Headers $headers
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
                    "id": "epjwpxlupw",
                    "version": 2,
                    "title": "ガイアの夜明けを“井桁弘恵”と見てみよう！ 【完全版】",
                    "endAt": 1685977199,
                    "broadcastDateLabel": "",
                    "isNHKContent": false,
                    "isSubtitle": false,
                    "ribbonID": 0,
                    "seriesTitle": "ガイアの夜明け",
                    "isAvailable": true,
                    "broadcasterName": "テレビ東京",
                    "productionProviderName": "テレビ東京"
                },
                "isLater": false,
                "score": 10
            }
        ],
        "filterKey": null,
        "keyword": "ガイアの夜明け",
        "resultCount": 11,
        "sortKey": "_score"
    }
}
```

</details>
