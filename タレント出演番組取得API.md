## 概要

エピソード ID を使って番組に出演しているタレントの情報を取得することがが可能。

## メソッド

GET

## エンドポイント

`https://platform-api.tver.jp/service/api/v1/callTalentEpisode/{タレントID}`

{タレント ID}には`t`で始まる 7 文字のタレント ID を指定します。

## ヘッダ

| パラメータ           | 値  | 備考 |
| -------------------- | --- | ---- |
| x-tver-platform-type | web |      |

## パラメータ

| パラメータ       | 値               | 備考                                |
| ---------------- | ---------------- | ----------------------------------- |
| platform_uid     | {platform_uid}   | トークン取得 API で取得した UID     |
| toplatform_token | {platform_token} | トークン取得 API で取得したトークン |

## サンプルコード

    $headers = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
    $headers.Add("x-tver-platform-type", " web")
    $response = Invoke-RestMethod 'https://platform-api.tver.jp/service/api/v1/callTalentEpisode/t00fe57?platform_uid=ab41d3b879c0464d82b50f08f4001bb5d51a&platform_token=n0ts0n8ybf0vlouyp3ld8q0mk67jgfzvt811tp0t&require_data=later' -Method 'GET' -Headers $headers
    $response | ConvertTo-Json

## レスポンス

<details>
<summary>レスポンス例はこちら</summary>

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
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0yc6uwcl",
    					"version": 5,
    					"title": "豪華芸能人が初詣スポット＆冬の人気観光地へ【妻夫木聡・松下奈緒編】",
    					"endAt": 1673776740,
    					"broadcastDateLabel": "1月2日(月)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "バナナマンのせっかくグルメ!!",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 215751,
    				"endAt": 1673776740
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep1q09wz3i",
    					"version": 8,
    					"title": "第1話 ビシビシいくわよ､覚悟しなさい!女性教師vs草食系男子",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おひとりさま",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 7574,
    				"endAt": 1673179140
    			},
    			{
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
    				},
    				"isLater": false,
    				"favoriteCount": 201914,
    				"endAt": 1673013239
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5mc9za3k",
    					"version": 6,
    					"title": "最終話 感動の最終回のはずが…究極の格差恋愛の行方は?",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おひとりさま",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 7574,
    				"endAt": 1673179140
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep73w2xk6k",
    					"version": 7,
    					"title": "スシローvs超一流寿司職人 【サイドメニュー】",
    					"endAt": 1673690340,
    					"broadcastDateLabel": "1月1日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ジョブチューン ～アノ職業のヒミツぶっちゃけます!",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 114257,
    				"endAt": 1673690340
    			},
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
    				"type": "episode",
    				"content": {
    					"id": "ep8pok2930",
    					"version": 7,
    					"title": "第2話 この島で医者よりも大切なもの…それは",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "本日も晴れ｡異状なし",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 2517,
    				"endAt": 1673179140
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep95khttbi",
    					"version": 7,
    					"title": "第2話 ｢ずっと好きだったよ…せつない初恋に衝撃のゆくえ｣",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2008年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "恋空",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 17387,
    				"endAt": 1673179140
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9dv0dlmf",
    					"version": 10,
    					"title": "第2話 私だって守られたい!",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おひとりさま",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 7574,
    				"endAt": 1673179140
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9ometbdc",
    					"version": 6,
    					"title": "#1 太陽に嫌われた少女…月夜がくれた奇跡",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "タイヨウのうた",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 25033,
    				"endAt": 1673179140
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epa77sa5cl",
    					"version": 11,
    					"title": "#10 絶唱",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "タイヨウのうた",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 25033,
    				"endAt": 1673179140
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epbv25hmxo",
    					"version": 7,
    					"title": "湊かなえ×TBS ドラマ特別企画原作 ｢往復書簡～十五年後の補習｣",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "湊かなえ原作 ｢往復書簡～十五年後の補習｣",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 16029,
    				"endAt": 1673179140
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epe31i20tc",
    					"version": 6,
    					"title": "第1話 ｢2500万人が涙した真実のラブストーリー!切ない純愛…｣",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2008年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "恋空",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 17387,
    				"endAt": 1673179140
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ephpqn2a3s",
    					"version": 7,
    					"title": "ローソンvs超一流スイーツ職人",
    					"endAt": 1673690340,
    					"broadcastDateLabel": "1月1日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ジョブチューン ～アノ職業のヒミツぶっちゃけます!",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 114257,
    				"endAt": 1673690340
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epi61v7f3c",
    					"version": 6,
    					"title": "#2 月夜の告白…忘れられない初恋",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "タイヨウのうた",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 25033,
    				"endAt": 1673179140
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkv0gjze6",
    					"version": 8,
    					"title": "第8話 島が死んでしまう!?最後の民宿､炎上!!",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "本日も晴れ｡異状なし",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 2517,
    				"endAt": 1672844340
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmi2joo5g",
    					"version": 7,
    					"title": "最終話 40年前の悲劇…そして輝く未来へ",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "本日も晴れ｡異状なし",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 2517,
    				"endAt": 1673179140
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmlffyey3",
    					"version": 6,
    					"title": "第9話 年の差恋愛 最終章!草食系男子vs元彼&元見合い相手",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おひとりさま",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 7574,
    				"endAt": 1672844340
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epu5nbt0k5",
    					"version": 8,
    					"title": "最終話 ｢私は今でも空に恋をしています…｣",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2008年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "恋空",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 17387,
    				"endAt": 1673179140
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epuawggzro",
    					"version": 7,
    					"title": "スシローvs超一流寿司職人 【寿司】",
    					"endAt": 1673690340,
    					"broadcastDateLabel": "1月1日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ジョブチューン ～アノ職業のヒミツぶっちゃけます!",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 114257,
    				"endAt": 1673690340
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epwueul4is",
    					"version": 7,
    					"title": "第1話 日本最南端の離島にやってきた駐在さんの熱血全力奮闘記",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "本日も晴れ｡異状なし",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 2517,
    				"endAt": 1673179140
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epz3aktn78",
    					"version": 8,
    					"title": "#9 忍び寄る運命の影",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "タイヨウのうた",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false,
    				"favoriteCount": 25033,
    				"endAt": 1673179140
    			}
    		]
    	}
    }

</details>
