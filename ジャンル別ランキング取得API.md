## 概要

https://tver.jp/ranking にアクセスした際に表示されるコンテンツを取得することが可能。  
現状では、ジャンルごとに 50 件のデータが返却される。  
エンドポイントを変えることでジャンルごとのランキングを取得可能。  
基本的にページに表示されるコンテンツの全てが取得可能。

## メソッド

GET

## エンドポイント

`https://service-api.tver.jp/api/v1/callEpisodeRankingDetail/{ジャンル}`

※`platform-api.tver.jp`の同名API(`https://platform-api.tver.jp/service/api/v1/callEpisodeRankingDetail`)にも、`platform_uid`と`platform_token`をクエリに付ければ同じ内容でアクセスできます。トークンなしでは使用できません。

エンドポイントの{ジャンル}には以下のジャンルを指定できます。

| ジャンル               | {ジャンル}に入れる文字列 | 備考 |
| ---------------------- | ------------------------ | ---- |
| ドラマ                 | drama                    |      |
| バラエティ             | variety                  |      |
| アニメ                 | anime                    |      |
| 報道・ドキュメンタリー | news_documentary         |      |
| スポーツ               | sports                   |      |
| その他                 | other                    |      |

## ヘッダ

| パラメータ           | 値  | 備考 |
| -------------------- | --- | ---- |
| x-tver-platform-type | web |      |

## パラメータ

特に設定不要

## サンプルコード

    $headers = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
    $headers.Add("x-tver-platform-type", "web")
    $response = Invoke-RestMethod 'https://service-api.tver.jp/api/v1/callEpisodeRankingDetail/drama' -Method 'GET' -Headers $headers
    $response | ConvertTo-Json

## レスポンス

<details>
<summary>レスポンス例はこちら</summary>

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
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep4odu1rs2",
    						"version": 8,
    						"title": "最終回 最高のラストプレゼント",
    						"endAt": 1673614740,
    						"broadcastDateLabel": "2005年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "花より男子",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"rank": 2
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep0sbml933",
    						"version": 17,
    						"title": "第1話",
    						"endAt": 1672657140,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "ハコヅメ～たたかう！交番女子～",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"rank": 3
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epix4ukc62",
    						"version": 8,
    						"title": "#10　希望あるいは災い",
    						"endAt": 1673269200,
    						"broadcastDateLabel": "12月26日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "エルピス―希望、あるいは災い―",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"rank": 4
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epw3f9v719",
    						"version": 12,
    						"title": "元日スペシャル　第11話「大金塊」",
    						"endAt": 1673438340,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "相棒 season21",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"rank": 5
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epez8a0g7j",
    						"version": 17,
    						"title": "#8 悲しき銃声…消せない過去",
    						"endAt": 1673103540,
    						"broadcastDateLabel": "2009年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "BOSS 配信バージョン",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"rank": 6
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep6kqrlwdo",
    						"version": 6,
    						"title": "01",
    						"endAt": 1673614740,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "最愛",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"rank": 7
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epggh3lzi2",
    						"version": 4,
    						"title": "性をこじらせた男女の赤裸々エロラブコメディドラマのお正月スペシャル",
    						"endAt": 1673794799,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "来世ではちゃんとします お正月初夢SP",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "ＢＳテレ東"
    					},
    					"rank": 8
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eprf8f20hf",
    						"version": 8,
    						"title": "episode10 皇居編～関東大震災と家族の決意",
    						"endAt": 1673362740,
    						"broadcastDateLabel": "2015年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "天皇の料理番",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"rank": 9
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eprj0165x6",
    						"version": 7,
    						"title": "【第1弾】計33番組！12月27日配信分",
    						"endAt": 1680249600,
    						"broadcastDateLabel": "",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "曜日別にまとめました！冬の新ドラマ予告イッキ見動画",
    						"isAvailable": true,
    						"broadcasterName": "TVer",
    						"productionProviderName": "TVer"
    					},
    					"rank": 10
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep4ida7za4",
    						"version": 15,
    						"title": "ファイナル『十津川警部のレクイエム』",
    						"endAt": 1673524740,
    						"broadcastDateLabel": "12月29日(木)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "西村京太郎 トラベルミステリー",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"rank": 11
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epev71jfpa",
    						"version": 8,
    						"title": "第4話 衝撃の夜!恋のイレギュラー発生!",
    						"endAt": 1672757940,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "恋はつづくよどこまでも",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"rank": 12
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epn5r90kro",
    						"version": 10,
    						"title": "#6 令和の大泥棒が法廷に登場！",
    						"endAt": 1673017140,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "イチケイのカラス",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"rank": 13
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epzjwqpjdr",
    						"version": 8,
    						"title": "#4",
    						"endAt": 1673002740,
    						"broadcastDateLabel": "2015年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "お兄ちゃん、ガチャ",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"rank": 14
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eplkza8kbu",
    						"version": 7,
    						"title": "最終話 誰も知らない本当の結末…今夜すべてが明かされる",
    						"endAt": 1673179140,
    						"broadcastDateLabel": "2017年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "リバース",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"rank": 15
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epjyaa95ox",
    						"version": 95,
    						"title": "#1 本気で愛した彼は音のない世界で生きていた",
    						"endAt": 1672923600,
    						"broadcastDateLabel": "10月6日(木)放送分",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "silent",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"rank": 16
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eptgmd4x6d",
    						"version": 29,
    						"title": "第1話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    						"endAt": 1678028340,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "BG〜身辺警護人〜（2020）",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"rank": 17
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eparvs75mx",
    						"version": 8,
    						"title": "最終話 さらばドリトル!!衝撃のラストと涙の決断!!",
    						"endAt": 1673614740,
    						"broadcastDateLabel": "2010年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "獣医ドリトル",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"rank": 18
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epiqsy6xgt",
    						"version": 7,
    						"title": "第8話 殺された父の本性!?許し合えない親子",
    						"endAt": 1673189940,
    						"broadcastDateLabel": "2013年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "夜行観覧車",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"rank": 19
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epb2uqtwx4",
    						"version": 20,
    						"title": "2022　年忘れ！！大感謝スペシャル",
    						"endAt": 1673348340,
    						"broadcastDateLabel": "12月27日(火)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "おかしな刑事",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"rank": 20
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep81dkpp27",
    						"version": 6,
    						"title": "最終回 犯人はお前だ!",
    						"endAt": 1673103540,
    						"broadcastDateLabel": "2008年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "流星の絆",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"rank": 21
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epnomrf2y2",
    						"version": 5,
    						"title": "第1話　天才探偵、現る!",
    						"endAt": 1673002740,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "ネメシス",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"rank": 22
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epen12eumu",
    						"version": 5,
    						"title": "第8話",
    						"endAt": 1673441940,
    						"broadcastDateLabel": "2018年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "獣になれない私たち",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"rank": 23
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epr4uvz4t7",
    						"version": 16,
    						"title": "最終話 これが私たちの生きる道",
    						"endAt": 1673179140,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "恋する母たち",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"rank": 24
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep4adsvins",
    						"version": 6,
    						"title": "#7 動き出す二人の時間 抱きしめたい！！",
    						"endAt": 1673017140,
    						"broadcastDateLabel": "2014年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "僕のいた時間",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"rank": 25
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epo7fi7os2",
    						"version": 11,
    						"title": "#10 奇跡を信じて・・・",
    						"endAt": 1673017140,
    						"broadcastDateLabel": "2001年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "救命病棟24時（第2シリーズ）",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"rank": 26
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epmp0p92ye",
    						"version": 16,
    						"title": "#8 新星オケ初陣！トラウマ克服に揺れる恋",
    						"endAt": 1673017140,
    						"broadcastDateLabel": "2006年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "のだめカンタービレ",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"rank": 27
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep1dpq3ei5",
    						"version": 9,
    						"title": "最終話｢さよなら日本｣前編",
    						"endAt": 1673362740,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "日本沈没ー希望のひとー",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"rank": 28
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epyulubeq6",
    						"version": 10,
    						"title": "#11LAST 君の声",
    						"endAt": 1673179140,
    						"broadcastDateLabel": "2004年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "オレンジデイズ",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"rank": 29
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epf5tzp1g9",
    						"version": 15,
    						"title": "第1話",
    						"endAt": 1673002740,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "東京タラレバ娘2020",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"rank": 30
    				}
    			]
    		}
    	}
    }

</details>
