## TVer API について

TVerRec は TVer の API を呼び出すことで番組の一覧や情報を取得しています。  
このページでは分かっている範囲で TVer の API (及びいくつかの静的情報取得 URL)のリファレンスを整理します。  
私一人で解析できる API には限りがあるので、ご協力いただける方は更新・追記をお願いします。

# API の種別による分類

## トークンが不要な API

- `https://platform-api.tver.jp/v2/api/platform_users/browser/create`[[トークン取得API]]
- `https://platform-api.tver.jp/service/api/v1/callTagSearch`[[タグ検索API]]
- `https://service-api.tver.jp/api/v1/callSearchFilter`[[検索フィルタ取得API]]
- `https://service-api.tver.jp/api/v1/callSpecial`[[特集取得API]]
- `https://service-api.tver.jp/api/v1/callNewerDetail`[[新着取得API]]
- `https://service-api.tver.jp/api/v1/callEnderDetail`[[まもなく配信終了取得API]]
- `https://service-api.tver.jp/api/v1/callEpisodeRanking`[[総合ランキング取得API]]
- `https://service-api.tver.jp/api/v1/callEpisodeRankingDetail`[[ジャンル別ランキング取得API]]

## トークンが必要な API

- `https://platform-api.tver.jp/service/api/v1/callHome`[[ホーム画面取得API]]
- `https://platform-api.tver.jp/service/api/v1/callSeries`[[シリーズ情報取得API]]
- `https://platform-api.tver.jp/service/api/v1/callSeriesSeasons`[[シリーズからシーズン取得API]]
- `https://platform-api.tver.jp/service/api/v1/callSeasonEpisodes`[[シーズンからエピソード取得API]]
- `https://platform-api.tver.jp/service/api/v1/callEpisode`[[番組情報取得API]]
- `https://platform-api.tver.jp/service/api/v1/callEpisodeTalent`[[番組出演タレント取得API]]
- `https://platform-api.tver.jp/service/api/v1/callTalent`[[タレント情報取得API]]
- `https://platform-api.tver.jp/service/api/v1/callTalentEpisode`[[タレント出演番組取得API]]
- `https://api.reproio.com/v1/internal/web/config`[[設定取得API]]

## 静的な情報取得

- `https://statics.tver.jp/content/series`[[シリーズ説明]]
- `https://statics.tver.jp/content/episode`[[番組説明]]
- `https://statics.tver.jp/content/suggest`[[検索辞書]]
- `https://tver.jp/sitemap.xml`[[サイトマップ]]

# 取得できる情報種別による分類

## シリーズ

- `https://platform-api.tver.jp/service/api/v1/callSeries`[[シリーズ情報取得API]]
- `https://statics.tver.jp/content/series`[[シリーズ説明]]

## シーズン

- `https://platform-api.tver.jp/service/api/v1/callSeriesSeasons`[[シリーズからシーズン取得API]]

## エピソード

- `https://service-api.tver.jp/api/v1/callNewerDetail`[[新着取得API]]
- `https://service-api.tver.jp/api/v1/callEnderDetail`[[まもなく配信終了取得API]]
- `https://service-api.tver.jp/api/v1/callEpisodeRanking`[[総合ランキング取得API]]
- `https://service-api.tver.jp/api/v1/callEpisodeRankingDetail`[[ジャンル別ランキング取得API]]
- `https://platform-api.tver.jp/service/api/v1/callTagSearch`[[タグ検索API]]
- `https://platform-api.tver.jp/service/api/v1/callSeasonEpisodes`[[シーズンからエピソード取得API]]
- `https://platform-api.tver.jp/service/api/v1/callTalentEpisode`[[タレント出演番組取得API]]
- `https://platform-api.tver.jp/service/api/v1/callEpisode`[[番組情報取得API]]
- `https://statics.tver.jp/content/episode`[[番組説明]]

## タレント

- `https://platform-api.tver.jp/service/api/v1/callEpisodeTalent`[[番組出演タレント取得API]]
- `https://platform-api.tver.jp/service/api/v1/callTalent`[[タレント情報取得API]]

## トークン

- `https://platform-api.tver.jp/v2/api/platform_users/browser/create`[[トークン取得API]]

## タグ

- `https://service-api.tver.jp/api/v1/callSearchFilter`[[検索フィルタ取得API]]

## その他
- `https://service-api.tver.jp/api/v1/callSpecial`[[特集取得API]]
- `https://platform-api.tver.jp/service/api/v1/callHome`[[ホーム画面取得API]]
- `https://api.reproio.com/v1/internal/web/config`[[設定取得API]]
- `https://statics.tver.jp/content/suggest`[[検索辞書]]
- `https://tver.jp/sitemap.xml`[[サイトマップ]]
