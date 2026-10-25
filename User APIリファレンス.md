## 概要

TVer の Web サイトが、ユーザーごとの情報(お気に入り、視聴履歴、おすすめなど)の取得・更新に使用している `user-api.tver.jp` の整理です。TVerRecでは使用していません。

内容は Web サイトのJavaScriptから抽出したパスを、呼び出して確認したものです。更新系(登録・解除など)は副作用があるため実行しておらず、メソッドは未確認です。

## 共通事項

- ベースURL: `https://user-api.tver.jp/user/api`
- ヘッダ: `x-tver-platform-type: web`
- クエリ: `platform_uid`、`platform_token`(ログイン済みの場合は`member_sid`)

## 確認できたAPI

| エンドポイント | メソッド | 内容 | 結果 |
| --- | --- | --- | --- |
| `v1/recommend_home` | GET | おすすめのホーム画面 | 匿名でも取得可(内容は`components`) |
| `v1/favorites/channels` | GET | お気に入りチャンネル一覧 | 匿名では`channels`が空 |

### おすすめホーム画面(v1/recommend_home)

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

    {
        "components": [
            {
                "componentID": "billboard.",
                "contents": [],
                "label": "BILLBOARD",
                "type": "billboard"
            }
        ]
    }

</details>

### お気に入りチャンネル(v1/favorites/channels)

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

    {
        "channels": [],
        "total_favorite_count": 0
    }

</details>

## 未確認(Webサイトの実装に存在)

| パス | 推測される内容(パス名より) | 確認結果 |
| --- | --- | --- |
| `v1/talents` | お気に入りタレントの一覧 | GETではパラメータ不足のエラー(必要なパラメータが未特定) |
| `v3/series` | お気に入りシリーズの一覧 | 同上 |
| `v1/user_statuses/batch` | お気に入り/いいね等のステータスの一括取得 | GETは不可(別のメソッドと思われる) |
| `v1/episodes` | エピソード関連 | 未確認 |
| `v1/episodes/{episode_id}/next_episodes` | 次のエピソード | 未確認 |
| `v1/episodes/{id}/good` | エピソードの「いいね」 | 未確認(更新系) |
| `v1/episodes/{id}/watchlist` | あとで見る | 未確認(更新系) |
| `v1/series/{id}/favorite`、`v1/talents/{talent_id}/favorite`、`v1/channels/{url_key}/favorite` | お気に入りの登録・解除 | 未確認(更新系) |
| `v1/channels/{url_key}` | チャンネルの情報 | 未確認 |
| `v3/watched_episodes/{episode_id}` | 視聴履歴 | 未確認(ホストは`tver_service_user_api_endpoint`) |
