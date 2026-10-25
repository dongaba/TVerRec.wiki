## 概要

https://tver.jp/ender にアクセスした際に表示されるコンテンツを取得することが可能。  
現状では 100 件のデータが返却される。  
新着情報はエンドポイントを変えることでジャンルによる絞り込みも可能。  
基本的にページに表示されるコンテンツの全てが取得可能。

## メソッド

GET

## エンドポイント

`https://service-api.tver.jp/api/v1/callEnderDetail/{ジャンル}`

※`platform-api.tver.jp`の同名API(`https://platform-api.tver.jp/service/api/v1/callEnderDetail`)にも、`platform_uid`と`platform_token`をクエリに付ければ同じ内容でアクセスできます。トークンなしでは使用できません。

エンドポイントの{ジャンル}には以下のジャンルを指定できます。

| ジャンル               | {ジャンル}に入れる文字列 | 備考 |
| ---------------------- | ------------------------ | ---- |
| すべて                 | all                      |      |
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
    $response = Invoke-RestMethod 'https://service-api.tver.jp/api/v1/callEnderDetail/all' -Method 'GET' -Headers $headers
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
    			"type": "ender",
    			"content": {
    				"id": "all",
    				"version": 1,
    				"title": "すべて"
    			},
    			"thumbnailType": "horizontal",
    			"contents": [
    				{
    					"type": "episode",
    					"content": {
    						"id": "epkc1xqlfk",
    						"version": 11,
    						"title": "ぼる塾が冬の沖縄で大はしゃぎ！沖縄絶品グルメ＆高級ホテルの超高額スイートルームを大満喫！沖縄のスーパースターも登場！？",
    						"endAt": 1672613940,
    						"broadcastDateLabel": "12月26日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ラヴィット！",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672048800,
    					"endAt": 1672613940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epkvv68bsg",
    						"version": 11,
    						"title": "【OP先行】オズワルド登場！なすなかも参戦し、「今年やり残したこと」！",
    						"endAt": 1672613940,
    						"broadcastDateLabel": "12月26日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ラヴィット！",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672023600,
    					"endAt": 1672613940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epaqxlft9c",
    						"version": 6,
    						"title": "＃321「民谷螺鈿・民谷共路」",
    						"endAt": 1672628340,
    						"broadcastDateLabel": "10月2日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "京都知新",
    						"isAvailable": true,
    						"broadcasterName": "MBS毎日放送",
    						"productionProviderName": "MBS毎日放送"
    					},
    					"startAt": 1664679600,
    					"endAt": 1672628340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epaxdoyizs",
    						"version": 6,
    						"title": "ゲスト　チャンス大城　まさかの特技を披露します。",
    						"endAt": 1672628340,
    						"broadcastDateLabel": "12月6日(火)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "白黒アンジャッシュ",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "チバテレ"
    					},
    					"startAt": 1672023600,
    					"endAt": 1672628340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epu7qk3mdp",
    						"version": 6,
    						"title": "　",
    						"endAt": 1672628340,
    						"broadcastDateLabel": "2022/12/19週放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "きょうのわんこ",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672023600,
    					"endAt": 1672628340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epyja1ve5p",
    						"version": 6,
    						"title": "第13回 ｢救世主登場｣",
    						"endAt": 1672628340,
    						"broadcastDateLabel": "2000年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "温泉へ行こう2",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671418800,
    					"endAt": 1672628340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep1hn9xj0v",
    						"version": 3,
    						"title": "お仕事シリーズ『妖怪消防隊』　ほか",
    						"endAt": 1672628399,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "妖怪ウォッチ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671418802,
    					"endAt": 1672628399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep1llw632k",
    						"version": 3,
    						"title": "妖怪ナンデナン　ほか",
    						"endAt": 1672628399,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "妖怪ウォッチ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671418801,
    					"endAt": 1672628399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep7a5hcm9q",
    						"version": 2,
    						"title": "妖怪エコロ爺　ほか",
    						"endAt": 1672628399,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "妖怪ウォッチ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671418804,
    					"endAt": 1672628399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epdsap2nmk",
    						"version": 2,
    						"title": "イナウサ不思議探偵社　調査ファイル３『メラメライオン』　ほか",
    						"endAt": 1672628399,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "妖怪ウォッチ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671418808,
    					"endAt": 1672628399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epdua2kyxf",
    						"version": 2,
    						"title": "イナウサ不思議探偵社　調査ファイル２『バクロ婆』　ほか",
    						"endAt": 1672628399,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "妖怪ウォッチ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671418807,
    					"endAt": 1672628399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epdy4r7m4l",
    						"version": 2,
    						"title": "イナウサ不思議探偵社　調査ファイル１『ハナホ人』　ほか",
    						"endAt": 1672628399,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "妖怪ウォッチ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671418806,
    					"endAt": 1672628399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ephufd6n7z",
    						"version": 2,
    						"title": "イナウサ不思議探偵社　調査ファイル４『ホノボーノ』　ほか",
    						"endAt": 1672628399,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "妖怪ウォッチ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671418809,
    					"endAt": 1672628399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epni5aenj1",
    						"version": 2,
    						"title": "開幕！妖1グランプリ！",
    						"endAt": 1672628399,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "妖怪ウォッチ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671418805,
    					"endAt": 1672628399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eptc42jghl",
    						"version": 2,
    						"title": "妖怪いばる～ん　ほか",
    						"endAt": 1672628399,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "妖怪ウォッチ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671418803,
    					"endAt": 1672628399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epvz8fy5dy",
    						"version": 3,
    						"title": "妖怪口すべらし　ほか",
    						"endAt": 1672628399,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "妖怪ウォッチ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671418800,
    					"endAt": 1672628399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep91sw97l9",
    						"version": 2,
    						"title": "アニポケ最新情報＆新企画「課外授業」！",
    						"endAt": 1672628400,
    						"broadcastDateLabel": "12月25日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ポケモンとどこいく！？",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671924600,
    					"endAt": 1672628400
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eppnvdmi87",
    						"version": 5,
    						"title": "第13話",
    						"endAt": 1672628400,
    						"broadcastDateLabel": "1999年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "キッズ･ウォー～ざけんなよ～",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "CBCテレビ"
    					},
    					"startAt": 1671418800,
    					"endAt": 1672628400
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epgthuzls0",
    						"version": 14,
    						"title": "〈松原智恵子〉金婚式の前に…最愛の夫が突然逝き",
    						"endAt": 1672632000,
    						"broadcastDateLabel": "12月26日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "徹子の部屋",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672034400,
    					"endAt": 1672632000
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eplkye183s",
    						"version": 2,
    						"title": "冬の桃たっぷりR＆R魂注入ピザ／中学生野菜ソムリエ5色丼…岡山市",
    						"endAt": 1672634399,
    						"broadcastDateLabel": "12月15日(木)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "昼めし旅～あなたのご飯見せてください！～",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671424800,
    					"endAt": 1672634399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epg6nfrpb1",
    						"version": 5,
    						"title": "テーマ：「クリスマスのごちそう　前菜編」",
    						"endAt": 1672634700,
    						"broadcastDateLabel": "12月19日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "DAIGOも台所～きょうの献立 何にする？～",
    						"isAvailable": true,
    						"broadcasterName": "ABCテレビ",
    						"productionProviderName": "ABCテレビ"
    					},
    					"startAt": 1671425100,
    					"endAt": 1672634700
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep9ljvfyh3",
    						"version": 23,
    						"title": "今日もドッカ～ン！家族愛が爆発だ！GP《期間限定 再配信》",
    						"endAt": 1672639200,
    						"broadcastDateLabel": "5月29日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "家族愛が爆発だ！",
    						"isAvailable": true,
    						"broadcasterName": "MBS毎日放送",
    						"productionProviderName": "MBS毎日放送"
    					},
    					"startAt": 1672023600,
    					"endAt": 1672639200
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epau44vmfk",
    						"version": 7,
    						"title": "日村さんが冬グルメの宝庫で夢の爆食旅！",
    						"endAt": 1672646340,
    						"broadcastDateLabel": "12月4日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "バナナマンのせっかくグルメ!!",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1670154840,
    					"endAt": 1672646340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epf0lr72ky",
    						"version": 6,
    						"title": "EXILEが冬グルメの宝庫で夢の爆食旅！",
    						"endAt": 1672646340,
    						"broadcastDateLabel": "12月4日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "バナナマンのせっかくグルメ!!",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1670154840,
    					"endAt": 1672646340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epv42ln3r1",
    						"version": 2,
    						"title": "ルフィの技を全力再現/ジャーニーで三宅健太さん登場",
    						"endAt": 1672646399,
    						"broadcastDateLabel": "12月26日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "おはスタ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672041600,
    					"endAt": 1672646399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epa2io6hv0",
    						"version": 6,
    						"title": "第40話　婚礼の日",
    						"endAt": 1672649940,
    						"broadcastDateLabel": "12月20日(火)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "楚喬伝（そきょうでん）～いばらに咲く花～",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "BS12 トゥエルビ"
    					},
    					"startAt": 1671526800,
    					"endAt": 1672649940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eprq9u1jn0",
    						"version": 6,
    						"title": "第39話　一石二鳥の罠",
    						"endAt": 1672649940,
    						"broadcastDateLabel": "12月20日(火)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "楚喬伝（そきょうでん）～いばらに咲く花～",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "BS12 トゥエルビ"
    					},
    					"startAt": 1671526800,
    					"endAt": 1672649940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epp4ll36cz",
    						"version": 7,
    						"title": "吹奏楽の旅 完結編 後編",
    						"endAt": 1672651740,
    						"broadcastDateLabel": "12月7日(水)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "1億人の大質問!?笑ってコラえて！",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1670500800,
    					"endAt": 1672651740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epvimgx743",
    						"version": 7,
    						"title": "吹奏楽の旅 完結編 前編",
    						"endAt": 1672651740,
    						"broadcastDateLabel": "12月7日(水)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "1億人の大質問!?笑ってコラえて！",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1670500800,
    					"endAt": 1672651740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep0stwyv9t",
    						"version": 5,
    						"title": "beanie（ニット帽）",
    						"endAt": 1672653540,
    						"broadcastDateLabel": "12月20日(火)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ベラベラENGLISH 星星 the Teacher",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672048800,
    					"endAt": 1672653540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epgootq6go",
    						"version": 5,
    						"title": "Lunar eclipse（月食）",
    						"endAt": 1672653540,
    						"broadcastDateLabel": "12月22日(木)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ベラベラENGLISH 星星 the Teacher",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672048800,
    					"endAt": 1672653540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epgwt8dt2t",
    						"version": 5,
    						"title": "Off the cuff（ぶっつけ本番の）",
    						"endAt": 1672653540,
    						"broadcastDateLabel": "12月21日(水)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ベラベラENGLISH 星星 the Teacher",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672048800,
    					"endAt": 1672653540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep16awvnn9",
    						"version": 8,
    						"title": "みそ店12代目・漆器の製造販売会社2代目・和菓子店5代目・越前箪笥店4代目・住宅建設会社2代目社長が登場",
    						"endAt": 1672653600,
    						"broadcastDateLabel": "11月30日(水)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "教えてください！社長のシン",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "福井放送"
    					},
    					"startAt": 1670234400,
    					"endAt": 1672653600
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
    					"startAt": 1672052400,
    					"endAt": 1672657140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epfyxarf2p",
    						"version": 16,
    						"title": "第3話",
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
    					"startAt": 1672052400,
    					"endAt": 1672657140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epljrjjp71",
    						"version": 15,
    						"title": "第2話",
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
    					"startAt": 1672052400,
    					"endAt": 1672657140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep5iql92le",
    						"version": 5,
    						"title": "#7 本当の自分",
    						"endAt": 1672664340,
    						"broadcastDateLabel": "12月19日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "デブとラブと過ちと！",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "TOKYO MX"
    					},
    					"startAt": 1671456600,
    					"endAt": 1672664340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep40gpz3hu",
    						"version": 3,
    						"title": "ザキヤマ＆塚本高史＜島原＞絶景街道SP",
    						"endAt": 1672664399,
    						"broadcastDateLabel": "12月17日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "出川哲朗の充電させてもらえませんか？",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671278040,
    					"endAt": 1672664399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep3elkc8cu",
    						"version": 6,
    						"title": "【TVer限定】傑作選／#115　ものまね座王 傑作選",
    						"endAt": 1672664400,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "千原ジュニアの座王",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1671757200,
    					"endAt": 1672664400
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep9p0lqs3a",
    						"version": 6,
    						"title": "【TVer限定】傑作選／#190　座王V50記念！爆笑ネタ50連発",
    						"endAt": 1672664400,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "千原ジュニアの座王",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1671757200,
    					"endAt": 1672664400
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep9yxvx52k",
    						"version": 6,
    						"title": "【TVer限定】傑作選／#110　鬼・西田の爆笑ネタ55連発SP",
    						"endAt": 1672664400,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "千原ジュニアの座王",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1671757200,
    					"endAt": 1672664400
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epfs04umk9",
    						"version": 6,
    						"title": "【TVer限定】傑作選／#112　ベジータ外伝",
    						"endAt": 1672664400,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "千原ジュニアの座王",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1671757200,
    					"endAt": 1672664400
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epr4y1x64c",
    						"version": 6,
    						"title": "【TVer限定】傑作選／#111　歌謡祭 2020",
    						"endAt": 1672664400,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "千原ジュニアの座王",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1671757200,
    					"endAt": 1672664400
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epib82ihec",
    						"version": 5,
    						"title": "グローバルトラストネットワークス社長・後藤裕幸",
    						"endAt": 1672668359,
    						"broadcastDateLabel": "12月26日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "夢遺産～リーダーの夢の先～",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672065360,
    					"endAt": 1672668359
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epuaf3bum9",
    						"version": 9,
    						"title": "川島明が「今年一番どうかしている番組」と語った衝撃作!",
    						"endAt": 1672671480,
    						"broadcastDateLabel": "12月26日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "カワシマの穴",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672070340,
    					"endAt": 1672671480
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep1hdqq6hn",
    						"version": 7,
    						"title": "#6｢夫と探偵､二人の男が目の前で｣",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2011年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "専業主婦探偵～私はシャドウ",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671836400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep3sw1fqpc",
    						"version": 7,
    						"title": "第7話 大人になるとき",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2019年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "G線上のあなたと私",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671807600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep4u9lfpji",
    						"version": 7,
    						"title": "#3 どこまでも遠くへ",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2002年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "私立探偵 濱マイク",
    						"isAvailable": true,
    						"broadcasterName": "読売テレビ",
    						"productionProviderName": "読売テレビ"
    					},
    					"startAt": 1671519600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep6kx5mmxj",
    						"version": 6,
    						"title": "最終音 別れと奇跡",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "仰げば尊し",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671375600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep6p3e641m",
    						"version": 7,
    						"title": "第6話 スキャンダル",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2019年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "新しい王様 Season2",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671980400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep6sp0hi1y",
    						"version": 5,
    						"title": "#10 「沢山のアイドルの中で舞菜ちゃんと出会えたことは奇跡だ」",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "12月25日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "推しが武道館いってくれたら死ぬ",
    						"isAvailable": true,
    						"broadcasterName": "ABCテレビ",
    						"productionProviderName": "ABCテレビ"
    					},
    					"startAt": 1671982200,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep8oxmsx0q",
    						"version": 9,
    						"title": "第一夜 「島根をかける少女」",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "12月26日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "しまねがドラマになるなんて！リターンズ",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "さんいん中央テレビ"
    					},
    					"startAt": 1672059240,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep9jb919al",
    						"version": 69,
    						"title": "歌舞伎役者も通う超ふわトロオムライス！行列ができる名店の看板メニュー",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "11月21日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "【しらべてみたら】Live News イット！特集",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1669975200,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep9jtibp4c",
    						"version": 10,
    						"title": "#9 悲しい運命",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2004年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "オレンジデイズ",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671807600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epbw7fzigl",
    						"version": 11,
    						"title": "第8話「妻、生まれ変わりの真実を知る。」",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "3月11日(金)放送分",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "妻、小学生になる。",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671807600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epcbcj5k6d",
    						"version": 8,
    						"title": "第六話 子供達に届け!!猪親子の声",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2010年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "獣医ドリトル",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671807600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epdepecxg8",
    						"version": 9,
    						"title": "リリーの故郷岡山で見取り図をおもてなし！",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "12月18日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "休ミトリズ",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "OHK 岡山放送"
    					},
    					"startAt": 1671375600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epdfcgfjob",
    						"version": 10,
    						"title": "第6話｢抗えない日本沈没｣",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "日本沈没ー希望のひとー",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671807600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epdlrn561s",
    						"version": 9,
    						"title": "#7 恋の終わり・・・日常に戻る辛さ",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2014年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "昼顔～平日午後3時の恋人たち～",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epe9ik790c",
    						"version": 7,
    						"title": "第9話 最期の選択",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2004年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "世界の中心で、愛をさけぶ",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671807600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epeb5xzzou",
    						"version": 13,
    						"title": "#7 信じられない告白",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "1998年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "WITH LOVE",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epeyjud8gp",
    						"version": 17,
    						"title": "#8 二人の約束と暴かれる秘密！！",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2019年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ラジエーションハウス～放射線科の診断レポート～",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epf8p4dsyu",
    						"version": 7,
    						"title": "７分で分かる！第１～４話ダイジェスト",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 2,
    						"seriesTitle": "推しが武道館いってくれたら死ぬ",
    						"isAvailable": true,
    						"broadcasterName": "ABCテレビ",
    						"productionProviderName": "ABCテレビ"
    					},
    					"startAt": 1667962800,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epfxsfittv",
    						"version": 10,
    						"title": "#9 天使の雪",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2004年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ラストクリスマス",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epgoda5ycw",
    						"version": 7,
    						"title": "#9 天才復活か？退屈で平和な日々の果てに",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2015年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ゴーストライター",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epgplzfg7j",
    						"version": 13,
    						"title": "STORY6 太郎先生に届け命と涙のエール!顧問不在で廃部命令",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2018年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "チア☆ダン",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671850800,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epgu2e5ge4",
    						"version": 17,
    						"title": "エジソンの町工場",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "11月12日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "FNSドキュメンタリー大賞2022",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "鹿児島テレビ放送"
    					},
    					"startAt": 1671375600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epi0qo37os",
    						"version": 8,
    						"title": "#5 壊れた絆",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2010年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "流れ星",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epj7tvnirf",
    						"version": 11,
    						"title": "第8話 3人を翻弄する運命の嵐",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "恋する母たち",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671807600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epjderaggr",
    						"version": 12,
    						"title": "#4 17歳の少年が5千万円を強奪",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "イチケイのカラス",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epk7yfy1g8",
    						"version": 11,
    						"title": "#4 大人のキス",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "1999年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "オーバー・タイム",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epkj2so0o9",
    						"version": 10,
    						"title": "#6 深まる謎・・・死神へと続く鍵！出会うはずない二人",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2015年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "探偵の探偵",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eplm3tt2x7",
    						"version": 15,
    						"title": "#6 飛び出した告白",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2005年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "スローダンス",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eplwfjk6ms",
    						"version": 6,
    						"title": "第5話 疑惑",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2019年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "新しい王様 Season2",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671980400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epmg3gk7az",
    						"version": 15,
    						"title": "#6 彼の真実",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "好きな人がいること",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epn1dj2mhq",
    						"version": 8,
    						"title": "#8 仲間とみる夢",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2006年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "タイヨウのうた",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671807600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epo6ankuj6",
    						"version": 6,
    						"title": "#5 前を向き生きる覚悟 僕は負けない！",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2014年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "僕のいた時間",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epocvug5jm",
    						"version": 7,
    						"title": "#5 大波瀾愛人出産！妻妊娠！",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2006年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "不信のとき～ウーマン・ウォーズ～",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eppqwu6zoc",
    						"version": 6,
    						"title": "７分ちょっとで分かる！ 第１～７話ダイジェスト",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 2,
    						"seriesTitle": "推しが武道館いってくれたら死ぬ",
    						"isAvailable": true,
    						"broadcasterName": "ABCテレビ",
    						"productionProviderName": "ABCテレビ"
    					},
    					"startAt": 1670382000,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eppzmakdyz",
    						"version": 13,
    						"title": "#8 運命的な出会い",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2001年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "救命病棟24時（第2シリーズ）",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eprogxtqwh",
    						"version": 8,
    						"title": "第6話 忘れられない人を取り戻す方法教えます",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "私 結婚できないんじゃなくて､しないんです",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671836400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epsf8r7gb7",
    						"version": 7,
    						"title": "#6 大波乱一触即発の三角関係",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2005年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "花より男子",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671807600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epskgnmqy0",
    						"version": 14,
    						"title": "#8 密室大パニック！！",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2014年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ビター・ブラッド～最悪で最強の親子刑事～",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672025400,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eptvp43bnm",
    						"version": 6,
    						"title": "#3 ニセ出版社ＶＳニセ作家の騙し合戦",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2019年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "チート～詐欺師の皆さん、ご注意ください～",
    						"isAvailable": true,
    						"broadcasterName": "読売テレビ",
    						"productionProviderName": "読売テレビ"
    					},
    					"startAt": 1671519600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epvmf8yafe",
    						"version": 7,
    						"title": "第8話 最悪の復讐劇…告発犯の真の目的とは!?",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2017年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "リバース",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671807600,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epw2v0ihys",
    						"version": 8,
    						"title": "第1音 ジジイって呼ぶな!不良VS60歳の新人教師 実在した奇跡の物語",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "仰げば尊し",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1669042800,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epyn6vud7c",
    						"version": 10,
    						"title": "Vol.8「秘密」",
    						"endAt": 1672671540,
    						"broadcastDateLabel": "1995年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "愛していると言ってくれ",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671850800,
    					"endAt": 1672671540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epocqle804",
    						"version": 4,
    						"title": "第2話",
    						"endAt": 1672671599,
    						"broadcastDateLabel": "2015年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "不便な便利屋",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671436802,
    					"endAt": 1672671599
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epumn49n97",
    						"version": 3,
    						"title": "第3話",
    						"endAt": 1672671599,
    						"broadcastDateLabel": "2015年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "不便な便利屋",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1671436803,
    					"endAt": 1672671599
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep6wvny0qz",
    						"version": 6,
    						"title": "元傭兵が語る！戦場の裏側 ＜給料は？性事情は？なぜ戦場へ？＞",
    						"endAt": 1672676999,
    						"broadcastDateLabel": "12月19日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "撮影NGを漫画にしてみました",
    						"isAvailable": true,
    						"broadcasterName": "テレビ大阪",
    						"productionProviderName": "テレビ大阪"
    					},
    					"startAt": 1671467640,
    					"endAt": 1672676999
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep9mi2z3az",
    						"version": 6,
    						"title": "#23",
    						"endAt": 1672679040,
    						"broadcastDateLabel": "12月19日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "美男＜イケメン＞ですね",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1671471540,
    					"endAt": 1672679040
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep79m5zatg",
    						"version": 10,
    						"title": "【期間限定 再配信】賞金MAX200万円！ １分ネタ頂上決戦",
    						"endAt": 1672679340,
    						"broadcastDateLabel": "12月26日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "カーネクストpresentsオールザッツ漫才2022",
    						"isAvailable": true,
    						"broadcasterName": "MBS毎日放送",
    						"productionProviderName": "MBS毎日放送"
    					},
    					"startAt": 1672074600,
    					"endAt": 1672679340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epb4yjcf55",
    						"version": 5,
    						"title": "第10話＜地上波放送版＞",
    						"endAt": 1672687500,
    						"broadcastDateLabel": "12月26日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "恋はオン・エアー中！～Live On～",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672080000,
    					"endAt": 1672687500
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epzew4sym7",
    						"version": 5,
    						"title": "第11話＜地上波放送版＞",
    						"endAt": 1672687500,
    						"broadcastDateLabel": "12月26日(月)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "恋はオン・エアー中！～Live On～",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672082700,
    					"endAt": 1672687500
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
    					"startAt": 1671937200,
    					"endAt": 1672691640
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep0b4w1vp5",
    						"version": 10,
    						"title": "赤坂のジョーカー相席山添がついに…！数々の悪行をスカイダイビングで清算！？",
    						"endAt": 1672700340,
    						"broadcastDateLabel": "12月27日(火)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ラヴィット！",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672135200,
    					"endAt": 1672700340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eppyziupqo",
    						"version": 15,
    						"title": "【OP先行】広末涼子が再びスタジオに！インディアンスと相席山添も参戦し、「今年やり残したこと」！ギネスにも再挑戦！",
    						"endAt": 1672700340,
    						"broadcastDateLabel": "12月27日(火)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ラヴィット！",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672111800,
    					"endAt": 1672700340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep5lepunm5",
    						"version": 7,
    						"title": "楽しいコンテンツ盛りだくさん！動く楽しさを伝える子ども番組！",
    						"endAt": 1672709040,
    						"broadcastDateLabel": "12月6日(火)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "いろりろ",
    						"isAvailable": true,
    						"broadcasterName": "読売テレビ",
    						"productionProviderName": "読売テレビ"
    					},
    					"startAt": 1670291700,
    					"endAt": 1672709040
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epalu68gx1",
    						"version": 7,
    						"title": "勝海舟",
    						"endAt": 1672713000,
    						"broadcastDateLabel": "12月3日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ぐるり東京 江戸散歩",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "TOKYO MX"
    					},
    					"startAt": 1670036400,
    					"endAt": 1672713000
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epze99e8db",
    						"version": 6,
    						"title": "土谷正実 サリンを造った男",
    						"endAt": 1672714440,
    						"broadcastDateLabel": "12月28日(水)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "THE 重大事件",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672203300,
    					"endAt": 1672714440
    				}
    			]
    		}
    	}
    }

</details>
