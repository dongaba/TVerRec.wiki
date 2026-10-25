認証情報の取得と、それを使ったマイページ情報の取得に関するAPIです。

TVerのAPIを呼び出すための認証情報には2種類あります。

| 利用形態 | 認証情報 | 取得方法 |
| --- | --- | --- |
| 匿名(TVer IDを使わない) | `platform_uid`、`platform_token` | [トークン取得API](#トークン取得api)で発行する |
| TVer IDでログイン | `member_sid` | ブラウザから取り出す([[platform_uid、platform_token、member_sidの取得]]) |

[ログインAPI](#ログインapi)でも`member_sid`を取得できますが、reCAPTCHAが必須のため自動化には向きません。

共通事項(ヘッダ・認証情報・レスポンスの形式)は[[TVer APIリファレンス]]の「共通事項」を参照してください。

**このページのAPI**

- [トークン取得API](#トークン取得api)
- [ログインAPI](#ログインapi)
- [マイページ取得API](#マイページ取得api)

## トークン取得API

他のAPIの呼び出しに必要な`platform_uid`と`platform_token`を取得します。呼び出すたびに新しい`platform_uid`と`platform_token`が発行されます。取得した値は数カ月間は継続して使用できるようです。

| 項目 | 内容 |
| --- | --- |
| メソッド | `POST` |
| エンドポイント | `https://platform-api.tver.jp/v2/api/platform_users/browser/create` |
| ヘッダ | `Content-Type: application/x-www-form-urlencoded` |
| 認証 | 不要 |

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| ボディ | `device_type` | `pc` | サンプルコードで指定している値 |

### サンプルコード

```powershell
$headers = @{ 'Content-Type' = 'application/x-www-form-urlencoded' }
$body = "device_type=pc"
$response = Invoke-RestMethod "https://platform-api.tver.jp/v2/api/platform_users/browser/create" -Method 'POST' -Headers $headers -Body $body
$platformUID = $response.result.platform_uid
$platformToken = $response.result.platform_token
```

### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

IDやトークンはダミーの値に置き換えています。

```json
{
    "api_version": "v2",
    "code": 0,
    "message": "",
    "type": "hash",
    "result": {
        "platform_uid": "0123456789abcdef0123456789abcdef0123",
        "platform_ad_uuid": "00000000-0000-0000-0000-000000000000",
        "platform_token": "0123456789abcdefghijklmnopqrstuvwxyz0123",
        "browser_id": "0123456789abcdefghijklmnopqrstuvwxyz",
        "device_type": "pc",
        "agreement_version": ""
    }
}
```

</details>

## ログインAPI

TVer ID(メールアドレス/パスワード)でログインし、ログイン済みセッション(`member_sid`)を取得するためのAPIです。

**TVerRec本体では使用していません。** ログインにはreCAPTCHAのトークン(`recaptcha_token`)が必須で、ブラウザ上でのみ発行できるため、スクリプトのみで自動ログインすることは困難です。そのため、`member_sid`はブラウザから取り出して設定する方式を採っています([[platform_uid、platform_token、member_sidの取得]]参照)。

| 項目 | 内容 |
| --- | --- |
| メソッド | `POST` |
| エンドポイント | `https://member-api.tver.jp/v2/api/members/login` |
| ヘッダ | `Content-Type: application/x-www-form-urlencoded` |
| 認証 | `platform_uid`(ボディに指定) |

同一セッションのCookie(`tversdk.plfProfiles_ce`、`tversdk.plfBrowserID_ce`、`tversdk.plfDeviceType_ce`、`iuid`など)が事前に設定されていることを想定した流れになっています。これらは`ce-api.tver.jp/echo`と`ic.tver.jp/dmgr`へのアクセスで設定されます。

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| ボディ | `email` | TVer IDのメールアドレス |  |
| ボディ | `password` | TVer IDのパスワード |  |
| ボディ | `platform_uid` | `{platform_uid}` | [トークン取得API](#トークン取得api)で取得したUID |
| ボディ | `save_session` | `true` / `false` | ログイン状態を保存するか |
| ボディ | `recaptcha_action` | `login` |  |
| ボディ | `recaptcha_token` | `{reCAPTCHAトークン}` | ブラウザでreCAPTCHAを通して取得する必要がある |

### サンプルコード

```powershell
# $platformUID はトークン取得APIで取得した値
$body = @{
    email = "{メールアドレス}"
    password = "{パスワード}"
    platform_uid = $platformUID
    save_session = "false"
    recaptcha_action = "login"
    recaptcha_token = "{reCAPTCHAトークン}"
}
Invoke-RestMethod "https://member-api.tver.jp/v2/api/members/login" -Method POST -Body $body -ContentType "application/x-www-form-urlencoded" -WebSession $session
```

### レスポンス

レスポンスは未確認です。

## マイページ取得API

TVerのマイページ(あとで見る/続きから見る/お気に入り/マイリスト)に表示されるコンテンツを取得します。

TVer IDにログインしている場合は`member_sid`を、ログインしていない場合は`platform_uid`と`platform_token`を指定します。未ログイン(匿名)の場合は登録内容が無いため、`contents`は空になります。

| 項目 | 内容 |
| --- | --- |
| メソッド | `GET` |
| エンドポイント | 下表のとおり |
| ヘッダ | 共通ヘッダ |
| 認証 | `member_sid`(ログイン時)、または`platform_uid`・`platform_token`(未ログイン時) |

**エンドポイント**

| 内容 | エンドポイント | `require_data` |
| --- | --- | --- |
| あとで見る | `https://{ホスト}/service/api/v2/callMyLater` | `later` |
| 続きから見る | `https://{ホスト}/service/api/v2/callMyResume` | `resume` |
| お気に入り(シリーズ・タレント・特集) | `https://{ホスト}/service/api/v2/callMyFavorite` | `mylist` |
| マイリスト(お気に入りの新着エピソード) | `https://{ホスト}/service/api/v2/callMylistDetail/{UNIXタイム}` | `mylist` |

- ログイン済み: `{ホスト}`は`member-api.tver.jp`
- 未ログイン: `{ホスト}`は`platform-api.tver.jp`
- `callMylistDetail`の末尾にはUNIXタイム(現在時刻の秒)を指定します。

### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| クエリ | `member_sid` | `{member_sid}` | ログイン時のみ。「`.`(ドット)」を含む約100文字の文字列で、全体を指定する。取得方法は[[platform_uid、platform_token、member_sidの取得]]を参照 |
| クエリ | `platform_uid` | `{platform_uid}` | 未ログイン時のみ。[トークン取得API](#トークン取得api)で取得したUID |
| クエリ | `platform_token` | `{platform_token}` | 未ログイン時のみ。[トークン取得API](#トークン取得api)で取得したトークン |
| クエリ | `require_data` | 上表の値 | 取得する内容の種別。TVerのWebサイトは`callMyLater`に`later,resume`(コンマ区切りで複数指定。URLエンコードすると`later%2Cresume`)を指定している |
| クエリ | `sort_key` | `created_at`など | 並び順。TVerのWebサイトは`created_at`を指定している(省略可) |

### サンプルコード

ログイン済みの場合:

```powershell
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://member-api.tver.jp/service/api/v2/callMyLater?member_sid=$memberSID&require_data=later" -Method 'GET' -Headers $headers
$response | ConvertTo-Json -Depth 10
```

未ログインの場合:

```powershell
# $platformUID / $platformToken はトークン取得APIで取得した値
$headers = @{ 'x-tver-platform-type' = 'web' }
$response = Invoke-RestMethod "https://platform-api.tver.jp/service/api/v2/callMyLater?platform_uid=$platformUID&platform_token=$platformToken&require_data=later" -Method 'GET' -Headers $headers
$response | ConvertTo-Json -Depth 10
```

### レスポンス

あとで見る(`callMyLater`)・続きから見る(`callMyResume`)・マイリスト(`callMylistDetail`)の`contents`には`type`が`episode`の要素が並び、続きから見る/マイリストの要素には視聴位置(`resume`)も含まれます。お気に入り(`callMyFavorite`)の`contents`には`type`が`series`、`talent`、`specialMain`の要素が並びます。

<details>
<summary>あとで見る・続きから見る(callMyLater / callMyResume)のレスポンス例はこちら</summary>

登録内容が無い場合は`contents`が空の配列になります。ID、タイトル、サムネイルは例に置き換えています。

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
```

</details>

<details>
<summary>お気に入り(callMyFavorite)のレスポンス例はこちら</summary>

`contents`の各種別の先頭1件のみ掲載しています。`counts`は種別ごとの登録数です。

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
```

</details>

<details>
<summary>マイリスト(callMylistDetail)のレスポンス例はこちら</summary>

`contents`は先頭1件のみ掲載しています。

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
```

</details>
