TVerRecは、TVerのAPIを呼び出すことで番組の一覧や情報を取得しています。
このページと配下のページでは、分かっている範囲のTVerのAPI(およびいくつかの静的情報取得URL)を整理します。
私一人で解析できるAPIには限りがあるので、ご協力いただける方は更新・追記をお願いします。

## TVerの番組データ構造

TVerの番組データは以下のような階層構造で管理されています。

```text
シリーズ
  └シーズン
      └エピソード
          └タレント
```

相棒を例に説明すると以下のようになります。

- シリーズ : 相棒
- シーズン : season21、season20、season19 など
- エピソード : 第 1 話、第 2 話、第 3 話など
- タレント : 水谷豊、寺脇康文など

シリーズ、シーズン、エピソード、タレントはそれぞれ固有の ID を持っており、TVerRec では便宜上それらをシリーズ ID、シーズン ID、エピソード ID、タレント ID と定義し、番組のダウンロードを行う際のキーワードファイルで使用しています。

また、それぞれの番組は以下のようなメタデータを持っており、メタデータの一部はタグとしても設定されているため、タグを使って番組を検索することができます。

- ジャンル
- 放送局
- 放送日
- 配信開始日時
- 配信終了日
- 字幕提供の有無
- などなど

かつては使用可能なタグを一覧取得することができましたが、現在は主要なタグしか取得することができません。
過去に取得したタグの一覧は同梱する`keyword.sample.conf`に記載されています。

以降のページに挙げるAPIは、上記のシリーズ ID、シーズン ID、エピソード ID、タレント ID、タグ等を駆使して番組の一覧を取得することや出演タレントを取得するために使用することができます。

## 目的から探す

| 持っているもの・やりたいこと | 使うAPI |
| --- | --- |
| シリーズID | [シリーズ情報取得API](TVer-API-番組情報#シリーズ情報取得api)、[シリーズからシーズン取得API](TVer-API-番組情報#シリーズからシーズン取得api)、[シリーズ説明](TVer-API-静的情報と映像再生#シリーズ説明) |
| シーズンID | [シーズンからエピソード取得API](TVer-API-番組情報#シーズンからエピソード取得api) |
| エピソードID | [番組情報取得API](TVer-API-番組情報#番組情報取得api)、[番組説明](TVer-API-静的情報と映像再生#番組説明)、[番組出演タレント取得API](TVer-API-番組情報#番組出演タレント取得api)、[映像再生情報取得](TVer-API-静的情報と映像再生#映像再生情報取得) |
| タレントID | [タレント情報取得API](TVer-API-番組情報#タレント情報取得api)、[タレント出演番組取得API](TVer-API-番組情報#タレント出演番組取得api) |
| タグ・ジャンル | [タグ検索API](TVer-API-検索#タグ検索api)、[検索フィルタ取得API](TVer-API-検索#検索フィルタ取得api) |
| キーワード | [フリーワード検索API](TVer-API-検索#フリーワード検索api)、[検索辞書](TVer-API-静的情報と映像再生#検索辞書) |
| 新着・配信終了間近・ランキング | [新着取得API](TVer-API-エピソード一覧#新着取得api)、[まもなく配信終了取得API](TVer-API-エピソード一覧#まもなく配信終了取得api)、[総合ランキング取得API](TVer-API-エピソード一覧#総合ランキング取得api)、[ジャンル別ランキング取得API](TVer-API-エピソード一覧#ジャンル別ランキング取得api) |
| ホーム画面・特集 | [ホーム画面取得API](TVer-API-ホームと特集#ホーム画面取得api)、[カテゴリホーム取得API](TVer-API-ホームと特集#カテゴリホーム取得api)、[特集取得API](TVer-API-ホームと特集#特集取得api) |
| マイページ(あとで見る・お気に入りなど) | [マイページ取得API](TVer-API-認証とマイページ#マイページ取得api) |

## 共通事項

### ホスト

TVerのWebサイトは、起動時に`https://s.tver.jp/setting.js`を読み込み、`window.TVerSettings`という設定オブジェクトから各APIのホストを取得しています。この内容から、TVerが使用しているホストを把握できます。

| 設定キー | ホスト | 用途(このWikiで扱うもの) |
| --- | --- | --- |
| `platform_api_endpoint` | `https://platform-api.tver.jp` | 旧世代API(トークン・ホーム・検索・番組情報など) |
| `tver_service_api_endpoint` | `https://service-api.tver.jp` | 旧世代API(新着・ランキング・特集・検索フィルタ) |
| `tver_service_static_endpoint` | `https://statics.tver.jp` | 静的情報(番組説明・シリーズ説明・検索辞書など) |
| `member_api_endpoint` | `https://member-api.tver.jp` | ログイン、ログイン済みのマイページ |
| `tver_service_contents_api_endpoint` | `https://contents-api.tver.jp` | 新世代API([[Contents APIリファレンス]]) |
| `tver_service_user_api_endpoint` | `https://user-api.tver.jp` | 新世代API([[User APIリファレンス]]) |
| `facade_api_endpoint` | `https://fpfacade-api.tver.jp` |  |
| `echo_api_endpoint` | `https://ce-api.tver.jp` |  |
| `analytics_api_endpoint` | `https://m-tag.tver.jp` |  |
| `tver_service_internal_api_endpoint` | `https://service-api.in-tver.jp` |  |
| `catalog_api_endpoint` | `https://catalog.ovp.tver.jp` |  |
| `bridge_api_endpoint` | `https://bridge-sdk.tver.jp` |  |
| `sync_api_endpoint` | `https://s-tag.tver.jp` |  |
| `platform_internal_api_endpoint` | `https://platform-api.in-tver.jp` |  |
| `member_internal_api_endpoint` | `https://member-api.in-tver.jp` |  |
| `tver_service_ads_api_endpoint` | `https://service-ads-api.tver.jp` |  |
| `tver_service_image_cdn_endpoint` | `https://image-cdn.tver.jp` |  |

`version`は`v2.0.0`でした。`acl_domains`には`cassette.tver.jp`, `settings.tver.jp`, `tver.jp`, `rio-production.tver.jp`, `help.tver.jp`, `delete-account.tver.jp`, `cast.tver.jp`, `tversdk-demo.in-tver.jp`が含まれます。

### 共通ヘッダ

`platform-api.tver.jp`、`service-api.tver.jp`、`member-api.tver.jp`、`contents-api.tver.jp`、`user-api.tver.jp`のAPIでは、次のヘッダが必要です。`statics.tver.jp`の静的情報には不要です。

| ヘッダ | 値 |
| --- | --- |
| `x-tver-platform-type` | `web` |

### 認証情報

APIによっては認証情報が必要です。各ページのサンプルコードでは、次の変数に値が入っているものとしています。

| 変数 | 内容 | 取得方法 |
| --- | --- | --- |
| `$platformUID`、`$platformToken` | 匿名利用の認証情報。クエリに`platform_uid`・`platform_token`として付ける | [トークン取得API](TVer-API-認証とマイページ#トークン取得api) |
| `$memberSID` | TVer IDでログインしたセッション。クエリに`member_sid`として付ける | [[platform_uid、platform_token、member_sidの取得]] |

### レスポンスの形式

旧世代API(`platform-api`・`service-api`・`member-api`)のレスポンスは次の形式のJSONで、取得したい内容は`result`に入ります。`type`には`hash`や`hasharray`が入ります。
新世代API(`contents-api`・`user-api`)は形式が異なります。各ページを参照してください。

```json
{
    "api_version": "",
    "code": 0,
    "message": "",
    "type": "hash",
    "result": {}
}
```

レスポンス例は、配列は種別ごとの先頭1要素のみ、長い文字列は省略して掲載しています。

## 旧世代のAPI

`platform-api.tver.jp`・`service-api.tver.jp`・`statics.tver.jp`などで提供されているAPIです。機能ごとに次のページへまとめています。

### [[TVer API 認証とマイページ]]

認証情報の発行とログイン、マイページ。

| API | 取得できる情報 | 認証 |
| --- | --- | --- |
| [トークン取得API](TVer-API-認証とマイページ#トークン取得api) | `platform_uid`・`platform_token`の発行 | 不要 |
| [ログインAPI](TVer-API-認証とマイページ#ログインapi) | TVer IDでのログイン(`member_sid`の取得) | `platform_uid`(ボディ) |
| [マイページ取得API](TVer-API-認証とマイページ#マイページ取得api) | あとで見る・続きから見る・お気に入り・マイリスト | `member_sid`、または`platform_uid`・`platform_token` |

### [[TVer API エピソード一覧]]

新着・配信終了間近・ランキングのエピソード一覧。

| API | 取得できる情報 | 認証 |
| --- | --- | --- |
| [新着取得API](TVer-API-エピソード一覧#新着取得api) | 新着エピソード(ジャンル別) | 不要 |
| [まもなく配信終了取得API](TVer-API-エピソード一覧#まもなく配信終了取得api) | まもなく配信終了するエピソード(ジャンル別) | 不要 |
| [総合ランキング取得API](TVer-API-エピソード一覧#総合ランキング取得api) | 総合ランキングのエピソード | 不要 |
| [ジャンル別ランキング取得API](TVer-API-エピソード一覧#ジャンル別ランキング取得api) | ジャンル別ランキングのエピソード | 不要 |

### [[TVer API 検索]]

タグ・キーワードによる検索。

| API | 取得できる情報 | 認証 |
| --- | --- | --- |
| [検索フィルタ取得API](TVer-API-検索#検索フィルタ取得api) | 検索フィルタ(主要なジャンル・TV局などのタグ) | 不要 |
| [タグ検索API](TVer-API-検索#タグ検索api) | タグに該当するエピソード | `platform_uid`・`platform_token` |
| [フリーワード検索API](TVer-API-検索#フリーワード検索api) | キーワードに該当するエピソード | `platform_uid`・`platform_token` |

### [[TVer API ホームと特集]]

ホーム画面・カテゴリ・特集。

| API | 取得できる情報 | 認証 |
| --- | --- | --- |
| [ホーム画面取得API](TVer-API-ホームと特集#ホーム画面取得api) | ホーム画面のコンテンツ | `platform_uid`・`platform_token` |
| [カテゴリホーム取得API](TVer-API-ホームと特集#カテゴリホーム取得api) | カテゴリ(ジャンル)ごとのホーム画面のコンテンツ | `platform_uid`・`platform_token` |
| [特集取得API](TVer-API-ホームと特集#特集取得api) | 特集(特集メイン)の一覧 | 不要 |
| [特集コンテンツ取得API](TVer-API-ホームと特集#特集コンテンツ取得api) | 特集メインに含まれる特集サブの一覧 | `platform_uid`・`platform_token` |
| [特集詳細取得API](TVer-API-ホームと特集#特集詳細取得api) | 特集サブに含まれるエピソード等 | `platform_uid`・`platform_token` |

### [[TVer API 番組情報]]

シリーズ・シーズン・エピソード・タレントの情報。

| API | 取得できる情報 | 認証 |
| --- | --- | --- |
| [シリーズ情報取得API](TVer-API-番組情報#シリーズ情報取得api) | シリーズの情報 | `platform_uid`・`platform_token` |
| [シリーズからシーズン取得API](TVer-API-番組情報#シリーズからシーズン取得api) | シリーズに含まれるシーズンの一覧 | `platform_uid`・`platform_token` |
| [シーズンからエピソード取得API](TVer-API-番組情報#シーズンからエピソード取得api) | シーズンに含まれるエピソードの一覧 | `platform_uid`・`platform_token` |
| [番組情報取得API](TVer-API-番組情報#番組情報取得api) | エピソードの情報(シリーズ・シーズンの情報を含む) | `platform_uid`・`platform_token` |
| [番組出演タレント取得API](TVer-API-番組情報#番組出演タレント取得api) | エピソードに出演するタレントの情報 | `platform_uid`・`platform_token` |
| [タレント情報取得API](TVer-API-番組情報#タレント情報取得api) | タレントの情報 | `platform_uid`・`platform_token` |
| [タレント出演番組取得API](TVer-API-番組情報#タレント出演番組取得api) | タレントが出演するエピソードの一覧 | `platform_uid`・`platform_token` |

### [[TVer API 静的情報と映像再生]]

静的な情報と、映像再生のための情報。

| API | 取得できる情報 | 認証 |
| --- | --- | --- |
| [シリーズ説明](TVer-API-静的情報と映像再生#シリーズ説明) | シリーズの説明・オフィシャルサイト | 不要 |
| [番組説明](TVer-API-静的情報と映像再生#番組説明) | エピソードの説明・エピソード番号 | 不要 |
| [検索辞書](TVer-API-静的情報と映像再生#検索辞書) | 検索用の辞書(主要なシリーズ名と読み) | 不要 |
| [サイトマップ](TVer-API-静的情報と映像再生#サイトマップ) | TVerのコンテンツへのリンク一覧(XML) | 不要 |
| [映像再生情報取得](TVer-API-静的情報と映像再生#映像再生情報取得) | 映像(M3U8)のURLを得るまでの流れ | 不要 |

## 新世代のAPI

TVerのWebサイトが現在使用している`contents-api.tver.jp`・`user-api.tver.jp`のAPIです。TVerRecはまだ使用していません。

- [[Contents APIリファレンス]]
- [[User APIリファレンス]]

## 廃止されたAPI

### 設定取得API

用途不明。このAPIは廃止されたようです。

| 項目 | 内容 |
| --- | --- |
| メソッド | `POST` |
| エンドポイント | `https://api.reproio.com/v1/internal/web/config` |
| ヘッダ | 不要 |
| 認証 | 不要(`token`をクエリに指定) |

#### パラメータ

| 種別 | 名前 | 値 | 備考 |
| --- | --- | --- | --- |
| クエリ | `token` | `{platform_token}` | [トークン取得API](TVer-API-認証とマイページ#トークン取得api)で取得したトークン |
| クエリ | `sdk_version` | `2.22.5` | 今後のバージョンアップで変更の可能性あり |

#### サンプルコード

```powershell
$response = Invoke-RestMethod 'https://api.reproio.com/v1/internal/web/config?token=9d874736-ffc7-45f8-af06-97206734e2f5&sdk_version=2.22.5' -Method 'POST'
$response | ConvertTo-Json -Depth 10
```

#### レスポンス

<details>
<summary>レスポンス例はこちら</summary>

配列は種別ごとの先頭1要素のみ、長い文字列は省略して掲載しています。

```json
{
    "insight": {
        "activated": true,
        "trackable": true,
        "app_id": 8643,
        "ip_address": "192.0.2.1",
        "id": 8639,
        "data_upload_interval": 3000,
        "reconfigure_interval": 180000,
        "silver_egg": {
            "domain": null,
            "merchant_id": null
        }
    },
    "responded_at": 1672544972,
    "tracking_rules": [
        [
            "【ページ】HOME",
            "[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/($|\\\\?)\",\"operator\":\"u\"}]"
        ],
        [
            "【ページ】シリーズ詳細",
            "[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/series/\",\"operator\":\"u\"}]"
        ],
        [
            "【ページ】タグ詳細",
            "[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/tags/\",\"operator\":\"u\"}]"
        ]
    ],
    "send_errors": true
}
```

</details>
