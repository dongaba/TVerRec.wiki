## 概要

TVer の Web サイトは、起動時に `https://s.tver.jp/setting.js` を読み込み、`window.TVerSettings` という設定オブジェクトから各APIのホストを取得しています。この内容から、TVerが使用しているホストを把握できます。

## ホスト一覧

| 設定キー | ホスト |
| --- | --- |
| `facade_api_endpoint` | `https://fpfacade-api.tver.jp` |
| `tver_service_api_endpoint` | `https://service-api.tver.jp` |
| `echo_api_endpoint` | `https://ce-api.tver.jp` |
| `analytics_api_endpoint` | `https://m-tag.tver.jp` |
| `tver_service_user_api_endpoint` | `https://user-api.tver.jp` |
| `platform_api_endpoint` | `https://platform-api.tver.jp` |
| `tver_service_internal_api_endpoint` | `https://service-api.in-tver.jp` |
| `tver_service_static_endpoint` | `https://statics.tver.jp` |
| `tver_service_contents_api_endpoint` | `https://contents-api.tver.jp` |
| `catalog_api_endpoint` | `https://catalog.ovp.tver.jp` |
| `bridge_api_endpoint` | `https://bridge-sdk.tver.jp` |
| `sync_api_endpoint` | `https://s-tag.tver.jp` |
| `platform_internal_api_endpoint` | `https://platform-api.in-tver.jp` |
| `member_internal_api_endpoint` | `https://member-api.in-tver.jp` |
| `member_api_endpoint` | `https://member-api.tver.jp` |
| `tver_service_ads_api_endpoint` | `https://service-ads-api.tver.jp` |
| `tver_service_image_cdn_endpoint` | `https://image-cdn.tver.jp` |

`version`は`v2.0.0`でした。`acl_domains`には`cassette.tver.jp`, `settings.tver.jp`, `tver.jp`, `rio-production.tver.jp`, `help.tver.jp`, `delete-account.tver.jp`, `cast.tver.jp`, `tversdk-demo.in-tver.jp`が含まれます。

## 関連ページ

- [[Contents APIリファレンス]](`tver_service_contents_api_endpoint`)
- [[User APIリファレンス]](`tver_service_user_api_endpoint`)
- [[トークン取得API]]、[[ホーム画面取得API]]など(`platform_api_endpoint`)
- [[特集取得API]]など(`tver_service_api_endpoint`)
- [[ログインAPI]](`member_api_endpoint`)
- [[番組説明]](`tver_service_static_endpoint`)
