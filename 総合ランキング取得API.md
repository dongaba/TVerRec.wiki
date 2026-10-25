## 概要

https://tver.jp/ranking にアクセスした際に表示されるコンテンツを取得することが可能。  
現状では 30 件のデータが返却される。  
基本的にページに表示されるコンテンツの全てが取得可能。

## メソッド

GET

## エンドポイント

`https://service-api.tver.jp/api/v1/callEpisodeRanking`

※`platform-api.tver.jp`の同名API(`https://platform-api.tver.jp/service/api/v1/callEpisodeRanking`)にも、`platform_uid`と`platform_token`をクエリに付ければ同じ内容でアクセスできます。トークンなしでは使用できません。

## ヘッダ

| パラメータ           | 値  | 備考 |
| -------------------- | --- | ---- |
| x-tver-platform-type | web |      |

## パラメータ

特に設定不要

## サンプルコード

    $headers = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
    $headers.Add("x-tver-platform-type", "web")
    $response = Invoke-RestMethod 'https://service-api.tver.jp/api/v1/callEpisodeRanking' -Method 'GET' -Headers $headers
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
    					},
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
    						"rank": 2
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep6dx9k4g3",
    							"version": 16,
    							"title": "年越しSP 2022→2023【前編】 King Gnu☆KARA☆ミセス☆セブチ☆乃木坂☆櫻坂☆日向坂 ほか",
    							"endAt": 1673794740,
    							"broadcastDateLabel": "2022年放送",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "CDTV ライブ! ライブ!",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						},
    						"rank": 3
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epg7anod73",
    							"version": 6,
    							"title": "チェック１＆２",
    							"endAt": 1673794740,
    							"broadcastDateLabel": "1月1日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "芸能人格付けチェック！2023お正月スペシャル",
    							"isAvailable": true,
    							"broadcasterName": "ABCテレビ",
    							"productionProviderName": "ABCテレビ"
    						},
    						"rank": 4
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epl81ekxmz",
    							"version": 11,
    							"title": "今年最速のブレイク芸人誕生!!門脇麦&田中圭ドハマり芸人!",
    							"endAt": 1673105340,
    							"broadcastDateLabel": "12月31日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ぐるぐるナインティナイン",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"rank": 5
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep3ctqgep8",
    							"version": 3,
    							"title": "年間反省ノート大賞！2022年大活躍した芸能人の反省ノート見てみようやSP",
    							"endAt": 1673715599,
    							"broadcastDateLabel": "12月31日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "あちこちオードリー",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "テレビ東京"
    						},
    						"rank": 6
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep08am1i8l",
    							"version": 7,
    							"title": "禁断の復活～レジェンド大集合スペシャル",
    							"endAt": 1673708340,
    							"broadcastDateLabel": "12月30日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "アウト×デラックス",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"rank": 7
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep52ss1ibw",
    							"version": 10,
    							"title": "大晦日決戦 鬼と氷の女王 #1",
    							"endAt": 1673686740,
    							"broadcastDateLabel": "12月31日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "THE鬼タイジ",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						},
    						"rank": 8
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
    						"rank": 9
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep492v61zx",
    							"version": 7,
    							"title": "2023運気UP術！最強グルメ＆スポット！",
    							"endAt": 1673794740,
    							"broadcastDateLabel": "1月1日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "突然ですが占ってもいいですか？",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"rank": 10
    					}
    				]
    			},
    			{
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
    					}
    				]
    			},
    			{
    				"type": "episodeRanking",
    				"content": {
    					"id": "variety",
    					"version": 1,
    					"title": "バラエティ"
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
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep6dx9k4g3",
    							"version": 16,
    							"title": "年越しSP 2022→2023【前編】 King Gnu☆KARA☆ミセス☆セブチ☆乃木坂☆櫻坂☆日向坂 ほか",
    							"endAt": 1673794740,
    							"broadcastDateLabel": "2022年放送",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "CDTV ライブ! ライブ!",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						},
    						"rank": 2
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epg7anod73",
    							"version": 6,
    							"title": "チェック１＆２",
    							"endAt": 1673794740,
    							"broadcastDateLabel": "1月1日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "芸能人格付けチェック！2023お正月スペシャル",
    							"isAvailable": true,
    							"broadcasterName": "ABCテレビ",
    							"productionProviderName": "ABCテレビ"
    						},
    						"rank": 3
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epl81ekxmz",
    							"version": 11,
    							"title": "今年最速のブレイク芸人誕生!!門脇麦&田中圭ドハマり芸人!",
    							"endAt": 1673105340,
    							"broadcastDateLabel": "12月31日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ぐるぐるナインティナイン",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"rank": 4
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep3ctqgep8",
    							"version": 3,
    							"title": "年間反省ノート大賞！2022年大活躍した芸能人の反省ノート見てみようやSP",
    							"endAt": 1673715599,
    							"broadcastDateLabel": "12月31日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "あちこちオードリー",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "テレビ東京"
    						},
    						"rank": 5
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep08am1i8l",
    							"version": 7,
    							"title": "禁断の復活～レジェンド大集合スペシャル",
    							"endAt": 1673708340,
    							"broadcastDateLabel": "12月30日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "アウト×デラックス",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"rank": 6
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep52ss1ibw",
    							"version": 10,
    							"title": "大晦日決戦 鬼と氷の女王 #1",
    							"endAt": 1673686740,
    							"broadcastDateLabel": "12月31日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "THE鬼タイジ",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						},
    						"rank": 7
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep492v61zx",
    							"version": 7,
    							"title": "2023運気UP術！最強グルメ＆スポット！",
    							"endAt": 1673794740,
    							"broadcastDateLabel": "1月1日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "突然ですが占ってもいいですか？",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"rank": 8
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epdvehxs5n",
    							"version": 6,
    							"title": "日本の大大大問題 一斉調査スペシャル",
    							"endAt": 1673873940,
    							"broadcastDateLabel": "1月1日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "月曜から夜ふかし",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"rank": 9
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epoep9g8xk",
    							"version": 6,
    							"title": "明石家さんま＆木村拓哉が奄美大島で別荘探し旅",
    							"endAt": 1673794740,
    							"broadcastDateLabel": "1月1日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "さんタク",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"rank": 10
    					}
    				]
    			},
    			{
    				"type": "episodeRanking",
    				"content": {
    					"id": "anime",
    					"version": 1,
    					"title": "アニメ"
    				},
    				"thumbnailType": "horizontal",
    				"contents": [
    					{
    						"type": "episode",
    						"content": {
    							"id": "epyc8oxalm",
    							"version": 18,
    							"title": "大みそかだよ！ドラえもん1時間スペシャル!!「今年の失敗今年のうちに」「天の川鉄道の夜」",
    							"endAt": 1673078400,
    							"broadcastDateLabel": "2022年放送",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ドラえもん",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						},
    						"rank": 1
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep273be6mt",
    							"version": 13,
    							"title": "大激戦特集！麦わらの一味VS飛び六胞",
    							"endAt": 1673137800,
    							"broadcastDateLabel": "12月25日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ワンピース",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"rank": 2
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep519ejcxb",
    							"version": 3,
    							"title": "第12話 EVERYTHING BUT THE RAIN JUNE TRUTH",
    							"endAt": 1673103599,
    							"broadcastDateLabel": "12月26日(月)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "BLEACH 千年血戦篇",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "テレビ東京"
    						},
    						"rank": 3
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep1c734xdm",
    							"version": 8,
    							"title": "#1067「恋する商店街」",
    							"endAt": 1673081940,
    							"broadcastDateLabel": "12月24日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": true,
    							"ribbonID": 0,
    							"seriesTitle": "名探偵コナン",
    							"isAvailable": true,
    							"broadcasterName": "読売テレビ",
    							"productionProviderName": "読売テレビ"
    						},
    						"rank": 4
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eplhdecqel",
    							"version": 16,
    							"title": "「オラもみんなも30周年アニバーしりーSP」",
    							"endAt": 1673076600,
    							"broadcastDateLabel": "12月24日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "クレヨンしんちゃん",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						},
    						"rank": 5
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epa9bmvbhq",
    							"version": 6,
    							"title": "第11話「地球の魔女」",
    							"endAt": 1673513940,
    							"broadcastDateLabel": "12月25日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "機動戦士ガンダム 水星の魔女",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"rank": 6
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ephg091ph3",
    							"version": 6,
    							"title": "#1368 『謎のクリスマスプレゼント』の巻／『丸尾くん、年末に母様と気まずくなる』の巻",
    							"endAt": 1673168400,
    							"broadcastDateLabel": "12月25日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ちびまる子ちゃん",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"rank": 7
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epa2p6z3gf",
    							"version": 15,
    							"title": "第24話「A Cry baby」",
    							"endAt": 1673276340,
    							"broadcastDateLabel": "2021年放送",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "東京リベンジャーズ",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"rank": 8
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep8r6yc6d9",
    							"version": 3,
    							"title": "#12 前進",
    							"endAt": 1673541899,
    							"broadcastDateLabel": "12月26日(月)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "クールドジ男子",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "テレビ東京"
    						},
    						"rank": 9
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epiwj35hxp",
    							"version": 5,
    							"title": "#12　蝶々たちの踊る聖夜の祝宴",
    							"endAt": 1672928940,
    							"broadcastDateLabel": "12月22日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "虫かぶり姫",
    							"isAvailable": true,
    							"broadcasterName": "カンテレ",
    							"productionProviderName": "カンテレ"
    						},
    						"rank": 10
    					}
    				]
    			},
    			{
    				"type": "episodeRanking",
    				"content": {
    					"id": "news_documentary",
    					"version": 1,
    					"title": "報道・ドキュメンタリー"
    				},
    				"thumbnailType": "horizontal",
    				"contents": [
    					{
    						"type": "episode",
    						"content": {
    							"id": "epapta6fzi",
    							"version": 9,
    							"title": "Sexy Zone エピソード3 到達",
    							"endAt": 1673022000,
    							"broadcastDateLabel": "12月16日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "連続ドキュメンタリー RIDE ON TIME Season5",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"rank": 1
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
    						"rank": 2
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epuy42gj7j",
    							"version": 9,
    							"title": "中村屋ファミリー逆襲の2022年全記録！",
    							"endAt": 1673017140,
    							"broadcastDateLabel": "12月23日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "密着！中村屋ファミリー",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"rank": 3
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eponjyulzi",
    							"version": 6,
    							"title": "silent 村瀬健P 後編",
    							"endAt": 1688137140,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "最強の時間割 〜若者に本気で伝えたい授業〜【TVer完全オリジナル】",
    							"isAvailable": true,
    							"broadcasterName": "TVer",
    							"productionProviderName": "TVer"
    						},
    						"rank": 4
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eps749j83u",
    							"version": 7,
    							"title": "＃1177・1178「女優・広瀬すず」",
    							"endAt": 1673187840,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "情熱大陸",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"rank": 5
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epj3t3d89m",
    							"version": 7,
    							"title": "＃663「キッチンも洗面も家具!?光を浴びながら家事が楽しめる家」",
    							"endAt": 1673078340,
    							"broadcastDateLabel": "12月24日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "住人十色～家の数だけある 家族のカタチ～",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"rank": 6
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epl04ydzks",
    							"version": 5,
    							"title": "【解説】「生前贈与」ルール見直しへ 早くしないと損？",
    							"endAt": 2556111540,
    							"broadcastDateLabel": "12月14日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "日テレNEWSセレクト",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"rank": 7
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep2pthl71u",
    							"version": 28,
    							"title": "“日本一小さい営業マン”ぼくにはできる",
    							"endAt": 1673881140,
    							"broadcastDateLabel": "6月10日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "FNSドキュメンタリー大賞2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "テレビ西日本"
    						},
    						"rank": 8
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epm6p64nsf",
    							"version": 4,
    							"title": "売上を追わない“のんき経営”で40年間赤字なし！【傑作選】",
    							"endAt": 1673535599,
    							"broadcastDateLabel": "7月14日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "カンブリア宮殿",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "テレビ東京"
    						},
    						"rank": 9
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep9ho3wcrs",
    							"version": 3,
    							"title": "90分拡大SP　2023年を大胆予測",
    							"endAt": 1674046439,
    							"broadcastDateLabel": "12月30日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "60秒で学べるNews",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "テレビ東京"
    						},
    						"rank": 10
    					}
    				]
    			},
    			{
    				"type": "episodeRanking",
    				"content": {
    					"id": "sports",
    					"version": 1,
    					"title": "スポーツ"
    				},
    				"thumbnailType": "horizontal",
    				"contents": [
    					{
    						"type": "episode",
    						"content": {
    							"id": "epj2q783ns",
    							"version": 5,
    							"title": "2回戦 前橋育英(群馬)×四学香川西(香川)",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月31日(土)配信分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 2,
    							"seriesTitle": "高校サッカー 全国大会 ダイジェスト",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "民間放送43社"
    						},
    						"rank": 1
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epijk0wxhu",
    							"version": 10,
    							"title": "2023年1月1日放送分【ハイライト】",
    							"endAt": 1673794740,
    							"broadcastDateLabel": "1月1日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ニューイヤー駅伝2023",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						},
    						"rank": 2
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eptedoainq",
    							"version": 3,
    							"title": "青木功 vs 北野武 ～10周年記念特別編～＠ザ・カントリークラブ・ジャパン",
    							"endAt": 1674831599,
    							"broadcastDateLabel": "12月30日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ゴルフ侍、見参！　青木功VS北野武 ～10周年記念特別編～",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "ＢＳテレ東"
    						},
    						"rank": 3
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epkkbhowd1",
    							"version": 10,
    							"title": "世界王者同士の王座統一戦！",
    							"endAt": 1673708340,
    							"broadcastDateLabel": "12月31日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "WBO・WBA世界スーパーフライ級王座統一戦 井岡一翔VSフランコ(アメリカ)",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						},
    						"rank": 4
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epmcytldai",
    							"version": 5,
    							"title": "オードリーがこの番組だけのハイテンション。若林の爆笑戦術解説は本場NFLも大絶賛。春日の今シーズンの推しチームは一体どこ？",
    							"endAt": 1672991940,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "オードリーのNFL倶楽部",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"rank": 5
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep5lyd1kch",
    							"version": 3,
    							"title": "【年忘れ青春SP】初ゲスト・渡邉美穂と“超名門校“に潜入！＆坂本くん日本一へ挑戦",
    							"endAt": 1674745199,
    							"broadcastDateLabel": "12月28日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "名門のオキテ！",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "テレビ東京"
    						},
    						"rank": 6
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eplpfboj83",
    							"version": 4,
    							"title": "　",
    							"endAt": 1674572399,
    							"broadcastDateLabel": "12月27日(火)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "松坂軍団＆双子プロ＆年間女王も参戦！お宝争奪！頂きゴルフ",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "ＢＳテレ東"
    						},
    						"rank": 7
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epfa0tcir3",
    							"version": 5,
    							"title": "JFA第46回全日本U-12サッカー選手権大会　決勝",
    							"endAt": 1672930740,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "JFA第46回全日本U-12 サッカー選手権大会",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"rank": 8
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ept07ss3dr",
    							"version": 11,
    							"title": "第30回全国中学校駅伝大会",
    							"endAt": 1675177140,
    							"broadcastDateLabel": "12月18日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "全国中学校駅伝大会",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"rank": 9
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epakvg556q",
    							"version": 8,
    							"title": "～新たな時代と挑戦～",
    							"endAt": 1673017140,
    							"broadcastDateLabel": "12月28日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "中央競馬総集編2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"rank": 10
    					}
    				]
    			},
    			{
    				"type": "episodeRanking",
    				"content": {
    					"id": "other",
    					"version": 1,
    					"title": "その他"
    				},
    				"thumbnailType": "horizontal",
    				"contents": [
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep01ti50xj",
    							"version": 10,
    							"title": "満島ひかりとアーティストがリラックストーク",
    							"endAt": 1673621940,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "The House",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"rank": 1
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epsfjt1ir8",
    							"version": 5,
    							"title": "地上波放送版 #6「IKKO先生のハンサム講座＆微笑みの貴公子選手権/J-HOPE先輩のパフォーマンスチェック」",
    							"endAt": 1673674140,
    							"broadcastDateLabel": "12月24日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "＆TEAM学園",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"rank": 2
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eplv9e95mo",
    							"version": 6,
    							"title": "＃４３",
    							"endAt": 1672714800,
    							"broadcastDateLabel": "12月26日(月)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "住まいの参観日　ＯＷＮＥＲ’Ｓ　ＤＲＥＡＭ",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "BS-TBS"
    						},
    						"rank": 3
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep5wa44x9b",
    							"version": 6,
    							"title": "　",
    							"endAt": 1673146800,
    							"broadcastDateLabel": "11月26日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "琥珀色の島を夢見て　TOKIO、沖縄コーヒーと出会う",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "RBC"
    						},
    						"rank": 4
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epo2f8cbb2",
    							"version": 5,
    							"title": "＃438「胃の違和感」",
    							"endAt": 1672691640,
    							"broadcastDateLabel": "12月25日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "医のココロ",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"rank": 5
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eprv9wxi3r",
    							"version": 25,
    							"title": " ",
    							"endAt": 1675177140,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ロンティボー国際音楽コンクール入賞者コンサート2021",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"rank": 6
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epm8vmw087",
    							"version": 5,
    							"title": "特別編 iScream<後編>",
    							"endAt": 1673277840,
    							"broadcastDateLabel": "12月27日(火)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "MUSIC BOX -3Minutes-",
    							"isAvailable": true,
    							"broadcasterName": "ABCテレビ",
    							"productionProviderName": "ABCテレビ"
    						},
    						"rank": 7
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epbaecmecz",
    							"version": 12,
    							"title": "東日本大震災から11年…生きてやろうじゃないの！ 母とオイラの震災日記",
    							"endAt": 1677682740,
    							"broadcastDateLabel": "3月2日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "スッキリ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"rank": 8
    					}
    				]
    			}
    		]
    	}
    }

</details>
