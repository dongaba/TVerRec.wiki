## 概要

用途不明
どうやらこのAPIは廃止されたようです。

## メソッド

POST

## エンドポイント

`https://api.reproio.com/v1/internal/web/config`

## ヘッダ

特に設定不要

## パラメータ

| パラメータ  | 値               | 備考                                     |
| ----------- | ---------------- | ---------------------------------------- |
| token       | {platform_token} | トークン取得 API で取得したトークン      |
| sdk_version | 2.22.5           | 今後のバージョンアップで変更の可能性あり |

## サンプルコード

    $response = Invoke-RestMethod 'https://api.reproio.com/v1/internal/web/config?token=9d874736-ffc7-45f8-af06-97206734e2f5&sdk_version=2.22.5' -Method 'POST' -Headers $headers
    $response | ConvertTo-Json

## レスポンス

<details>
<summary>レスポンス例はこちら</summary>

    {
    	"insight": {
    		"activated": true,
    		"trackable": true,
    		"app_id": 8643,
    		"ip_address": "15.158.51.199",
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
    		],
    		[
    			"【ページ】ジャンル詳細",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/genres/\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】特集一覧",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/specials($|\\\\?)\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】特集詳細",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/specials/\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】タレント詳細",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/talents/\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】エピソード詳細",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/episodes/\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】ライブ配下",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/live\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】ライブ_スペシャルライブ",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/live/special/\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】ライブ_同時配信_DVR (追っかけ再生)",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/live/dvr/\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】ランキング配下",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/ranking\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】トピックス一覧",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/topics\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】番組表",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/program\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】検索",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/search\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】お知らせ一覧",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/info/notification\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】設定配下",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/config\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】設定_アカウント設定",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/config/account\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】設定_プライバシー管理",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/config/privacy\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】設定_視聴履歴",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/config/history\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】設定_メールマガジン",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/config/mailmagazine\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】設定_アプリ連携",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/config/apps\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】設定_ログアウト",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/config/logout\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】設定_よくある質問",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/faq\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】設定_アプリの使い方",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/howto\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】設定_利用規約",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/tos\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】設定_プライバシーポリシー",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/privacypolicy\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】設定_ライセンス",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/license\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】マイページ_お気に入り",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/mypage/fav\",\"operator\":\"u\"}]"
    		],
    		[
    			"【ページ】マイページ_後で見る",
    			"[{\"type\":\"url\",\"comparator\":\"match_regexp\",\"value\":\"tver.jp/mypage/later\",\"operator\":\"u\"}]"
    		]
    	],
    	"send_errors": true
    }

</details>
