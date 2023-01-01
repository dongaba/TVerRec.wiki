## 概要

https://tver.jp/newer/drama にアクセスした際に表示されるコンテンツを取得することが可能。  
新着情報はジャンルがドラマに設定されている番組から抽出される。  
基本的にページに表示されるコンテンツの全てが取得可能。

## メソッド

GETT

## エンドポイント

https://service-api.tver.jp/api/v1/callNewerDetail/drama

## ヘッダ

| パラメータ           | 値  | 備考 |
| -------------------- | --- | ---- |
| x-tver-platform-type | web |      |

## パラメータ

特に設定不要

## サンプルコード

    $headers = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
    $headers.Add("x-tver-platform-type", " web")
    $response = Invoke-RestMethod 'https://service-api.tver.jp/api/v1/callNewerDetail/drama' -Method 'GET' -Headers $headers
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
    			"type": "newer",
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
    						"id": "epasik5zn1",
    						"version": 7,
    						"title": "第７話：酒盗にハートを盗まれて",
    						"endAt": 1673794740,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "失恋めし",
    						"isAvailable": true,
    						"broadcasterName": "読売テレビ",
    						"productionProviderName": "読売テレビ"
    					},
    					"startAt": 1672594200,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep7l4t7n52",
    						"version": 6,
    						"title": "第８話：塩っぱい焼きそばパン",
    						"endAt": 1673794740,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "失恋めし",
    						"isAvailable": true,
    						"broadcasterName": "読売テレビ",
    						"productionProviderName": "読売テレビ"
    					},
    					"startAt": 1672594200,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep201hbhl7",
    						"version": 19,
    						"title": "　",
    						"endAt": 1673794740,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "正しい恋の始めかた",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672590180,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epyasq1i34",
    						"version": 8,
    						"title": "第6話 「【妻目線】あなたの速さについていけないことがある」",
    						"endAt": 1673189940,
    						"broadcastDateLabel": "",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 3,
    						"seriesTitle": "息をひそめて",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672585200,
    					"endAt": 1673189940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epwldwdjew",
    						"version": 13,
    						"title": "第7話《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
    						"endAt": 1673706540,
    						"broadcastDateLabel": "2008年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ゴンゾウ～伝説の刑事",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672585200,
    					"endAt": 1673706540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epw3p7i1su",
    						"version": 6,
    						"title": "第9話 希望",
    						"endAt": 1673179140,
    						"broadcastDateLabel": "2019年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "新しい王様 Season2",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672585200,
    					"endAt": 1673179140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eptxh0375x",
    						"version": 8,
    						"title": "第4話 「この町のことが好きじゃなかった」",
    						"endAt": 1673189940,
    						"broadcastDateLabel": "",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 3,
    						"seriesTitle": "息をひそめて",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672585200,
    					"endAt": 1673189940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eptigxjbtd",
    						"version": 5,
    						"title": "第二話 未来との選択",
    						"endAt": 1673794740,
    						"broadcastDateLabel": "2011年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "JIN -仁- 完結編",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672585200,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epkg9lixlz",
    						"version": 13,
    						"title": "最終話《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
    						"endAt": 1673706540,
    						"broadcastDateLabel": "2008年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ゴンゾウ～伝説の刑事",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672585200,
    					"endAt": 1673706540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epk0fs11el",
    						"version": 14,
    						"title": "第6話《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
    						"endAt": 1673706540,
    						"broadcastDateLabel": "2008年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ゴンゾウ～伝説の刑事",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672585200,
    					"endAt": 1673706540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ephylutik5",
    						"version": 13,
    						"title": "第9話《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
    						"endAt": 1673706540,
    						"broadcastDateLabel": "2008年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ゴンゾウ～伝説の刑事",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672585200,
    					"endAt": 1673706540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epap4eezt8",
    						"version": 13,
    						"title": "第8話《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
    						"endAt": 1673706540,
    						"broadcastDateLabel": "2008年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ゴンゾウ～伝説の刑事",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672585200,
    					"endAt": 1673706540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep7hl8n632",
    						"version": 8,
    						"title": "第5話 「【夫目線】たまに遠く感じる、君のことが」",
    						"endAt": 1673189940,
    						"broadcastDateLabel": "",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 3,
    						"seriesTitle": "息をひそめて",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672585200,
    					"endAt": 1673189940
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
    					"startAt": 1672582680,
    					"endAt": 1673438340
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
    					"startAt": 1672570800,
    					"endAt": 1673002740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epm0g7gp5m",
    						"version": 6,
    						"title": "第2話　HIPHOPは涙のあとに",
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
    					"startAt": 1672570800,
    					"endAt": 1673002740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep96ckc0kt",
    						"version": 6,
    						"title": "第3話　美女と爆弾と遊園地",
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
    					"startAt": 1672570800,
    					"endAt": 1673002740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epgaasoolp",
    						"version": 3,
    						"title": "第10話 栃木県宇都宮市のもつ煮込みとハムカツ",
    						"endAt": 1673171699,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ Season9",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "ＢＳテレ東"
    					},
    					"startAt": 1672566900,
    					"endAt": 1673171699
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epjy4nq9bp",
    						"version": 4,
    						"title": "第5話「路標」",
    						"endAt": 1673794799,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "警視庁強行犯係・樋口顕《今野敏サスペンス》",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672560006,
    					"endAt": 1673794799
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epvvbbo3c3",
    						"version": 4,
    						"title": "第4話「海風」",
    						"endAt": 1673794799,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "警視庁強行犯係・樋口顕《今野敏サスペンス》",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672560005,
    					"endAt": 1673794799
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epsbvlfbfk",
    						"version": 3,
    						"title": "第6話 今、キスしたい……",
    						"endAt": 1673794799,
    						"broadcastDateLabel": "5月12日(木)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "花嫁未満エスケープ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672560004,
    					"endAt": 1673794799
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep18yi70xh",
    						"version": 3,
    						"title": "第5話 もう逃げないって決めたのに……",
    						"endAt": 1673794799,
    						"broadcastDateLabel": "5月5日(木)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "花嫁未満エスケープ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672560003,
    					"endAt": 1673794799
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep5ncv2pwl",
    						"version": 2,
    						"title": "第6話",
    						"endAt": 1673794799,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ごほうびごはん",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "ＢＳテレ東 ほか"
    					},
    					"startAt": 1672560002,
    					"endAt": 1673794799
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eppqo6w2d0",
    						"version": 2,
    						"title": "第5話",
    						"endAt": 1673794799,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ごほうびごはん",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "ＢＳテレ東 ほか"
    					},
    					"startAt": 1672560001,
    					"endAt": 1673794799
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep7ywrrrmq",
    						"version": 5,
    						"title": "#11 女と男、男と女。",
    						"endAt": 1673708340,
    						"broadcastDateLabel": "2002年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "私立探偵 濱マイク",
    						"isAvailable": true,
    						"broadcasterName": "読売テレビ",
    						"productionProviderName": "読売テレビ"
    					},
    					"startAt": 1672556400,
    					"endAt": 1673708340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep4p3qs44s",
    						"version": 7,
    						"title": "#9 ラストゲーム開幕！詐欺師が大集結",
    						"endAt": 1673708340,
    						"broadcastDateLabel": "2019年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "チート～詐欺師の皆さん、ご注意ください～",
    						"isAvailable": true,
    						"broadcasterName": "読売テレビ",
    						"productionProviderName": "読売テレビ"
    					},
    					"startAt": 1672556400,
    					"endAt": 1673708340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep5urmdnuj",
    						"version": 2,
    						"title": "第12話（最終回） 東京都中央区八丁堀のニラ玉ライスとエビチリ",
    						"endAt": 1673794799,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ Season7",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672542001,
    					"endAt": 1673794799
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
    					"startAt": 1672542000,
    					"endAt": 1673362740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep7k6psbs1",
    						"version": 2,
    						"title": "第11話 千葉県千葉市の特製ニンニクスープと生鮭のバター焼き",
    						"endAt": 1673794799,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ Season7",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672542000,
    					"endAt": 1673794799
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep238ivsnr",
    						"version": 4,
    						"title": "第10話 韓国ソウル特別市の骨付き豚カルビとおかずの群れ",
    						"endAt": 1673794799,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ Season7",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672533002,
    					"endAt": 1673794799
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epw8vc97tn",
    						"version": 3,
    						"title": "第9話 韓国チョンジュ市の納豆チゲとセルフビビンパ",
    						"endAt": 1673794799,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ Season7",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672533001,
    					"endAt": 1673794799
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eppubxvj32",
    						"version": 2,
    						"title": "第8話 東京都中野区百軒横丁のチキン南蛮と地鶏もも串",
    						"endAt": 1673794799,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ Season7",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672533000,
    					"endAt": 1673794799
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
    					"startAt": 1672509600,
    					"endAt": 1673794799
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epxtfcphya",
    						"version": 38,
    						"title": "第8話《栗山千明 出演「リエゾン」1/20（金）スタート記念》",
    						"endAt": 1674224040,
    						"broadcastDateLabel": "2022年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "遺留捜査 （2022）",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672498800,
    					"endAt": 1674224040
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epwiitklue",
    						"version": 41,
    						"title": "第7話《栗山千明 出演「リエゾン」1/20（金）スタート記念》",
    						"endAt": 1674224040,
    						"broadcastDateLabel": "2022年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "遺留捜査 （2022）",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672498800,
    					"endAt": 1674224040
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epuz90t06t",
    						"version": 5,
    						"title": "#９「福島編」",
    						"endAt": 1673708340,
    						"broadcastDateLabel": "",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 3,
    						"seriesTitle": "#居酒屋新幹線",
    						"isAvailable": true,
    						"broadcasterName": "MBS毎日放送",
    						"productionProviderName": "MBS毎日放送"
    					},
    					"startAt": 1672498800,
    					"endAt": 1673708340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eprlogt0r7",
    						"version": 27,
    						"title": "《ディーン･フジオカ 出演「星降る夜に」1/17（火）スタート記念》",
    						"endAt": 1673956740,
    						"broadcastDateLabel": "2022年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "津田梅子～お札になった留学生～",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672498800,
    					"endAt": 1673956740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epr6m3ot87",
    						"version": 41,
    						"title": "最終回《栗山千明 出演「リエゾン」1/20（金）スタート記念》",
    						"endAt": 1674224040,
    						"broadcastDateLabel": "2022年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "遺留捜査 （2022）",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672498800,
    					"endAt": 1674224040
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epojjjwnvv",
    						"version": 38,
    						"title": "第9話《栗山千明 出演「リエゾン」1/20（金）スタート記念》",
    						"endAt": 1674224040,
    						"broadcastDateLabel": "2022年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "遺留捜査 （2022）",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672498800,
    					"endAt": 1674224040
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epiep7id2k",
    						"version": 8,
    						"title": "第10話 消えた思い出",
    						"endAt": 1673189940,
    						"broadcastDateLabel": "2007年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "花より男子2(リターンズ)",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672498800,
    					"endAt": 1673189940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epcb5618au",
    						"version": 29,
    						"title": "前編《長井短 出演「星降る夜に」1/17（火）スタート記念》",
    						"endAt": 1673956740,
    						"broadcastDateLabel": "2019年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "スペシャルドラマ『離婚なふたり』",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672498800,
    					"endAt": 1673956740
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
    					"startAt": 1672498800,
    					"endAt": 1673614740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epapkfwnmh",
    						"version": 36,
    						"title": "第6話《栗山千明 出演「リエゾン」1/20（金）スタート記念》",
    						"endAt": 1674224040,
    						"broadcastDateLabel": "2022年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "遺留捜査 （2022）",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672498800,
    					"endAt": 1674224040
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
    					"startAt": 1672498800,
    					"endAt": 1673614740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep31hnki21",
    						"version": 29,
    						"title": "後編《長井短 出演「星降る夜に」1/17（火）スタート記念》",
    						"endAt": 1673956740,
    						"broadcastDateLabel": "2019年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "スペシャルドラマ『離婚なふたり』",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672498800,
    					"endAt": 1673956740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep1y03r43e",
    						"version": 5,
    						"title": "#10「新青森編・エピソード０」",
    						"endAt": 1673708340,
    						"broadcastDateLabel": "",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 3,
    						"seriesTitle": "#居酒屋新幹線",
    						"isAvailable": true,
    						"broadcasterName": "MBS毎日放送",
    						"productionProviderName": "MBS毎日放送"
    					},
    					"startAt": 1672498800,
    					"endAt": 1673708340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep1oau7ql6",
    						"version": 7,
    						"title": "最終話 私たちが二度と会わなくなっても",
    						"endAt": 1673614740,
    						"broadcastDateLabel": "2019年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "G線上のあなたと私",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672498800,
    					"endAt": 1673614740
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
    					"startAt": 1672498800,
    					"endAt": 1673362740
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
    					"startAt": 1672497000,
    					"endAt": 1673103599
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epw2d4h4n2",
    						"version": 23,
    						"title": "『パスワードが知りたい』主演：木村多江",
    						"endAt": 1673096340,
    						"broadcastDateLabel": "10月9日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ノンレムの窓",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672484400,
    					"endAt": 1673096340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epoyqv44wa",
    						"version": 23,
    						"title": "『未来から来た男』主演：窪田正孝",
    						"endAt": 1673096340,
    						"broadcastDateLabel": "10月9日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ノンレムの窓",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672484400,
    					"endAt": 1673096340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epjeypv23j",
    						"version": 23,
    						"title": "『放送禁止用語』主演：木村文乃",
    						"endAt": 1673096340,
    						"broadcastDateLabel": "10月9日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ノンレムの窓",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672484400,
    					"endAt": 1673096340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep529n83f9",
    						"version": 3,
    						"title": "第4話 結婚したいって思った事ある？",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "4月28日(木)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "花嫁未満エスケープ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672473613,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epeg5d2fmp",
    						"version": 3,
    						"title": "第3話 自然消滅が正解……？",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "4月21日(木)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "花嫁未満エスケープ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672473612,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep492p0lhb",
    						"version": 3,
    						"title": "第4話",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ごほうびごはん",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "ＢＳテレ東 ほか"
    					},
    					"startAt": 1672473610,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eps2dvxams",
    						"version": 4,
    						"title": "第3話",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ごほうびごはん",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "ＢＳテレ東 ほか"
    					},
    					"startAt": 1672473609,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eps549886f",
    						"version": 3,
    						"title": "第6話（最終回）",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "38歳バツイチ独身女がマッチングアプリをやってみた結果日記",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672473608,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep6i43781k",
    						"version": 3,
    						"title": "第5話",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "38歳バツイチ独身女がマッチングアプリをやってみた結果日記",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672473607,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep3l8yg68e",
    						"version": 3,
    						"title": "第4話",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "38歳バツイチ独身女がマッチングアプリをやってみた結果日記",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672473606,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epnuglxfu7",
    						"version": 4,
    						"title": "第6話 アイシスの村",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "2012年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "勇者ヨシヒコと悪霊の鍵",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672473605,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epjbw7k6a1",
    						"version": 2,
    						"title": "第5話 サクーラの村",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "2012年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "勇者ヨシヒコと悪霊の鍵",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672473604,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epbclr2fk0",
    						"version": 2,
    						"title": "第4話 トロダーンの村",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "2012年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "勇者ヨシヒコと悪霊の鍵",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672473603,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epbf0xti9s",
    						"version": 2,
    						"title": "第3話 ドレープの村",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "2012年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "勇者ヨシヒコと悪霊の鍵",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672473602,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ephc6f1n88",
    						"version": 2,
    						"title": "第2話 ガンザの村",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "2012年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "勇者ヨシヒコと悪霊の鍵",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672473601,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epfvzketz8",
    						"version": 3,
    						"title": "第1話 カボイの村",
    						"endAt": 1673881199,
    						"broadcastDateLabel": "2012年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "勇者ヨシヒコと悪霊の鍵",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672473600,
    					"endAt": 1673881199
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epw8imnra0",
    						"version": 5,
    						"title": "#10 1分間700円",
    						"endAt": 1673621940,
    						"broadcastDateLabel": "2002年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "私立探偵 濱マイク",
    						"isAvailable": true,
    						"broadcasterName": "読売テレビ",
    						"productionProviderName": "読売テレビ"
    					},
    					"startAt": 1672470000,
    					"endAt": 1673621940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epsrmaohuc",
    						"version": 6,
    						"title": "#2",
    						"endAt": 1673621940,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "おじさんはカワイイものがお好き。",
    						"isAvailable": true,
    						"broadcasterName": "読売テレビ",
    						"productionProviderName": "読売テレビ"
    					},
    					"startAt": 1672470000,
    					"endAt": 1673621940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epir75b24y",
    						"version": 9,
    						"title": "#5 禁断バディ解消⁉ 失踪事件驚愕の真相",
    						"endAt": 1673621940,
    						"broadcastDateLabel": "2022年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "ケイ×ヤク −あぶない相棒−",
    						"isAvailable": true,
    						"broadcasterName": "読売テレビ",
    						"productionProviderName": "読売テレビ"
    					},
    					"startAt": 1672470000,
    					"endAt": 1673621940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep6pwh7v9u",
    						"version": 3,
    						"title": "激走！ 絶景絶品・年忘れロードムービー",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ 大晦日スペシャル",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672461000,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epw4ujs16f",
    						"version": 11,
    						"title": "#8 3つの運命",
    						"endAt": 1673103540,
    						"broadcastDateLabel": "2015年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "医師たちの恋愛事情",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672457400,
    					"endAt": 1673103540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eput3j8xxa",
    						"version": 13,
    						"title": "#8 彼らとともに夏が去る",
    						"endAt": 1673103540,
    						"broadcastDateLabel": "1997年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ビーチボーイズ",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672457400,
    					"endAt": 1673103540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eps28f8q58",
    						"version": 11,
    						"title": "#9 おめでとう、おにいちゃん",
    						"endAt": 1673103540,
    						"broadcastDateLabel": "1994年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "妹よ",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672457400,
    					"endAt": 1673103540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epibap50yf",
    						"version": 10,
    						"title": "#8 節約で始まる恋！？",
    						"endAt": 1673103540,
    						"broadcastDateLabel": "2009年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "アタシんちの男子",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672457400,
    					"endAt": 1673103540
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
    					"startAt": 1672457400,
    					"endAt": 1673103540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epqtl9y28h",
    						"version": 2,
    						"title": "第7話 東京都墨田区東向島の納豆のピザと辛いパスタ",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ Season7",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672455603,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epmszch18g",
    						"version": 2,
    						"title": "第6話 千葉県浦安市の真っ黒な銀だらの煮付定食",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ Season7",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672455602,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epn6q12szt",
    						"version": 2,
    						"title": "第5話 東京都荒川区三河島の緑と赤の麻婆豆腐",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ Season7",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672455601,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eph8cev6p7",
    						"version": 4,
    						"title": "第4話 群馬県甘楽郡下仁田町のタンメンと豚すき焼き",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ Season7",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672455600,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eph675buhx",
    						"version": 8,
    						"title": "Vol.10「悲劇」",
    						"endAt": 1673276340,
    						"broadcastDateLabel": "1995年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "愛していると言ってくれ",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672455600,
    					"endAt": 1673276340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep74457sy3",
    						"version": 12,
    						"title": "STORY8 暴行疑惑…大会への出場取消し!?世界中が疑っても仲間を信じる!!",
    						"endAt": 1673276340,
    						"broadcastDateLabel": "2018年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "チア☆ダン",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672455600,
    					"endAt": 1673276340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epx20flla9",
    						"version": 3,
    						"title": "第3話 東京都港区南麻布のチョリソのケソフンディードと鶏肉のピピアンベルデ",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ Season7",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672446602,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epeuwscbf5",
    						"version": 3,
    						"title": "第2話 東京都世田谷区経堂の一人バイキング",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ Season7",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672446601,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epreqv0s0u",
    						"version": 4,
    						"title": "第1話 埼玉県上尾市本町の肩ロースかつ定食",
    						"endAt": 1673708399,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "孤独のグルメ Season7",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672446600,
    					"endAt": 1673708399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epj8uqo5nj",
    						"version": 7,
    						"title": "#8｢不意打ちキス!私が主婦でなくなる日｣",
    						"endAt": 1673276340,
    						"broadcastDateLabel": "2011年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "専業主婦探偵～私はシャドウ",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672441200,
    					"endAt": 1673276340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep0nj76f6x",
    						"version": 8,
    						"title": "第8話 好きな人と距離を縮める方法教えます",
    						"endAt": 1673276340,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "私 結婚できないんじゃなくて､しないんです",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672441200,
    					"endAt": 1673276340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epax2buuyl",
    						"version": 4,
    						"title": "第二部",
    						"endAt": 1674917999,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "大江戸捜査網2015～隠密同心、悪を斬る！",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672440300,
    					"endAt": 1674917999
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epygmgxpzs",
    						"version": 3,
    						"title": "晩酌の流儀 年末スペシャル～一年の最後に、最高の一杯を～",
    						"endAt": 1673017199,
    						"broadcastDateLabel": "12月30日(金)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "晩酌の流儀",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672417800,
    					"endAt": 1673017199
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epze6ubgef",
    						"version": 37,
    						"title": "episode6《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
    						"endAt": 1673706540,
    						"broadcastDateLabel": "2019年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "東京独身男子",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672412400,
    					"endAt": 1673706540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epz0399han",
    						"version": 29,
    						"title": "8《光石研 出演「星降る夜に」1/17（火）スタート記念》",
    						"endAt": 1673956740,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "桜の塔",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672412400,
    					"endAt": 1673956740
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
    					"startAt": 1672412400,
    					"endAt": 1673179140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epxkmjz1ge",
    						"version": 11,
    						"title": "最終話「しあわせな結婚記念日」",
    						"endAt": 1673179140,
    						"broadcastDateLabel": "3月25日(金)放送分",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "妻、小学生になる。",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672412400,
    					"endAt": 1673179140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epxj6zr2m9",
    						"version": 30,
    						"title": "7《光石研 出演「星降る夜に」1/17（火）スタート記念》",
    						"endAt": 1673956740,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "桜の塔",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672412400,
    					"endAt": 1673956740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epvghwvz1h",
    						"version": 22,
    						"title": "＃7《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
    						"endAt": 1673706540,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "グ・ラ・メ！～総理の料理番～",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672412400,
    					"endAt": 1673706540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epusv5fvbr",
    						"version": 24,
    						"title": "＃6《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
    						"endAt": 1673706540,
    						"broadcastDateLabel": "2016年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "グ・ラ・メ！～総理の料理番～",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672412400,
    					"endAt": 1673706540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epsz4nu4jx",
    						"version": 7,
    						"title": "第9話 女子力なめんな",
    						"endAt": 1673276340,
    						"broadcastDateLabel": "2019年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "G線上のあなたと私",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672412400,
    					"endAt": 1673276340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epqfokytg2",
    						"version": 7,
    						"title": "第9話 切ない雨の別れ",
    						"endAt": 1673103540,
    						"broadcastDateLabel": "2007年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "花より男子2(リターンズ)",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672412400,
    					"endAt": 1673103540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epq0ygp3er",
    						"version": 29,
    						"title": "最終話《光石研 出演「星降る夜に」1/17（火）スタート記念》",
    						"endAt": 1673956740,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": true,
    						"ribbonID": 0,
    						"seriesTitle": "桜の塔",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672412400,
    					"endAt": 1673956740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epnckawd0e",
    						"version": 8,
    						"title": "最終話 かたち あるもの",
    						"endAt": 1673179140,
    						"broadcastDateLabel": "2004年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "世界の中心で、愛をさけぶ",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672412400,
    					"endAt": 1673179140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epmaitlhyt",
    						"version": 36,
    						"title": "Final episode《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
    						"endAt": 1673706540,
    						"broadcastDateLabel": "2019年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "東京独身男子",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672412400,
    					"endAt": 1673706540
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
    					"startAt": 1672412400,
    					"endAt": 1673179140
    				}
    			]
    		}
    	}
    }

</details>
