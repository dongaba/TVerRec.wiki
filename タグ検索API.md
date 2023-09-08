## 概要

TVer でコンテンツ管理に使用されているタグの情報を使って番組を検索することが可能。  
基本的にホームページに表示されるコンテンツの全てが取得可能。

## メソッド

GET

## エンドポイント

`https://platform-api.tver.jp/service/api/v1/callTagSearch/{タグ}`

エンドポイントの{タグ}には以下のようなタグを指定できます。

| ジャンル               | {タグ}に入れる文字列 | 備考 |
| ---------------------- | -------------------- | ---- |
| ドラマ                 | drama                |      |
| バラエティ             | variety              |      |
| アニメ                 | anime                |      |
| 報道・ドキュメンタリー | news_documentary     |      |
| スポーツ               | sports               |      |
| その他                 | other                |      |

タグは他にもあり、[[検索フィルタ取得API]]で`tags`として取得できるフィルタ条件(`id`部分)などが指定可能です。  
現状では指定可能なタグの全数を調べる方法は見つけられていません。

##ヘッダ

| パラメータ           | 値  | 備考 |
| -------------------- | --- | ---- |
| x-tver-platform-type | web |      |

##パラメータ

| パラメータ       | 値               | 備考                                |
| ---------------- | ---------------- | ----------------------------------- |
| platform_uid     | {platform_uid}   | トークン取得 API で取得した UID     |
| toplatform_token | {platform_token} | トークン取得 API で取得したトークン |

## サンプルコード

    $headers = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
    $headers.Add("x-tver-platform-type", " web")
    $response = Invoke-RestMethod 'https://platform-api.tver.jp/service/api/v1/callTagSearch/drama?platform_uid=8d8a061474d74199b3aaa6a1e326cf1719aa&platform_token=84eu8sxijdp4o2m1xumeyd1j7obe08n2zujf54qg' -Method 'GET' -Headers $headers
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
    				"isLater": false
    			},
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep1n9jk9rx",
    					"version": 22,
    					"title": "最終回《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epf86ral8j",
    					"version": 32,
    					"title": "5《光石研 出演「星降る夜に」1/17（火）スタート記念》",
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9optlaer",
    					"version": 29,
    					"title": "6《光石研 出演「星降る夜に」1/17（火）スタート記念》",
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epao2lu4p8",
    					"version": 36,
    					"title": "episode5《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5u29l1ev",
    					"version": 8,
    					"title": "第八話 最終章～安楽死",
    					"endAt": 1673276340,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "獣医ドリトル",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epiwa2ao77",
    					"version": 7,
    					"title": "#8 いざ女子高生日本一決定戦",
    					"endAt": 1673276340,
    					"broadcastDateLabel": "2005年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "花より男子",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2g773fyp",
    					"version": 23,
    					"title": "＃5《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6z11zuqm",
    					"version": 36,
    					"title": "episode7《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epa66b5tjy",
    					"version": 10,
    					"title": "第8話｢日本人大移民計画｣",
    					"endAt": 1673276340,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "日本沈没ー希望のひとー",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep43tdbrvf",
    					"version": 5,
    					"title": "#5",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9y2ik7zn",
    					"version": 10,
    					"title": "第8話",
    					"endAt": 1673441940,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "トドメの接吻",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eph4cp4txp",
    					"version": 10,
    					"title": "第9話",
    					"endAt": 1673441940,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "トドメの接吻",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epl1fxm8hf",
    					"version": 14,
    					"title": "第9話",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ホタルノヒカリ2",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epunrjshcu",
    					"version": 14,
    					"title": "第8話",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2007年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ホタルノヒカリ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2w8clmxj",
    					"version": 5,
    					"title": "シーズン2　第1話",
    					"endAt": 1674817140,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "いつかティファニーで朝食を",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6e6gptmw",
    					"version": 15,
    					"title": "第10話(最終話)",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2007年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ホタルノヒカリ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep88161akn",
    					"version": 11,
    					"title": "第9話",
    					"endAt": 1673441940,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "東京タラレバ娘",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdexum8x6",
    					"version": 5,
    					"title": "#6",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkr7ph3pc",
    					"version": 14,
    					"title": "第11話(最終話)",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ホタルノヒカリ2",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmro3dl17",
    					"version": 11,
    					"title": "第10話(最終話)",
    					"endAt": 1673441940,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "東京タラレバ娘",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epny9t6lj8",
    					"version": 12,
    					"title": "第9話",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2007年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ホタルノヒカリ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epxhcf58ir",
    					"version": 11,
    					"title": "第8話",
    					"endAt": 1673441940,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "東京タラレバ娘",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzi8h2sgw",
    					"version": 5,
    					"title": "第10話(最終話)",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "THE LAST COP／ラストコップ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0lssjlkn",
    					"version": 5,
    					"title": "第8話",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "イノセンス 冤罪弁護士",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2mo73f2b",
    					"version": 5,
    					"title": "#8",
    					"endAt": 1673441940,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "お迎えデス。",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep88wx7xce",
    					"version": 5,
    					"title": "シーズン2　第2話",
    					"endAt": 1673002740,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "いつかティファニーで朝食を",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplwqm41an",
    					"version": 5,
    					"title": "シーズン2　第3話",
    					"endAt": 1673002740,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "いつかティファニーで朝食を",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epr5cxk4xe",
    					"version": 11,
    					"title": "第11話(最終話)",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ギャルサー",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5ckggbpp",
    					"version": 5,
    					"title": "第9話",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9jknw3m7",
    					"version": 5,
    					"title": "第9話",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ギャルサー",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdfgw3vln",
    					"version": 5,
    					"title": "第9話",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "THE LAST COP／ラストコップ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmfgv88g0",
    					"version": 10,
    					"title": "第10話(最終話)",
    					"endAt": 1673441940,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "トドメの接吻",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epp21jvr1g",
    					"version": 5,
    					"title": "第10話(最終話)",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epq46qoucv",
    					"version": 5,
    					"title": "第8話",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ギャルサー",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epvcoc5toh",
    					"version": 7,
    					"title": "第6話",
    					"endAt": 1673002740,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "先に生まれただけの僕",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epyuz8soqb",
    					"version": 7,
    					"title": "第7話",
    					"endAt": 1673002740,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ザ・クイズショウ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep05o18ipz",
    					"version": 8,
    					"title": "第6話",
    					"endAt": 1673002740,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ザ・クイズショウ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5exthj6g",
    					"version": 6,
    					"title": "#9(最終話)",
    					"endAt": 1673441940,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "お迎えデス。",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8pp4043q",
    					"version": 5,
    					"title": "第9話",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "イノセンス 冤罪弁護士",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epaizgo4zx",
    					"version": 5,
    					"title": "第10話",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ギャルサー",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epguwn6v5q",
    					"version": 5,
    					"title": "第10話(最終話)",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "イノセンス 冤罪弁護士",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epl7ad27lu",
    					"version": 12,
    					"title": "第10話",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ホタルノヒカリ2",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ept2grxk0p",
    					"version": 5,
    					"title": "第8話",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "THE LAST COP／ラストコップ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epxc1c1rbp",
    					"version": 7,
    					"title": "第7話",
    					"endAt": 1673002740,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "先に生まれただけの僕",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3zh6d3t0",
    					"version": 16,
    					"title": "《1/3（火）よる9時 シリーズファイナル放送記念》",
    					"endAt": 1673708340,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "DOCTORS～最強の名医～　2021新春スペシャル",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epuwnostsa",
    					"version": 3,
    					"title": "不便な便利屋 2016 初雪",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不便な便利屋",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eptmvsa4d7",
    					"version": 2,
    					"title": "第8話（最終回） 理想のオトコとは？",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "理想のオトコ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epuzzwhqob",
    					"version": 2,
    					"title": "第7話 すれ違う2人",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "理想のオトコ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epn37hr1y5",
    					"version": 4,
    					"title": "第2話 元カレに合鍵を渡されて……",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "4月14日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "花嫁未満エスケープ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9n3e3nfo",
    					"version": 3,
    					"title": "第1話 なんで結婚できないの？",
    					"endAt": 1674053999,
    					"broadcastDateLabel": "4月7日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "花嫁未満エスケープ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epppe1pxk4",
    					"version": 3,
    					"title": "第2話",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ごほうびごはん",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "ＢＳテレ東 ほか"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eponbct6vd",
    					"version": 3,
    					"title": "第1話",
    					"endAt": 1674053999,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ごほうびごはん",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "ＢＳテレ東 ほか"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epccv9d2e2",
    					"version": 7,
    					"title": "#8 黒幕＆嘘つきは？アイドルも餌食に",
    					"endAt": 1673535540,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チート～詐欺師の皆さん、ご注意ください～",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9adouen3",
    					"version": 5,
    					"title": "#9 ２１世紀の男～ミスター・ニッポン～",
    					"endAt": 1673535540,
    					"broadcastDateLabel": "2002年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "私立探偵 濱マイク",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epgc1tdyjn",
    					"version": 2,
    					"title": "第12話（最終回） 魔王の城下町、魔王の城",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "勇者ヨシヒコと魔王の城",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epw6ys4ny9",
    					"version": 2,
    					"title": "第11話 魔王の城下町",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "勇者ヨシヒコと魔王の城",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eptnfmqg6r",
    					"version": 2,
    					"title": "第10話 アマネの村",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "勇者ヨシヒコと魔王の城",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eppelb5ew5",
    					"version": 2,
    					"title": "第9話 妖精の城、神官の社",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "勇者ヨシヒコと魔王の城",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7m6yznr1",
    					"version": 2,
    					"title": "第8話 アキバラの村",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "勇者ヨシヒコと魔王の城",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epjngm6l6v",
    					"version": 2,
    					"title": "第7話 パゴラの村",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "勇者ヨシヒコと魔王の城",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5tcbw97y",
    					"version": 9,
    					"title": "#8 最終章突入！反撃の始まり",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "探偵の探偵",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7lfbpapc",
    					"version": 15,
    					"title": "#7 新たな恋、嫉妬、裏切り",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "1997年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "バージンロード",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqa8023k4",
    					"version": 7,
    					"title": "#7 二人きりの夜",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "流れ星",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2181nhhu",
    					"version": 7,
    					"title": "#5 天女伝説の秘湯の村で帰れない",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2002年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ホーム＆アウェイ",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep50j85ox7",
    					"version": 17,
    					"title": "#10 もう一人の天才、現れる！？",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ラジエーションハウス～放射線科の診断レポート～",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epfync3mw5",
    					"version": 13,
    					"title": "#5 月夜の告白とアイドル誕生！キングに芽生えた友情",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2008年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "Room Of King",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqvz8ixz4",
    					"version": 13,
    					"title": "#10 絶体絶命！！",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2014年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ビター・ブラッド～最悪で最強の親子刑事～",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epa61pr64c",
    					"version": 11,
    					"title": "#6 許せない関係",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "オーバー・タイム",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epur01wt3s",
    					"version": 6,
    					"title": "#7 危険な情事・・・愛人の逆襲",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不信のとき～ウーマン・ウォーズ～",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epyyg34q5l",
    					"version": 9,
    					"title": "#11 幸せのオーロラ",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2004年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ラストクリスマス",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epyyovzv12",
    					"version": 16,
    					"title": "#9 近づく過去からの罠",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "東京DOGS",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epchen5izy",
    					"version": 13,
    					"title": "#8 裏口入学問題の黒幕は根津の父親！？「親ガチャ」が握る運命",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ゴシップ＃彼女が知りたい本当の○○",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eprt2d33ec",
    					"version": 16,
    					"title": "#8 悲劇",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "氷の世界",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqj1a8d24",
    					"version": 12,
    					"title": "最終話《ドラマイズム》",
    					"endAt": 1672973940,
    					"broadcastDateLabel": "8月2日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ロマンス暴風域",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8sntvxl9",
    					"version": 5,
    					"title": "第22回 ｢芳美VS伸江｣",
    					"endAt": 1673578740,
    					"broadcastDateLabel": "2000年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "温泉へ行こう2",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epy8uk6qt5",
    					"version": 10,
    					"title": "第22話",
    					"endAt": 1673578800,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "キッズ･ウォー～ざけんなよ～",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "CBCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep638pwcpr",
    					"version": 4,
    					"title": "第一部",
    					"endAt": 1674831599,
    					"broadcastDateLabel": "12月30日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "大江戸捜査網2015～隠密同心、悪を斬る！",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7hxheq15",
    					"version": 7,
    					"title": "第9話 ついに明かされる真犯人!親友を殺したのはアイツだ",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep07m3h7on",
    					"version": 3,
    					"title": "第12話（最終回） 二人が選んだ未来とは……",
    					"endAt": 1672930799,
    					"broadcastDateLabel": "12月29日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "みなと商事コインランドリー",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "ＢＳテレ東"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep1hgii0b1",
    					"version": 7,
    					"title": "第10話 たすけてください…",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5ejux9g6",
    					"version": 21,
    					"title": "最終回《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "あのときキスしておけば",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5xj068h0",
    					"version": 10,
    					"title": "第9話 ｢義兄の意地｣",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "危険なビーナス",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6tv89b3m",
    					"version": 11,
    					"title": "第9話「妻、いなくなる。」",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "3月18日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "妻、小学生になる。",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8bupgqj2",
    					"version": 23,
    					"title": "第5話《久保田紗友 出演「ハマる男に蹴りたい女」1/14（土）スタート記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "先生を消す方程式。",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7sjznc2q",
    					"version": 10,
    					"title": "#10 君がいない",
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epwsgw6wyd",
    					"version": 9,
    					"title": "最終話 ｢義妹の正体｣",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "危険なビーナス",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epy0ajixjc",
    					"version": 57,
    					"title": "#5　オトナのだまし合い…新ゲーム開幕！《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "8月20日(土)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "トモダチゲームＲ４",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ephnp2woyr",
    					"version": 6,
    					"title": "第8話 再会",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "新しい王様 Season2",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epo1vno420",
    					"version": 21,
    					"title": "EPISODE 07《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "あのときキスしておけば",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epsfgq93g8",
    					"version": 21,
    					"title": "EPISODE 05《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "あのときキスしておけば",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep1zwacq1k",
    					"version": 23,
    					"title": "第6話《久保田紗友 出演「ハマる男に蹴りたい女」1/14（土）スタート記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "先生を消す方程式。",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqk7xnu0f",
    					"version": 23,
    					"title": "第7話《久保田紗友 出演「ハマる男に蹴りたい女」1/14（土）スタート記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "先生を消す方程式。",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7bec3vkm",
    					"version": 56,
    					"title": "#6　土下座で勝ち取れ4億円！エグいぞ大人の新ゲーム!!《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "8月27日(土)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "トモダチゲームＲ４",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epd39xhykd",
    					"version": 6,
    					"title": "第8話 ｢犯人の罠｣",
    					"endAt": 1673189940,
    					"broadcastDateLabel": "2014年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "家族狩り",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epj9790k78",
    					"version": 21,
    					"title": "EPISODE 06《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "あのときキスしておけば",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epjbuw1abb",
    					"version": 41,
    					"title": "最終回　ラストゲームは兄弟対決!?衝撃の黒幕判明！《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "9月10日(土)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "トモダチゲームＲ４",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epjoljjka3",
    					"version": 23,
    					"title": "最終話《久保田紗友 出演「ハマる男に蹴りたい女」1/14（土）スタート記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "先生を消す方程式。",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplozso67l",
    					"version": 46,
    					"title": "#7　最終章!! 悪魔vs天才vs人たらし…4億円を手にするのは!?《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "9月3日(土)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "トモダチゲームＲ４",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzytn6t6w",
    					"version": 6,
    					"title": "第8話 豪華ホテルに潜入!!消えた死体と密室の謎",
    					"endAt": 1673189940,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "潜入探偵トカゲ",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epgfnvev7c",
    					"version": 5,
    					"title": "Episode１０",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "7月10日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "The Usual Night　いつもの夜",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epytdazujl",
    					"version": 3,
    					"title": "第6話",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ラブコメの掟～こじらせ女子と年下男子～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epc1edvtts",
    					"version": 3,
    					"title": "第5話",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ラブコメの掟～こじらせ女子と年下男子～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epnlcfr3rk",
    					"version": 3,
    					"title": "第4話",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ラブコメの掟～こじらせ女子と年下男子～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epl5wv8vbl",
    					"version": 2,
    					"title": "第12話（最終回）",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不便な便利屋",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eprslkqm8b",
    					"version": 2,
    					"title": "第11話",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不便な便利屋",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epasm6qd3o",
    					"version": 3,
    					"title": "第10話",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不便な便利屋",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epl9ii136q",
    					"version": 2,
    					"title": "第8話 ホイルで包んだバースデイ",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ひとりキャンプで食って寝る",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epufz4je0i",
    					"version": 2,
    					"title": "第7話 西伊豆でコンビーフユッケ",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ひとりキャンプで食って寝る",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epi7wqrovu",
    					"version": 2,
    					"title": "第6話 ダブル味噌に猫も集う",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ひとりキャンプで食って寝る",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epjomwxya9",
    					"version": 2,
    					"title": "第5話 家キャンプでサバ缶づくし",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ひとりキャンプで食って寝る",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epuq9hnjky",
    					"version": 4,
    					"title": "第十二話（最終回）",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "11月25日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "闇芝居（生）",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epc930y4x8",
    					"version": 4,
    					"title": "第十一話",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "11月18日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "闇芝居（生）",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eppjpja8rc",
    					"version": 3,
    					"title": "第9話 新潟県・筒石駅「地下40m！ モグラ駅探検」",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "3月4日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "鉄オタ道子、2万キロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epz8f8j50x",
    					"version": 3,
    					"title": "第8話 鹿児島県・西大山駅 「JR最南端の駅へ」",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2月25日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "鉄オタ道子、2万キロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epjh1n8tix",
    					"version": 3,
    					"title": "第7話 北海道・渡島沼尻駅 「レトロ列車で秘境駅へ」",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2月18日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "鉄オタ道子、2万キロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep4wjpmhcr",
    					"version": 6,
    					"title": "第四話 新章〜真犯人迫る!?今こそ、家族を守れ",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "マイファミリー",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epz45rn888",
    					"version": 6,
    					"title": "第五話 あなたは共犯です!真実を握る人物現る",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "マイファミリー",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epwipcgpaw",
    					"version": 9,
    					"title": "#4 相棒の危機…失踪事件に衝撃の急展開",
    					"endAt": 1673449140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ケイ×ヤク −あぶない相棒−",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epstrah0g4",
    					"version": 6,
    					"title": "#1",
    					"endAt": 1673449140,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "おじさんはカワイイものがお好き。",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzx7j2pfa",
    					"version": 5,
    					"title": "#8 時よとまれ、君は美しい",
    					"endAt": 1673449140,
    					"broadcastDateLabel": "2002年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "私立探偵 濱マイク",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epy52w3pso",
    					"version": 10,
    					"title": "第3話　木村文乃主演！とっておきの京都を描く新感覚ドラマ！",
    					"endAt": 1675177199,
    					"broadcastDateLabel": "12月29日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ちょこっと京都に住んでみた。",
    					"isAvailable": true,
    					"broadcasterName": "テレビ大阪",
    					"productionProviderName": "テレビ大阪"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep354krtdk",
    					"version": 7,
    					"title": "第2話　木村文乃主演！とっておきの京都を描く新感覚ドラマ！",
    					"endAt": 1675177199,
    					"broadcastDateLabel": "12月29日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ちょこっと京都に住んでみた。",
    					"isAvailable": true,
    					"broadcasterName": "テレビ大阪",
    					"productionProviderName": "テレビ大阪"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epr8h9ui9v",
    					"version": 9,
    					"title": "第1話　木村文乃主演！とっておきの京都を描く新感覚ドラマ！",
    					"endAt": 1675177199,
    					"broadcastDateLabel": "12月29日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ちょこっと京都に住んでみた。",
    					"isAvailable": true,
    					"broadcasterName": "テレビ大阪",
    					"productionProviderName": "テレビ大阪"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0gv64eo3",
    					"version": 3,
    					"title": "第6話 ラムールの村",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "勇者ヨシヒコと魔王の城",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep62t705sh",
    					"version": 3,
    					"title": "第5話 オイッスの村",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "勇者ヨシヒコと魔王の城",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep371qra7d",
    					"version": 3,
    					"title": "第4話 川の上流、天女の岩",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "勇者ヨシヒコと魔王の城",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep85pdbgwc",
    					"version": 3,
    					"title": "第3話 キラナの村",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "勇者ヨシヒコと魔王の城",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eps2bzlj3i",
    					"version": 3,
    					"title": "第2話 マーニャの村",
    					"endAt": 1673535599,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "勇者ヨシヒコと魔王の城",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epej1gh87w",
    					"version": 3,
    					"title": "第1話 カボイの村",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "勇者ヨシヒコと魔王の城",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epcgbopg2m",
    					"version": 9,
    					"title": "#8 妻の追及・・・修羅場がはじまる",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2014年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "昼顔～平日午後3時の恋人たち～",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epeb8p8fqw",
    					"version": 15,
    					"title": "#7 キスで気づく本心",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2005年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "スローダンス",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epa6m4nrnd",
    					"version": 14,
    					"title": "#10 感動の最終回！命を守る航空管制官",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2012年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "TOKYOエアポート～東京空港管制保安部～",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdby9lg6l",
    					"version": 6,
    					"title": "#8 ナイテタッテ",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2012年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "主に泣いてます",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epgjlflf0o",
    					"version": 17,
    					"title": "#7 女vs女の心理戦！",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BOSS 配信バージョン",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0kjo9utg",
    					"version": 14,
    					"title": "#7 君の傍にいたい",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "好きな人がいること",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep61bjkukn",
    					"version": 11,
    					"title": "#7 急接近にドキッ！",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "アタシんちの男子",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7y7egy44",
    					"version": 11,
    					"title": "#7 今夜、反撃開始！！",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "医師たちの恋愛事情",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epq9lv0fz3",
    					"version": 12,
    					"title": "#8 王子様の告白",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "1994年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "妹よ",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epry13z5to",
    					"version": 14,
    					"title": "#8 君を待つ夜に・・・",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "1998年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "WITH LOVE",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8ec349u6",
    					"version": 7,
    					"title": "【予告①】1月14日(土)21時 ~ 放送予定",
    					"endAt": 1673697540,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "イチケイのカラス　スペシャル",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epg8inhadm",
    					"version": 9,
    					"title": "最終話",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2001年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "恋がしたい 恋がしたい 恋がしたい",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep30apwi2u",
    					"version": 8,
    					"title": "THE LAST1(#10) 愛よりも優しく",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2002年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "愛なんていらねえよ､夏",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epsp1t4evg",
    					"version": 5,
    					"title": "第21回 ｢聖夜のキス｣",
    					"endAt": 1673492340,
    					"broadcastDateLabel": "2000年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "温泉へ行こう2",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8kw6n20x",
    					"version": 7,
    					"title": "【予告②】1月14日(土)21時 ~ 放送予定",
    					"endAt": 1673697540,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "イチケイのカラス　スペシャル",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epv0965o2h",
    					"version": 9,
    					"title": "第21話",
    					"endAt": 1673492400,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "キッズ･ウォー～ざけんなよ～",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "CBCテレビ"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epure0mxnc",
    					"version": 16,
    					"title": "第一夜「シンガロング！」",
    					"endAt": 1673449140,
    					"broadcastDateLabel": "12月27日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "生ドラ！東京は24時",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7d6vhpig",
    					"version": 7,
    					"title": "第三話 誘拐事件遂に完結へ 直接対決、娘を返せ!",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "マイファミリー",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep73cz0rvq",
    					"version": 7,
    					"title": "第二話 絶体絶命からの逆転 愛を信じるか裏切りか 家族に訪れる結末…",
    					"endAt": 1674485940,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "マイファミリー",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8yet9xdh",
    					"version": 7,
    					"title": "第一話 今こそ、家族を守れ 前代未聞の完全誘拐⁉︎子供の未来の為に闘う家族の愛と絆の物語",
    					"endAt": 1674485940,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "マイファミリー",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdvmmpjig",
    					"version": 8,
    					"title": "The Last＆The Everlasting Mystery 死の味のキス",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ケイゾク",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epark33pfk",
    					"version": 8,
    					"title": "第11話 戦場!",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2003年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ブラックジャックによろしく",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epk3h7tsox",
    					"version": 7,
    					"title": "～涙のがん病棟編～",
    					"endAt": 1673179140,
    					"broadcastDateLabel": "2004年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ブラックジャックによろしく～涙のがん病棟編～",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3822aad2",
    					"version": 14,
    					"title": "第5話《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdnm6n296",
    					"version": 6,
    					"title": "第7話 ｢真犯人!｣",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "2014年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "家族狩り",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epnvmpj85r",
    					"version": 5,
    					"title": "第一話 時空を超えた愛と命の物語～ 歴史の針が今､再び動き出す…人は人でしか救えない",
    					"endAt": 1676818740,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "JIN -仁- 完結編",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epu300wrlc",
    					"version": 17,
    					"title": "第1話《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epyq7b9qt9",
    					"version": 12,
    					"title": "最終話《水野美紀 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "あなたには渡さない",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8npqvsdp",
    					"version": 16,
    					"title": "第2話《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep93wz7ue5",
    					"version": 6,
    					"title": "第7話 ボクシングジムに潜入!!命をかけた親子の約束",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "潜入探偵トカゲ",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epf7a2w52e",
    					"version": 12,
    					"title": "第五話《水野美紀 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "あなたには渡さない",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epvln1d1me",
    					"version": 6,
    					"title": "第7話 飛翔",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "新しい王様 Season2",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqpiblbs7",
    					"version": 12,
    					"title": "第四話《水野美紀 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "あなたには渡さない",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0a3x25kb",
    					"version": 15,
    					"title": "第4話《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep1yjr149h",
    					"version": 12,
    					"title": "第六話《水野美紀 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "あなたには渡さない",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epeg0r3we9",
    					"version": 16,
    					"title": "第3話《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzo23ybgf",
    					"version": 7,
    					"title": "第7話 事件の夜夫が見たモノ…狂った母2人",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "夜行観覧車",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epenln98r0",
    					"version": 7,
    					"title": "最終夜 「ニュー・シマネ・パラダイス」",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "12月28日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "しまねがドラマになるなんて！リターンズ",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "さんいん中央テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep1btyfpbg",
    					"version": 21,
    					"title": "＃5：生徒たちに迫る危機！…命をかけて守りたいものがある",
    					"endAt": 1673438400,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "覆面D",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epk7bbpzng",
    					"version": 24,
    					"title": "＃1：\"親ガチャ\"どうやって抜けだす!?…3年D組は問題の生徒だらけ!!",
    					"endAt": 1673438400,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "覆面D",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9g2yfgmt",
    					"version": 21,
    					"title": "＃8：過去が\"愛傷\"に変わるとき…生徒の想いを胸に戦え覆面D",
    					"endAt": 1673438400,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "覆面D",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epu0skluxh",
    					"version": 23,
    					"title": "＃3：母を助けたい\"バイト漬け\"高校生!?…覆面Dは生徒たちとデビュー戦!!",
    					"endAt": 1673438400,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "覆面D",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epj6qrp10g",
    					"version": 21,
    					"title": "＃6：涙の\"生涯担任\"宣言 …ライバルと挑む初タッグマッチ！",
    					"endAt": 1673438400,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "覆面D",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epwx9jtm3x",
    					"version": 22,
    					"title": "＃7：先生のためにできること…負ければ\"引退\"の最終決戦へ！",
    					"endAt": 1673438400,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "覆面D",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep4uknp8y5",
    					"version": 22,
    					"title": "＃4：高校生が闇バイト!?…傷だらけになった覆面D",
    					"endAt": 1673438400,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "覆面D",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epyp7muvvh",
    					"version": 23,
    					"title": "＃2：妊娠女子高生は退学!?…教師でレスラー\"覆面D\"誕生!!",
    					"endAt": 1673438400,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "覆面D",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epddvqm8ps",
    					"version": 5,
    					"title": "Episode９",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "7月3日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "The Usual Night　いつもの夜",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep21tk5x5j",
    					"version": 9,
    					"title": "♯１閲覧注意！？クズ男の不倫生配信！",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "不倫をコウカイしてます《ステイナイトミステリー》",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqd9c66ja",
    					"version": 9,
    					"title": "♯２完結編！不倫生配信は衝撃のラストへ…\n",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "不倫をコウカイしてます《ステイナイトミステリー》",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6rxr3w02",
    					"version": 2,
    					"title": "【予告】1月16日(月)23時06分 ~ 放送予定",
    					"endAt": 1679925959,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "ダ・カーポしませんか？",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6ezuah84",
    					"version": 2,
    					"title": "【予告】1月8日(日)23時30分 ~ 放送予定",
    					"endAt": 1679840999,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "親友は悪女",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "ＢＳテレ東"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epz1zfi9cm",
    					"version": 2,
    					"title": "【予告】1月6日(金)24時52分 ~ 放送予定",
    					"endAt": 1674834719,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "花嫁未満エスケープ 完結編",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep455edc1y",
    					"version": 6,
    					"title": "【予告】1月27日(金)20時00分 ~ 放送予定",
    					"endAt": 1678445999,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "今野敏サスペンス 機捜235×強行犯係 樋口顕",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epy6r1imor",
    					"version": 11,
    					"title": "【60秒PR】1月14日(土)23時00分～放送予定",
    					"endAt": 1677596340,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "ハマる男に蹴りたい女",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eppjx60ili",
    					"version": 3,
    					"title": "第8話（最終回）最高の晩酌とは……",
    					"endAt": 1673449199,
    					"broadcastDateLabel": "8月19日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "晩酌の流儀",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epsh1wq3zz",
    					"version": 3,
    					"title": "第7話 トマトすき焼き",
    					"endAt": 1673449199,
    					"broadcastDateLabel": "8月12日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "晩酌の流儀",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epu96mx5ic",
    					"version": 3,
    					"title": "第6話 韓国料理",
    					"endAt": 1673449199,
    					"broadcastDateLabel": "8月5日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "晩酌の流儀",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epbp672cec",
    					"version": 3,
    					"title": "第5話 2種のつけ汁蕎麦",
    					"endAt": 1673449199,
    					"broadcastDateLabel": "7月29日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "晩酌の流儀",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqph6k9wa",
    					"version": 3,
    					"title": "第12話（最終回）",
    					"endAt": 1673449199,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "来世ではちゃんとします",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epa5gvre99",
    					"version": 3,
    					"title": "第11話",
    					"endAt": 1673449199,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "来世ではちゃんとします",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epvncpxses",
    					"version": 3,
    					"title": "第10話",
    					"endAt": 1673449199,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "来世ではちゃんとします",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6oljfy48",
    					"version": 3,
    					"title": "第9話",
    					"endAt": 1673449199,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "来世ではちゃんとします",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep95skwxle",
    					"version": 2,
    					"title": "第八話「上野 サウナ北欧」ととのいで逢えたら",
    					"endAt": 1673449199,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "サ道2021",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkgyydhqk",
    					"version": 2,
    					"title": "第七話「兵庫 神戸サウナ＆スパ」神々と一緒にととのう",
    					"endAt": 1673449199,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "サ道2021",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epcyi2x97k",
    					"version": 2,
    					"title": "第六話「京都 銭湯めぐり」青春の面影にととのう",
    					"endAt": 1673449199,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "サ道2021",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epe0xwbtfl",
    					"version": 2,
    					"title": "第五話「大阪 ニュージャパン梅田」サウナの世界遺産でととのう",
    					"endAt": 1673449199,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "サ道2021",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ephzyt287c",
    					"version": 6,
    					"title": "新日曜ドラマ「ブラッシュアップライフ」見どころSP",
    					"endAt": 1673184540,
    					"broadcastDateLabel": "12月28日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 2,
    					"seriesTitle": "ブラッシュアップライフ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epnzyk8inv",
    					"version": 5,
    					"title": "#7 私生活",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2002年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "私立探偵 濱マイク",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0m4x9n1o",
    					"version": 7,
    					"title": "#7 占い詐欺の裏に隠された衝撃の事実",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チート～詐欺師の皆さん、ご注意ください～",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdhy78vj6",
    					"version": 11,
    					"title": "【予告】1月6日（金）23時15分~放送予定",
    					"endAt": 1674226740,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "やっぱそれ、よくないと思う。",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epobv96you",
    					"version": 7,
    					"title": "＃１　池田エライザ×田口トモロヲ　綿業会館",
    					"endAt": 1675177199,
    					"broadcastDateLabel": "12月28日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "名建築で昼食を 大阪編",
    					"isAvailable": true,
    					"broadcasterName": "テレビ大阪",
    					"productionProviderName": "テレビ大阪"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epn8cdpyfa",
    					"version": 7,
    					"title": "＃2　池田エライザ×田口トモロヲ　生駒ビルヂング＆芝川ビル",
    					"endAt": 1675177199,
    					"broadcastDateLabel": "12月28日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "名建築で昼食を 大阪編",
    					"isAvailable": true,
    					"broadcasterName": "テレビ大阪",
    					"productionProviderName": "テレビ大阪"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epy9bvfq3g",
    					"version": 7,
    					"title": "＃3　池田エライザ×田口トモロヲ　船場ビルディング＆大阪農林会館",
    					"endAt": 1675177199,
    					"broadcastDateLabel": "12月28日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "名建築で昼食を 大阪編",
    					"isAvailable": true,
    					"broadcasterName": "テレビ大阪",
    					"productionProviderName": "テレビ大阪"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epao9m3ed2",
    					"version": 9,
    					"title": "#10 約束の海",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2004年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ラストクリスマス",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epcg87mlcm",
    					"version": 7,
    					"title": "#4 懐かしのホームめざして子守唄",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2002年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ホーム＆アウェイ",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epcyv3y5ys",
    					"version": 17,
    					"title": "#9 最強の対決！！彼女は俺が守る！！",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ラジエーションハウス～放射線科の診断レポート～",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmmorffac",
    					"version": 13,
    					"title": "#7 海がくれた勇気",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "1997年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ビーチボーイズ",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3p56w5ai",
    					"version": 13,
    					"title": "#9 裏切り・・・！？",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2014年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ビター・ブラッド～最悪で最強の親子刑事～",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqqydwnqh",
    					"version": 12,
    					"title": "#9 君の手を握ってる",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2001年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "救命病棟24時（第2シリーズ）",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epwjcfp8a6",
    					"version": 11,
    					"title": "#5 初恋のバレリーナが容疑者・・・",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "イチケイのカラス",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epl7bk0qbb",
    					"version": 6,
    					"title": "#6 今、僕にできること 一歩、踏み出す勇気",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2014年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "僕のいた時間",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3ubmnrio",
    					"version": 9,
    					"title": "#7 真相解明！夜明けの大乱闘！愛しき刑事に捧ぐ涙",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "探偵の探偵",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epixk1miyw",
    					"version": 7,
    					"title": "#10 最終回・女王の帰還 罪深き女たちの逆襲",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ゴーストライター",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3kzozmn0",
    					"version": 7,
    					"title": "#6 愛が狂気に変わる瞬間",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不信のとき～ウーマン・ウォーズ～",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epny2zh71b",
    					"version": 11,
    					"title": "#5 キスの温度",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "オーバー・タイム",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epw6j3a7mz",
    					"version": 7,
    					"title": "#6 愛と死",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "流れ星",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep1n8t2kwn",
    					"version": 9,
    					"title": "episode9 皇居編～ザリガニと御即位の御大礼",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "天皇の料理番",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep83nubvnm",
    					"version": 7,
    					"title": "08 全真相が遂に!!首謀者は!?原発とは!?復讐とは!?衝撃の真相と結末!!",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ブラッディ･マンデイ シーズン2",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epv9y7wz2n",
    					"version": 6,
    					"title": "第20話",
    					"endAt": 1673406000,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "キッズ･ウォー～ざけんなよ～",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "CBCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqixftro8",
    					"version": 9,
    					"title": "09 テロ最終章!!神が与えし教祖の死､そして最後の月曜へ",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2008年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ブラッディ･マンデイ シーズン1",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epf6jneo4p",
    					"version": 5,
    					"title": "第20回 ｢真冬の花火｣",
    					"endAt": 1673405940,
    					"broadcastDateLabel": "2000年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "温泉へ行こう2",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epjycqudjg",
    					"version": 7,
    					"title": "第八話 父と息子の遺言状",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "とんび",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epvoetagmk",
    					"version": 7,
    					"title": "第9回 汚された誇り",
    					"endAt": 1673017140,
    					"broadcastDateLabel": " 2008年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ROOKIES",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5jpmp8nb",
    					"version": 13,
    					"title": "【予告】ノンレムの窓・新春スペシャルドラマ",
    					"endAt": 1673096340,
    					"broadcastDateLabel": "12月28日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "ノンレムの窓",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5kl1v8b3",
    					"version": 5,
    					"title": "1月11日スタート！新水曜ドラマ「リバーサルオーケストラ」見どころ丸わかりSP!",
    					"endAt": 1673441940,
    					"broadcastDateLabel": "12月28日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 2,
    					"seriesTitle": "リバーサルオーケストラ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkdul4w37",
    					"version": 6,
    					"title": "「大病院占拠」櫻井翔と徹底捜査SP",
    					"endAt": 1673701140,
    					"broadcastDateLabel": "12月28日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 2,
    					"seriesTitle": "大病院占拠",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epz7q61lc0",
    					"version": 7,
    					"title": "第15話《ドラマイズム》",
    					"endAt": 1672765140,
    					"broadcastDateLabel": "12月27日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "闇金ウシジマくん外伝 闇金サイハラさん",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6iq9b6ud",
    					"version": 21,
    					"title": "最終回「雪山で涙の最終決戦！」",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "奪い愛、冬",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epr6m0mdo5",
    					"version": 21,
    					"title": "最終話《北村匠海 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "にじいろカルテ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epakbwv8wf",
    					"version": 21,
    					"title": "第5話「逆転…奪い返す日」《水野美紀 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "奪い愛、冬",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epbgwu1jpq",
    					"version": 21,
    					"title": "第6話 最終章「妻の秘密…衝撃の結末！」《水野美紀 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "奪い愛、冬",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epje0eq910",
    					"version": 21,
    					"title": "第4話「波乱のWデート旅行」《水野美紀 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "奪い愛、冬",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epjx40yoig",
    					"version": 29,
    					"title": "LAST FLIGHT　天空のメリークリスマス《千葉雄大 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2019年放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ-in the sky-",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0b9h73gl",
    					"version": 23,
    					"title": "第5話《北村匠海 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "にじいろカルテ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep78gxfn33",
    					"version": 21,
    					"title": "第6話《北村匠海 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "にじいろカルテ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epfhq2inpk",
    					"version": 31,
    					"title": "5th FLIGHT　俺じゃダメか《千葉雄大 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2019年放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ-in the sky-",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep27wy7l4d",
    					"version": 21,
    					"title": "第7話《北村匠海 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "にじいろカルテ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eppffiq4ec",
    					"version": 30,
    					"title": "7th FLIGHT　そして誰もいなくなった《千葉雄大 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2019年放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ-in the sky-",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epsmwmxr3i",
    					"version": 21,
    					"title": "第8話《北村匠海 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "にじいろカルテ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epsq8t2e5q",
    					"version": 30,
    					"title": "6th FLIGHT　俺とお前の七日間《千葉雄大 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2019年放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ-in the sky-",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epr9ue5j25",
    					"version": 6,
    					"title": "第10話　暮らしのおわり　戦のはじまり",
    					"endAt": 1672756140,
    					"broadcastDateLabel": "12月27日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "信長未満　ー転生光秀が倒せないー",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "tvk"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ephlr39qm7",
    					"version": 8,
    					"title": "第二夜 「しまねにラブソングを」",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "12月27日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "しまねがドラマになるなんて！リターンズ",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "さんいん中央テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eptqryyai1",
    					"version": 5,
    					"title": "Episode８",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "6月26日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "The Usual Night　いつもの夜",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqe8myol1",
    					"version": 6,
    					"title": "最終話「愛する人か？愛してくれる人か？四角関係ラブ完結！」",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ももいろ あんずいろ さくらいろ",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep39qv87oq",
    					"version": 5,
    					"title": "第43話　それぞれの憎しみ",
    					"endAt": 1673254740,
    					"broadcastDateLabel": "12月27日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "楚喬伝（そきょうでん）～いばらに咲く花～",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "BS12 トゥエルビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epnzg8bk23",
    					"version": 5,
    					"title": "第44話　すれ違うふたり",
    					"endAt": 1673254740,
    					"broadcastDateLabel": "12月27日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "楚喬伝（そきょうでん）～いばらに咲く花～",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "BS12 トゥエルビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eprzbw10m9",
    					"version": 6,
    					"title": "【予告】1月10日(火) 24時59分 ~ 放送予定",
    					"endAt": 1673366280,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "REAL⇔FAKE Final Stage",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epxv6o0mva",
    					"version": 2,
    					"title": "第12話（最終回） 東京都豊島区西巣鴨の一人すき焼き",
    					"endAt": 1673362799,
    					"broadcastDateLabel": "12月27日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "孤独のグルメ Season5",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmogy08mo",
    					"version": 2,
    					"title": "第8話（最終回） 味方になれないならせめて敵になれ",
    					"endAt": 1673362799,
    					"broadcastDateLabel": "10月27日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チェイサーゲーム",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzrkbjfad",
    					"version": 4,
    					"title": "第7話 ラスボス モンスターP更木を倒せ！",
    					"endAt": 1673362799,
    					"broadcastDateLabel": "10月20日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チェイサーゲーム",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep36oh53zl",
    					"version": 3,
    					"title": "第6話 モンスターP更木のパワハラ三昧",
    					"endAt": 1673362799,
    					"broadcastDateLabel": "10月13日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チェイサーゲーム",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ept06mdg9q",
    					"version": 4,
    					"title": "第5話 ゲームの仕事を辞める理由",
    					"endAt": 1673362799,
    					"broadcastDateLabel": "10月6日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チェイサーゲーム",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epfb5g0lb5",
    					"version": 4,
    					"title": "第9話",
    					"endAt": 1673362799,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "フリンジマン～愛人の作り方教えます～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep258oassk",
    					"version": 4,
    					"title": "第8話",
    					"endAt": 1673362799,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "フリンジマン～愛人の作り方教えます～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epn0ej7tak",
    					"version": 5,
    					"title": "第7話",
    					"endAt": 1673362799,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "フリンジマン～愛人の作り方教えます～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0bsw23p3",
    					"version": 8,
    					"title": "#3 禁断バディ同居スタート！刺客の襲撃",
    					"endAt": 1673276340,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ケイ×ヤク −あぶない相棒−",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8y4nfhbg",
    					"version": 7,
    					"title": "今年のヤングシナリオ大賞受賞作を映像化！",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "12月27日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "第34回ヤングシナリオ大賞 瑠璃も玻璃も照らせば光る",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epweoun2el",
    					"version": 11,
    					"title": "#6 ママが恋人？！",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "アタシんちの男子",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8xs9y07t",
    					"version": 12,
    					"title": "#7 泣くな妹､泣くな",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "1994年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "妹よ",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6k35qfin",
    					"version": 11,
    					"title": "#6 揺れる想い・・・",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "医師たちの恋愛事情",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epejwezlrr",
    					"version": 12,
    					"title": "#7 新生カンフルNEWS、占い猫を追う！信じることの本当の意味",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ゴシップ＃彼女が知りたい本当の○○",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epwunhlj02",
    					"version": 15,
    					"title": "#6 嘘が発覚！愛の決断の時",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "1997年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "バージンロード",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2442tqm3",
    					"version": 17,
    					"title": "#6 天使？悪魔？天才少女の罠",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BOSS 配信バージョン",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epsittfxdb",
    					"version": 17,
    					"title": "#7 恐るべき抱擁",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "氷の世界",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epxsm3j2nu",
    					"version": 14,
    					"title": "#9 届かぬ声・・・エアポート史上最悪の2日間",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2012年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "TOKYOエアポート～東京空港管制保安部～",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep381fu974",
    					"version": 16,
    					"title": "#7 新オケ始動！すれ違う恋に波乱の予感！？",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "のだめカンタービレ",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9tt6mf6s",
    					"version": 17,
    					"title": "#8 思い出された記憶",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "東京DOGS",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epo3ep8yzv",
    					"version": 14,
    					"title": "#4 運命の赤い糸と新住人登場！もりじパリで大成功！？",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2008年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "Room Of King",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmcjm4b6o",
    					"version": 12,
    					"title": "STORY7 20人での初大会!夢も仲間も絶対捨てない",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チア☆ダン",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9osl1rkg",
    					"version": 8,
    					"title": "第七話 父と子の巣立ち",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "とんび",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epc1aqno8n",
    					"version": 9,
    					"title": "Vol.9「疑惑」",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "1995年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "愛していると言ってくれ",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epuif61e98",
    					"version": 5,
    					"title": "第19回 ｢約束の指輪｣",
    					"endAt": 1673319540,
    					"broadcastDateLabel": "2000年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "温泉へ行こう2",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2jtsursx",
    					"version": 17,
    					"title": "第一夜 シンガロング！ メイキングドキュメンタリー後編",
    					"endAt": 1673449140,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "生ドラ！東京は24時",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdzt70dt7",
    					"version": 8,
    					"title": "第8回 はるかなる夢…明日への勝利",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2008年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ROOKIES",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epu3ekf8gx",
    					"version": 6,
    					"title": "第19話",
    					"endAt": 1673319600,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "キッズ･ウォー～ざけんなよ～",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "CBCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eppn6p4lsm",
    					"version": 20,
    					"title": "第一夜 シンガロング！ 予告",
    					"endAt": 1673449140,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "生ドラ！東京は24時",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep4eyxn376",
    					"version": 18,
    					"title": "第一夜 シンガロング！ メイキングドキュメンタリー前編",
    					"endAt": 1673449140,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "生ドラ！東京は24時",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epwxyvtnlm",
    					"version": 10,
    					"title": "【予告】1月16日(月)7時50分 放送予定",
    					"endAt": 1673815740,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "ZIP!朝ドラマ「パパとなっちゃんのお弁当」",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epagq93fbi",
    					"version": 20,
    					"title": "第１話《ドラマ特区》",
    					"endAt": 1673287140,
    					"broadcastDateLabel": "12月26日(月)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "美しい彼",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epcqd5kwys",
    					"version": 5,
    					"title": "ep.2 フェロモン彼氏とドキドキ1泊旅行!の巻",
    					"endAt": 1672763040,
    					"broadcastDateLabel": "11月22日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "私のシてくれないフェロモン彼氏・通常版",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epl5ik1725",
    					"version": 5,
    					"title": "ep.4 禁欲プチ同棲生活、到来!?の巻",
    					"endAt": 1672763040,
    					"broadcastDateLabel": "12月6日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "私のシてくれないフェロモン彼氏・通常版",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epwpnw26hp",
    					"version": 5,
    					"title": "ep.5 セックスが原因で破局ってそんなんアリ?の巻",
    					"endAt": 1672763040,
    					"broadcastDateLabel": "12月13日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "私のシてくれないフェロモン彼氏・通常版",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8rcsxnoy",
    					"version": 5,
    					"title": "ep.3 フェロモン女と大修羅場!の巻",
    					"endAt": 1672763040,
    					"broadcastDateLabel": "11月29日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "私のシてくれないフェロモン彼氏・通常版",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eph0bslxv6",
    					"version": 4,
    					"title": "第12話（最終回） 容疑者・船越",
    					"endAt": 1673877959,
    					"broadcastDateLabel": "12月26日(月)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "警視庁考察一課",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep4cfz683c",
    					"version": 37,
    					"title": "第4話《栗山千明 出演「リエゾン」1/20（金）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep4ywqsrqt",
    					"version": 39,
    					"title": "第3話《栗山千明 出演「リエゾン」1/20（金）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmqtasgw0",
    					"version": 9,
    					"title": "08 遂に大量感染!?拘置所に眠る犯罪者の大脱走計画の全貌",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2008年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ブラッディ･マンデイ シーズン1",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epncote54s",
    					"version": 41,
    					"title": "第5話《栗山千明 出演「リエゾン」1/20（金）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkzjdp4l8",
    					"version": 9,
    					"title": "第7話 理想の男と結婚する方法教えます",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "私 結婚できないんじゃなくて､しないんです",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep4pnnjbhe",
    					"version": 44,
    					"title": "第1話《栗山千明 出演「リエゾン」1/20（金）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epyf5muq1y",
    					"version": 38,
    					"title": "第2話《栗山千明 出演「リエゾン」1/20（金）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epk5qs7h6h",
    					"version": 7,
    					"title": "#7｢私が本当に愛しているのは誰?｣",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2011年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "専業主婦探偵～私はシャドウ",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqqsgurjt",
    					"version": 7,
    					"title": "07 最終決戦の時!!テロ首謀者の真相と正体!?遂に迎えた終焉",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ブラッディ･マンデイ シーズン2",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epceya668h",
    					"version": 5,
    					"title": "#8 夢子、前へ踏み出す",
    					"endAt": 1673269140,
    					"broadcastDateLabel": "12月26日(月)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "デブとラブと過ちと！",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "TOKYO MX"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epsb9md74z",
    					"version": 6,
    					"title": "Episode７",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "6月12日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "The Usual Night　いつもの夜",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ept1ggep2n",
    					"version": 6,
    					"title": "＃9 あやしいふたりよ",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できないにはワケがある。",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epicj4d34e",
    					"version": 6,
    					"title": "＃10 ついに30よ。",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できないにはワケがある。",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eph15jife5",
    					"version": 6,
    					"title": "【予告】1月8日(日)21時 ~ 放送予定",
    					"endAt": 1673179200,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "スペシャルドラマ　必殺仕事人",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9q2cwl48",
    					"version": 6,
    					"title": "第5話「きっと好きになれる…こじれた四角関係の終焉」",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ももいろ あんずいろ さくらいろ",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epu8e4th9m",
    					"version": 6,
    					"title": "第41話　捨てられた者たち",
    					"endAt": 1673168340,
    					"broadcastDateLabel": "12月26日(月)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "楚喬伝（そきょうでん）～いばらに咲く花～",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "BS12 トゥエルビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplankag05",
    					"version": 17,
    					"title": "【予告】1月14日(土)23時30分 ~ 放送予定",
    					"endAt": 1673706540,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "6秒間の軌跡～花火師・望月星太郎の憂鬱",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epp9k7f892",
    					"version": 6,
    					"title": "第42話　公主の悲劇",
    					"endAt": 1673168340,
    					"broadcastDateLabel": "12月26日(月)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "楚喬伝（そきょうでん）～いばらに咲く花～",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "BS12 トゥエルビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epd9tdy1fp",
    					"version": 2,
    					"title": "第11話 埼玉県越谷市せんげん台のカキのムニエルとアメリカンソースのオムライス",
    					"endAt": 1673276399,
    					"broadcastDateLabel": "12月26日(月)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "孤独のグルメ Season5",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5rovnv7g",
    					"version": 2,
    					"title": "第9話",
    					"endAt": 1673276399,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不便な便利屋",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epizbxu6wa",
    					"version": 2,
    					"title": "第8話",
    					"endAt": 1673276399,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不便な便利屋",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epbixt4hur",
    					"version": 2,
    					"title": "第7話",
    					"endAt": 1673276399,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不便な便利屋",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epghr8xh6n",
    					"version": 2,
    					"title": "第6話 貴方をずっと待っている",
    					"endAt": 1673276399,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "理想のオトコ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epv3gazs4t",
    					"version": 2,
    					"title": "第5話 僕はダメなオトコです",
    					"endAt": 1673276399,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "理想のオトコ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplrezev36",
    					"version": 6,
    					"title": "#6 名前のない森",
    					"endAt": 1673189940,
    					"broadcastDateLabel": "2002年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "私立探偵 濱マイク",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5osok2dg",
    					"version": 19,
    					"title": "【予告】1月4日（水）24時45分~放送予定",
    					"endAt": 1674053940,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "バツイチ2人は未定な関係",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epb7k8a7pk",
    					"version": 17,
    					"title": "【予告】1月1日(日)24時25分~放送予定（※一部地域を除く）",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "正しい恋の始めかた",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epypvpnpfk",
    					"version": 8,
    					"title": "#6 あなたも悪に釣られていませんか？",
    					"endAt": 1673189940,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チート～詐欺師の皆さん、ご注意ください～",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9zvw2lsb",
    					"version": 6,
    					"title": "#7 あなたを奪われて",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2012年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "主に泣いてます",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epo6h44djk",
    					"version": 7,
    					"title": "#3 たこ焼きとビリケンと母の涙",
    					"endAt": 1674226740,
    					"broadcastDateLabel": "2002年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ホーム＆アウェイ",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep82f41q7w",
    					"version": 5,
    					"title": "第18回 ｢大女将君臨｣",
    					"endAt": 1673233140,
    					"broadcastDateLabel": "12月20日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "温泉へ行こう2",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epi3tyhyio",
    					"version": 8,
    					"title": "LAST2(#9) 想い出の一夜",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2002年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "愛なんていらねえよ､夏",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epnnpyd3rn",
    					"version": 7,
    					"title": "第6話 売り渡される故郷…最後の戦い!かけがえのない人々の為に",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ナポレオンの村",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep65wyfrrb",
    					"version": 8,
    					"title": "第10話 幼い叫び",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2003年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ブラックジャックによろしく",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7wukxozu",
    					"version": 9,
    					"title": "第10話",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2001年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "恋がしたい 恋がしたい 恋がしたい",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep82osqaj4",
    					"version": 6,
    					"title": "第18話",
    					"endAt": 1673233200,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "キッズ･ウォー～ざけんなよ～",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "CBCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epvcoibs9o",
    					"version": 5,
    					"title": "05",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "最愛",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epgnlshkjv",
    					"version": 11,
    					"title": "#10　最終回 さよなら白夜…正体の全貌がついに！涙の宿命",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ドクターホワイト",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epvgso4k7g",
    					"version": 12,
    					"title": "#2　細菌感染！？命を脅かす隠れた大病を暴け！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ドクターホワイト",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep4kc7ilfm",
    					"version": 10,
    					"title": "#6　生死を分ける謎の腹痛…チーム最大の試練！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ドクターホワイト",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzf0p7jmi",
    					"version": 10,
    					"title": "#3　子供に潜む病魔の謎…確定診断で命を救え！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ドクターホワイト",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epsrypdhtk",
    					"version": 10,
    					"title": "#4　研修医の恩師に余命宣告…絶対あきらめないチーム",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ドクターホワイト",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep1d00pnsl",
    					"version": 10,
    					"title": "#9　最終章！過酷な運命から大切な人を守れ",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ドクターホワイト",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epelxjup3e",
    					"version": 13,
    					"title": "#1　誤診です！謎の女性が天才的診断で命を救う医療ミステリー開幕",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ドクターホワイト",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epldn3ilhu",
    					"version": 10,
    					"title": "#5　悪魔の仕業！？謎の病…ＡＩ診断対決で救え",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ドクターホワイト",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epxijw8odd",
    					"version": 10,
    					"title": "#8　突然胎児が消えた！？命をつなぐ希望の涙",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ドクターホワイト",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epx2hu6efh",
    					"version": 10,
    					"title": "#7　恋敵を襲う重病とは！？遂に迫る白夜の正体",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ドクターホワイト",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3pil4306",
    					"version": 5,
    					"title": "第６話：焼き小籠包の誓い",
    					"endAt": 1673189940,
    					"broadcastDateLabel": "12月25日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "失恋めし",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqzjthmgn",
    					"version": 5,
    					"title": "第５話：寄り添うカニコロ",
    					"endAt": 1673189940,
    					"broadcastDateLabel": "12月25日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "失恋めし",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5fzpdguu",
    					"version": 8,
    					"title": "#10（最終話） 時を越えて",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "12月25日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "青春シンデレラ",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3ic90kee",
    					"version": 5,
    					"title": "【予告】1月15日(日)24時 ~ 放送予定",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "ひともんちゃくなら喜んで！",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9ym1x9ct",
    					"version": 32,
    					"title": "第8話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BG～身辺警護人～（2018）",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epfjsv1dkh",
    					"version": 9,
    					"title": "mystery10 二つの眼球",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ケイゾク",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epiamgomuy",
    					"version": 58,
    					"title": "第5話「超問題児が入部!?波乱を巻き起こす！」《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "5月12日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "未来への10カウント",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epjdfexmg4",
    					"version": 29,
    					"title": "第6話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epujsdjvig",
    					"version": 28,
    					"title": "File:007《伊藤英明 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ダブルス～二人の刑事",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0zl9kis8",
    					"version": 35,
    					"title": "3《光石研 出演「星降る夜に」1/17（火）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep4ocw3802",
    					"version": 28,
    					"title": "File:006《伊藤英明 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ダブルス～二人の刑事",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epb3w86umf",
    					"version": 33,
    					"title": "2《光石研 出演「星降る夜に」1/17（火）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epex4rxqdx",
    					"version": 29,
    					"title": "第3話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epgqdxkm06",
    					"version": 7,
    					"title": "最終話 タイムスリップの果て…時空を超えた物語が今!!",
    					"endAt": 1673189940,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "JIN -仁-",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epnicdm7d7",
    					"version": 54,
    					"title": "第2話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "4月21日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "未来への10カウント",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epvmbqiu47",
    					"version": 33,
    					"title": "第1話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BG～身辺警護人～（2018）",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epvydjkyxs",
    					"version": 33,
    					"title": "第4話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BG～身辺警護人～（2018）",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epz4hpjif7",
    					"version": 64,
    					"title": "第1話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "4月14日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "未来への10カウント",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2g4aje99",
    					"version": 32,
    					"title": "第7話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BG～身辺警護人～（2018）",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2s55ov59",
    					"version": 32,
    					"title": "第5話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BG～身辺警護人～（2018）",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0386rj08",
    					"version": 54,
    					"title": "第8話「部員との別れ…そして愛の告白!?」《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "6月2日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "未来への10カウント",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0v1e009g",
    					"version": 29,
    					"title": "第7話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep25x08fsp",
    					"version": 40,
    					"title": "最終話《中谷美紀 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2012年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "聖なる怪物たち",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5r8eile5",
    					"version": 57,
    					"title": "第7話「超問題児が暴力事件を起こした本当の理由！」《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "5月26日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "未来への10カウント",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epckuo8w9u",
    					"version": 45,
    					"title": "第9話「最終回！それぞれの未来へ―」《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "6月9日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "未来への10カウント",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epg3mcd5ez",
    					"version": 28,
    					"title": "File:005《伊藤英明 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ダブルス～二人の刑事",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epq2lxrlzr",
    					"version": 29,
    					"title": "第5話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epu53nz8rq",
    					"version": 39,
    					"title": "第7話《中谷美紀 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2012年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "聖なる怪物たち",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epvklcznv3",
    					"version": 32,
    					"title": "第2話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BG～身辺警護人～（2018）",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6usgqc2h",
    					"version": 32,
    					"title": "第6話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BG～身辺警護人～（2018）",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdyx9grmw",
    					"version": 72,
    					"title": "第4話「リングの中心で、愛を叫ぶ!?型破りな恋愛指導で衝撃結末!!」《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "5月5日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "未来への10カウント",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epfe9fae8e",
    					"version": 28,
    					"title": "File:008《伊藤英明 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ダブルス～二人の刑事",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eph214n3he",
    					"version": 28,
    					"title": "File:009《伊藤英明 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ダブルス～二人の刑事",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epq8hdbcuo",
    					"version": 56,
    					"title": "第3話「コーチ助けて…女子部員の危機!!母の敵をKOせよ!?」《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "4月28日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "未来への10カウント",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqvbg59jv",
    					"version": 32,
    					"title": "第9話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BG～身辺警護人～（2018）",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep34rkzeei",
    					"version": 57,
    					"title": "第6話「亡くなった妻とまさかの再会!?」《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "5月19日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "未来への10カウント",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9jgrj1qo",
    					"version": 40,
    					"title": "第5話《中谷美紀 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2012年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "聖なる怪物たち",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epcekzvwko",
    					"version": 29,
    					"title": "第2話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epd5nnp8s2",
    					"version": 35,
    					"title": "1《光石研 出演「星降る夜に」1/17（火）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epe87ioeg8",
    					"version": 32,
    					"title": "第3話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BG～身辺警護人～（2018）",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epib9wkm8q",
    					"version": 29,
    					"title": "第4話《木村拓哉 出演「レジェンド＆バタフライ」1/27公開記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epnz3kzyi6",
    					"version": 41,
    					"title": "第6話《中谷美紀 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2012年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "聖なる怪物たち",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epui7fxzj7",
    					"version": 35,
    					"title": "4《光石研 出演「星降る夜に」1/17（火）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7xpssq52",
    					"version": 6,
    					"title": "Episode６",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "6月5日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "The Usual Night　いつもの夜",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ephkfgidp2",
    					"version": 6,
    					"title": "＃8 緊急搬送よ",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できないにはワケがある。",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0tzk3wch",
    					"version": 6,
    					"title": "＃7 ハードな趣味よ",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できないにはワケがある。",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epv3rvh4vm",
    					"version": 7,
    					"title": "第4話「過去を知る女と衝撃の再会！波乱な展開の幕開け！」",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ももいろ あんずいろ さくらいろ",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3tkzv5u8",
    					"version": 5,
    					"title": "第１０話「衝撃の最終回」",
    					"endAt": 1674053940,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "パーフェクトクライム",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epuwtzk6o1",
    					"version": 5,
    					"title": "最終話　社長のこと好き",
    					"endAt": 1674053940,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "この男は人生最大の過ちです",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep40vgfjo3",
    					"version": 3,
    					"title": "第3話「円卓」",
    					"endAt": 1673189999,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "警視庁強行犯係・樋口顕《今野敏サスペンス》",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eppan9re97",
    					"version": 3,
    					"title": "第2話「蹉跌」",
    					"endAt": 1673189999,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "警視庁強行犯係・樋口顕《今野敏サスペンス》",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep4wqyebeo",
    					"version": 2,
    					"title": "第8話（最終回） ソロ東京カヤック",
    					"endAt": 1673189999,
    					"broadcastDateLabel": "5月25日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ソロ活女子のススメ2",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eppnn7aml1",
    					"version": 2,
    					"title": "第7話 ソロ温泉",
    					"endAt": 1673189999,
    					"broadcastDateLabel": "5月18日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ソロ活女子のススメ2",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epf0zefnmc",
    					"version": 2,
    					"title": "第6話 ソロ中国料理",
    					"endAt": 1673189999,
    					"broadcastDateLabel": "5月11日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ソロ活女子のススメ2",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eph7rmbuoc",
    					"version": 2,
    					"title": "第5話 ソロシティホテル",
    					"endAt": 1673189999,
    					"broadcastDateLabel": "5月4日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ソロ活女子のススメ2",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdw5sbx59",
    					"version": 4,
    					"title": " ",
    					"endAt": 1673881199,
    					"broadcastDateLabel": "12月25日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "サ道～２０２２年　冬　小さな幸せを胸にととのう～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epakehxcbg",
    					"version": 8,
    					"title": "#2 禁断バディの秘密捜査始動！公安捜査官×ヤクザ",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ケイ×ヤク −あぶない相棒−",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep98wzqwan",
    					"version": 6,
    					"title": "#10 トゥナイトスターはまさかの！篝家、一世一代の生配信！最後に”バズれ”…家族の愛",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "向かいのバズる家族",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eptt4dyhuv",
    					"version": 5,
    					"title": "03",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "最愛",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7se668h5",
    					"version": 8,
    					"title": "episode8 パリでの卒業式",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "天皇の料理番",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epf8ud9pbt",
    					"version": 7,
    					"title": "第3話 愛と涙の採血…そして魔王が笑った",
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epql9sv01u",
    					"version": 5,
    					"title": "04",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "最愛",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkniwervn",
    					"version": 5,
    					"title": "#11 モッタイナイ年忘れ",
    					"endAt": 1674615600,
    					"broadcastDateLabel": "12月25日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ぼなぺてぃ。召し上がれ秋田のお菓子たち！",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "ＡＢＳ秋田放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep898h8f8i",
    					"version": 5,
    					"title": "#10　お父さん、ありがとう",
    					"endAt": 1673103600,
    					"broadcastDateLabel": "12月20日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "コンビニ★ヒーローズ ～あなたのSOS、いただきました！！～",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0taatlr5",
    					"version": 19,
    					"title": "【公式】『DOCTORS』シリーズ11年間が5分でわかる!?ダイジェスト",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 2,
    					"seriesTitle": "新春ドラマスペシャル　DOCTORS～最強の名医～ファイナル",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdzl3ce0m",
    					"version": 18,
    					"title": "【公式】『DOCTORS』シリーズ　沢村一樹×髙嶋政伸　“迷”場面10連発!!最後におまけも…",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "新春ドラマスペシャル　DOCTORS～最強の名医～ファイナル",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epo4k0dr7c",
    					"version": 5,
    					"title": "傑作シアター＜&Hulu＞は大人気FUNNYMOVIEのキャラクターが2022年総まとめ！",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "12月24日(土)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "＆Hulu",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep88amxd4l",
    					"version": 7,
    					"title": "第8話 親愛なる人々へ",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "G線上のあなたと私",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epanio4ude",
    					"version": 20,
    					"title": "＃3《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqqu48r6l",
    					"version": 20,
    					"title": "最終回《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "刑事ゼロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep62bayzfe",
    					"version": 11,
    					"title": "後編《山崎育三郎 出演「リエゾン」1/20（金）スタート記念》",
    					"endAt": 1674224040,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "殴り愛、炎",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epbe4wv6bj",
    					"version": 39,
    					"title": "episode3《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epg6hvzkej",
    					"version": 20,
    					"title": "＃4《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epojwudl4o",
    					"version": 7,
    					"title": "#7 バトルF4解散!!",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2005年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "花より男子",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eptqzysukh",
    					"version": 20,
    					"title": "第9話《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "刑事ゼロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epv76h6smw",
    					"version": 20,
    					"title": "第7話《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "刑事ゼロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epwpxbtkj8",
    					"version": 7,
    					"title": "外伝I「でんせつのクッキング」",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "ゆうべはお楽しみでしたね",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epygimtcma",
    					"version": 13,
    					"title": "前編《山崎育三郎 出演「リエゾン」1/20（金）スタート記念》",
    					"endAt": 1674224040,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "殴り愛、炎",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3fi4chkq",
    					"version": 37,
    					"title": "第5話　慰めのキス《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1673189940,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "鈍色の箱の中で",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5ijde2m7",
    					"version": 9,
    					"title": "第7話｢売国の正体｣",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "日本沈没ー希望のひとー",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epbofplivj",
    					"version": 6,
    					"title": "外伝II「つどいしゆうしゃたち」",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "ゆうべはお楽しみでしたね",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epk0ibssi0",
    					"version": 37,
    					"title": "最終話　すれ違いのキス《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1673189940,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "鈍色の箱の中で",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epuolb78va",
    					"version": 39,
    					"title": "第4話　禁断のキス《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1673189940,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "鈍色の箱の中で",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epv7tufc7n",
    					"version": 42,
    					"title": "episode1《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep06llhuzf",
    					"version": 14,
    					"title": "第一話《水野美紀 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "あなたには渡さない",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6ue6o3xl",
    					"version": 20,
    					"title": "第6話《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "刑事ゼロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epi7naj3tj",
    					"version": 10,
    					"title": "#８「八戸編」《ドラマイズム》",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "2月8日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "#居酒屋新幹線",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epjqkdx51i",
    					"version": 11,
    					"title": "#７「宇都宮・古酒編」《ドラマイズム》",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "2月1日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "#居酒屋新幹線",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ept1f6bgak",
    					"version": 8,
    					"title": "第七話 助手失格!!本当の愛情",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "獣医ドリトル",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep00ah4cng",
    					"version": 21,
    					"title": "第8話《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "刑事ゼロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9dynd9ch",
    					"version": 13,
    					"title": "第二話《水野美紀 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "あなたには渡さない",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmbbe22rt",
    					"version": 13,
    					"title": "第三話《水野美紀 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "あなたには渡さない",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epo28qtwe6",
    					"version": 38,
    					"title": "episode2《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epp6pe9q5y",
    					"version": 38,
    					"title": "episode4《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eptkgb95y4",
    					"version": 6,
    					"title": "最終話 最終対決!犯人逮捕捜査一課長を倒すとき 学園の隠蔽と癒着は?涙の結末",
    					"endAt": 1673189940,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "小さな巨人",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epx6stk2p0",
    					"version": 21,
    					"title": "＃1《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epxcjuh6qh",
    					"version": 21,
    					"title": "＃2《高橋一生 出演「6秒間の軌跡」1/14（土）スタート記念》",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eph8v00xjh",
    					"version": 15,
    					"title": "最終話「冠婚葬祭にお金を包む」",
    					"endAt": 1673706540,
    					"broadcastDateLabel": "12月24日(土)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ジャパニーズスタイル",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epn561ntym",
    					"version": 3,
    					"title": "第3話",
    					"endAt": 1673096099,
    					"broadcastDateLabel": "12月24日(土)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "執事 西園寺の名推理",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "ＢＳテレ東"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9i6hm38c",
    					"version": 6,
    					"title": "Episode５",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "5月29日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "The Usual Night　いつもの夜",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epipcl8j92",
    					"version": 5,
    					"title": "＃5 ブルーよ",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できないにはワケがある。",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epnmi1q751",
    					"version": 5,
    					"title": "＃6 みちゅこ封印よ",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できないにはワケがある。",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epavcrq7wi",
    					"version": 8,
    					"title": "第3話「最強ライバル登場！過去を知る女と衝撃の再会…！」",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ももいろ あんずいろ さくらいろ",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eprnglf5hs",
    					"version": 5,
    					"title": "第９話",
    					"endAt": 1673967540,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "パーフェクトクライム",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epuvxlqrqw",
    					"version": 5,
    					"title": "＃９　自分の気持ちに正直に",
    					"endAt": 1673967540,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "この男は人生最大の過ちです",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epz8u555xd",
    					"version": 3,
    					"title": "第四話「池袋 タイムズ スパ・レスタ」都心の上空、自分のペースでととのう",
    					"endAt": 1673103599,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "サ道2021",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epg4s5a2ek",
    					"version": 3,
    					"title": "第三話「テントサウナ」男の友情でととのう",
    					"endAt": 1673103599,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "サ道2021",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplpdahzlr",
    					"version": 3,
    					"title": "第二話「錦糸町・黄金湯」憂鬱な朝、銭湯サウナでととのう",
    					"endAt": 1673103599,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "サ道2021",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkhg2file",
    					"version": 3,
    					"title": "第一話「東京ドーム天然温泉・スパ ラクーア」東京の空の下 願いを込めてととのう",
    					"endAt": 1673103599,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "サ道2021",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epeicvzpnh",
    					"version": 4,
    					"title": "第3話",
    					"endAt": 1673103599,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "38歳バツイチ独身女がマッチングアプリをやってみた結果日記",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzwhi3f6i",
    					"version": 4,
    					"title": "第2話",
    					"endAt": 1673103599,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "38歳バツイチ独身女がマッチングアプリをやってみた結果日記",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epd4z4r9oo",
    					"version": 3,
    					"title": "第1話",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0r4w4z2o",
    					"version": 5,
    					"title": "#5 花",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2002年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "私立探偵 濱マイク",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5kjdgx81",
    					"version": 7,
    					"title": "#5 渦巻く謎と嘘！ＶＳ仮想通貨詐欺",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チート～詐欺師の皆さん、ご注意ください～",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epq4qamsi2",
    					"version": 3,
    					"title": "【予告】1月4日(水)24時30分 ~ 放送予定",
    					"endAt": 1679498999,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "来世ではちゃんとします３",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epv0hdcysj",
    					"version": 6,
    					"title": "【予告】1月6日(金)24時12分 ~ 放送予定",
    					"endAt": 1679670719,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "今夜すきやきだよ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ephsqr8r5c",
    					"version": 6,
    					"title": "【予告】1月4日(水)25時00分 ~ 放送予定",
    					"endAt": 1677081599,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "それでも結婚したいと、ヤツらが言った",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkasa8nak",
    					"version": 4,
    					"title": "【予告】1月10日(火)24時30分 ~ 放送予定",
    					"endAt": 1678807799,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "夫を社会的に抹殺する5つの方法",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epoen0c47s",
    					"version": 9,
    					"title": "第1話 運命の人はドSのドクター!?愛と命と冒険の物語が始まる!",
    					"endAt": 1673614740,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "恋はつづくよどこまでも",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5drlv0me",
    					"version": 6,
    					"title": "02",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "最愛",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epe4yc9jp5",
    					"version": 9,
    					"title": "第2話 初めての試練!先生の優しいハグ…",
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5zzvzrjj",
    					"version": 12,
    					"title": "#2　好きなものを食って悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epc8w7dtii",
    					"version": 12,
    					"title": "#7　親戚づきあいが嫌いで悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdz4hmx22",
    					"version": 12,
    					"title": "#10　女ごころがわからなくて悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epese68h0n",
    					"version": 12,
    					"title": "#5　家に人を入れないで悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epfs6vv0u2",
    					"version": 12,
    					"title": "#12　幸せになって悪いか！？",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epj0ap4qp1",
    					"version": 12,
    					"title": "#11　花柄がキライで悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqakmqsge",
    					"version": 12,
    					"title": "#3　好きにお金を使って悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3c7d9zet",
    					"version": 12,
    					"title": "#8　犬がキライで悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5zbg9vo4",
    					"version": 14,
    					"title": "#9　素直になって悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "まだ結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epc07befpz",
    					"version": 13,
    					"title": "#6　見た目で判断して悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "まだ結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epd6xqshbk",
    					"version": 12,
    					"title": "#3　若い女優とウワサになって悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "まだ結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epwojsneo4",
    					"version": 13,
    					"title": "#8　結婚を祝わなくて悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "まだ結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep54lkrrzt",
    					"version": 13,
    					"title": "#7　カフェが好きで悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "まだ結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep64pez693",
    					"version": 12,
    					"title": "#1　一人が好きで悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6e2s6rur",
    					"version": 13,
    					"title": "#1　相変わらず一人が好きで悪いか!!",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "まだ結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epbdh0kx95",
    					"version": 12,
    					"title": "#4　休日を一人で過ごして悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epi0zgcu3e",
    					"version": 13,
    					"title": "#5　神様にお願い事して悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "まだ結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epov8iu389",
    					"version": 12,
    					"title": "#6　融通きかなくて悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epygkky6rv",
    					"version": 13,
    					"title": "#4　母親とケンカして悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "まだ結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7v2a4jh2",
    					"version": 10,
    					"title": "#10　復讐劇完結！華麗なる詐欺師最後の嘘と真",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "嘘の戦争",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epn297vfun",
    					"version": 6,
    					"title": "【見どころ】ドラマプレゼンター赤ペン瀧川の「エルピス」第9話振り返り！",
    					"endAt": 1673269200,
    					"broadcastDateLabel": "12月23日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 2,
    					"seriesTitle": "エルピス―希望、あるいは災い―",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epnwwskwmh",
    					"version": 10,
    					"title": "#9　最終章へ恩人に復讐…宿敵一族と全面戦争に",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "嘘の戦争",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epo6kr33so",
    					"version": 12,
    					"title": "#9　彼女ができて悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ept1su0x1g",
    					"version": 13,
    					"title": "#2　婚活アプリで知り合って悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "まだ結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epo1kdnieo",
    					"version": 4,
    					"title": "The Last File（最終回） Dear ハリスンさん",
    					"endAt": 1673020319,
    					"broadcastDateLabel": "12月23日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "真相は耳の中",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epcuod78ia",
    					"version": 5,
    					"title": "第12話（最終回） 東京都千代田区麹町のイタリア食堂のミートローフ",
    					"endAt": 1673017919,
    					"broadcastDateLabel": "12月23日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "孤独のグルメ Season10",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5a3p87d2",
    					"version": 20,
    					"title": "第8話《1/3（火）よる9時 シリーズファイナル放送記念》",
    					"endAt": 1672747140,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "DOCTORS 3 最強の名医",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6xsd31pk",
    					"version": 13,
    					"title": "#10　幸せになりたくて悪いか！！",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "まだ結婚できない男",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8nyx38n2",
    					"version": 7,
    					"title": "最終話 最後の敵が仕掛ける最大の罠…警察に追われた二人の逆襲は!?",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "6月17日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "インビジブル",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epo48fz6xf",
    					"version": 15,
    					"title": "CASE 5《山崎育三郎 出演「リエゾン」1/20（金）スタート記念》",
    					"endAt": 1673621940,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "グッドパートナー 無敵の弁護士",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epts0t2dya",
    					"version": 23,
    					"title": "第2話《久保田紗友 出演「ハマる男に蹴りたい女」1/14（土）スタート記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "先生を消す方程式。",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epuinpsjjj",
    					"version": 10,
    					"title": "第2夜《伊藤英明 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "山崎豊子「女系家族」",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epw8salsbq",
    					"version": 16,
    					"title": "第８話「史上最悪の警察爆破事件！出世と転職の道はいかに…!?」《ドラマ特区》",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "4月4日(月)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "俺たちはあぶなくない ～クールにさぼる刑事たち",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3uzrtne5",
    					"version": 6,
    					"title": "第７話《ドラマイズム》",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "サレタガワのブルー",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3y7s0ups",
    					"version": 21,
    					"title": "第5話《1/3（火）よる9時 シリーズファイナル放送記念》",
    					"endAt": 1672747140,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "DOCTORS 3 最強の名医",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkz41y38w",
    					"version": 20,
    					"title": "第7話《1/3（火）よる9時 シリーズファイナル放送記念》",
    					"endAt": 1672747140,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "DOCTORS 3 最強の名医",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eptdc4apbm",
    					"version": 12,
    					"title": "最終話  離婚から始まった恋の結末…あなたと､ずっと…",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "リコカツ",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epudxxsk63",
    					"version": 15,
    					"title": "CASE 7《山崎育三郎 出演「リエゾン」1/20（金）スタート記念》",
    					"endAt": 1673621940,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "グッドパートナー 無敵の弁護士",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzww9ul3e",
    					"version": 23,
    					"title": "第4話《久保田紗友 出演「ハマる男に蹴りたい女」1/14（土）スタート記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "先生を消す方程式。",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9wnonf0r",
    					"version": 15,
    					"title": "CASE 6《山崎育三郎 出演「リエゾン」1/20（金）スタート記念》",
    					"endAt": 1673621940,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "グッドパートナー 無敵の弁護士",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epbbn7t1e0",
    					"version": 23,
    					"title": "第1話《久保田紗友 出演「ハマる男に蹴りたい女」1/14（土）スタート記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "先生を消す方程式。",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epboygfosm",
    					"version": 5,
    					"title": "第８話《ドラマイズム》",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "サレタガワのブルー",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epf0st1ajk",
    					"version": 21,
    					"title": "第6話《1/3（火）よる9時 シリーズファイナル放送記念》",
    					"endAt": 1672747140,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "DOCTORS 3 最強の名医",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epm776ec7u",
    					"version": 11,
    					"title": "第1夜《伊藤英明 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "山崎豊子「女系家族」",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epprjd38lt",
    					"version": 15,
    					"title": "LAST CASE《山崎育三郎 出演「リエゾン」1/20（金）スタート記念》",
    					"endAt": 1673621940,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "グッドパートナー 無敵の弁護士",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epv7vcdljp",
    					"version": 6,
    					"title": "最終話 さよなら!オペ室の悪魔!!復讐の結末は!?ペアンに涙!感動秘話 最後のオペで助けろ",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ブラックペアン",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epk8gxhvjc",
    					"version": 24,
    					"title": "第3話《久保田紗友 出演「ハマる男に蹴りたい女」1/14（土）スタート記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "先生を消す方程式。",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epxtrjdm3m",
    					"version": 22,
    					"title": "第3話「妻の復讐…熱海へ」《水野美紀 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "奪い愛、冬",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdg250kj6",
    					"version": 15,
    					"title": "CASE 8《山崎育三郎 出演「リエゾン」1/20（金）スタート記念》",
    					"endAt": 1673621940,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "グッドパートナー 無敵の弁護士",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epaqgmpj0c",
    					"version": 20,
    					"title": "最終回《1/3（火）よる9時 シリーズファイナル放送記念》",
    					"endAt": 1672747140,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "DOCTORS 3 最強の名医",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epbal3pnkk",
    					"version": 11,
    					"title": "第8話 ｢実父の死因｣",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "危険なビーナス",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epg6zmq7vs",
    					"version": 14,
    					"title": "第７話「世中、ついに転職!?決死の転職面接！」《ドラマ特区》",
    					"endAt": 1673017140,
    					"broadcastDateLabel": "3月28日(月)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "俺たちはあぶなくない ～クールにさぼる刑事たち",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epi1ghk9cg",
    					"version": 22,
    					"title": "第1話「奪われたら奪い返せ」《水野美紀 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "奪い愛、冬",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epiakdwcp8",
    					"version": 22,
    					"title": "第2話「結婚直前…裏切りのホテル」《水野美紀 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "奪い愛、冬",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epiq093j71",
    					"version": 16,
    					"title": "《中谷美紀 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1678028340,
    					"broadcastDateLabel": "2012年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ドラマSP　十万分の一の偶然",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep4k9xo6gy",
    					"version": 8,
    					"title": "第6話",
    					"endAt": 1672923540,
    					"broadcastDateLabel": "12月23日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "World on Fire",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "BS12 トゥエルビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epn8g421nm",
    					"version": 6,
    					"title": "Episode４",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "5月22日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "The Usual Night　いつもの夜",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epiaj91bol",
    					"version": 10,
    					"title": "#1",
    					"endAt": 1674489480,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "お兄ちゃん、ガチャ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epjydsjwkc",
    					"version": 11,
    					"title": "第9話",
    					"endAt": 1673184540,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ゆとりですがなにか",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eppxx1qity",
    					"version": 7,
    					"title": "第11話(最終話)「涙の最終回スペシャル…命ってなに？」",
    					"endAt": 1673184540,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "14才の母～愛するために　生まれてきた～",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqlopvapx",
    					"version": 6,
    					"title": "第9話「出産・命をかけた24時間」",
    					"endAt": 1673184540,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "14才の母～愛するために　生まれてきた～",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epttru8r6q",
    					"version": 5,
    					"title": "第8話",
    					"endAt": 1672743540,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "愛してたって、秘密はある。",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep1p3g8jl2",
    					"version": 12,
    					"title": "第9話　時を超える真実",
    					"endAt": 1672743540,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ウチの娘は、彼氏が出来ない!!",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep775t5bif",
    					"version": 5,
    					"title": "第9話",
    					"endAt": 1672743540,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ヒガンバナ～警視庁捜査七課～",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdetj72qb",
    					"version": 11,
    					"title": "第8話",
    					"endAt": 1672743540,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "Q10",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epfezaxgwg",
    					"version": 6,
    					"title": "第10話(最終話)",
    					"endAt": 1672743540,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "愛してたって、秘密はある。",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epgqeeul0d",
    					"version": 11,
    					"title": "第8話",
    					"endAt": 1673184540,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ゆとりですがなにか",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epnl94k377",
    					"version": 5,
    					"title": "第9話",
    					"endAt": 1672743540,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "愛してたって、秘密はある。",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqs1rwofc",
    					"version": 11,
    					"title": "第9話(最終話)",
    					"endAt": 1672743540,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "Q10",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epru69dli6",
    					"version": 5,
    					"title": "第8話",
    					"endAt": 1673184540,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "銭ゲバ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzn37u48j",
    					"version": 12,
    					"title": "第8話　父に会う",
    					"endAt": 1672743540,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ウチの娘は、彼氏が出来ない!!",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8bduj0lg",
    					"version": 5,
    					"title": "第8話",
    					"endAt": 1672743540,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ヒガンバナ～警視庁捜査七課～",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epu0hhqgf0",
    					"version": 5,
    					"title": "第10話(最終話)",
    					"endAt": 1672743540,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ヒガンバナ～警視庁捜査七課～",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eponzqjf47",
    					"version": 6,
    					"title": "第10話「もう一度笑って…」",
    					"endAt": 1673184540,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "14才の母～愛するために　生まれてきた～",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep4d3v909o",
    					"version": 7,
    					"title": "第10話(最終話)",
    					"endAt": 1673184540,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ニッポンノワール－刑事Yの反乱－",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5ywlpjwm",
    					"version": 6,
    					"title": "第9話",
    					"endAt": 1673184540,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ニッポンノワール－刑事Yの反乱－",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdnc2z058",
    					"version": 5,
    					"title": "第9話(最終話)",
    					"endAt": 1673184540,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "銭ゲバ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epoiqkia42",
    					"version": 8,
    					"title": "第8話",
    					"endAt": 1673184540,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ニッポンノワール－刑事Yの反乱－",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epq2qgpbeh",
    					"version": 12,
    					"title": "第10話(最終話)　君と生きてたいよ",
    					"endAt": 1672743540,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ウチの娘は、彼氏が出来ない!!",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eptpmiytyf",
    					"version": 11,
    					"title": "第10話(最終話)",
    					"endAt": 1673184540,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ゆとりですがなにか",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epziciijsi",
    					"version": 6,
    					"title": "＃4 ライバル出現よ",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できないにはワケがある。",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3k1ws7gm",
    					"version": 6,
    					"title": "＃3 脱みちゅこよ",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できないにはワケがある。",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epgawl3oio",
    					"version": 6,
    					"title": "＃1 宣戦布告よ",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できないにはワケがある。",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epf50fcuqf",
    					"version": 6,
    					"title": "＃2 デートよ（人形無しで）",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "結婚できないにはワケがある。",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7g0wpgpe",
    					"version": 5,
    					"title": "第８話",
    					"endAt": 1673881140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "パーフェクトクライム",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkrurrff0",
    					"version": 7,
    					"title": "第2話「私だけ見て…！強引年下男子に恋心暴走！」",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ももいろ あんずいろ さくらいろ",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epbptmidy9",
    					"version": 7,
    					"title": "第1話「最悪な出会い…ちょっとHな恋物語開幕！」",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ももいろ あんずいろ さくらいろ",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epujnng55i",
    					"version": 5,
    					"title": "＃８　咎めてくれない ",
    					"endAt": 1673881140,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "この男は人生最大の過ちです",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7xwpdu7a",
    					"version": 7,
    					"title": "【予告】1月14日(土)22時00分 ~ 放送予定",
    					"endAt": 1679749140,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "大病院占拠",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ephpny6jqz",
    					"version": 3,
    					"title": "第4話 パパ活疑惑とクライアントの命令",
    					"endAt": 1673017199,
    					"broadcastDateLabel": "9月29日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チェイサーゲーム",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6q2ilax4",
    					"version": 3,
    					"title": "第3話 最初から完成された会社なんてない",
    					"endAt": 1673017199,
    					"broadcastDateLabel": "9月22日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チェイサーゲーム",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epaeed5wtr",
    					"version": 3,
    					"title": "第2話 優先すべきはコミュニケーションだ！",
    					"endAt": 1673017199,
    					"broadcastDateLabel": "9月15日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チェイサーゲーム",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3gdd1o5i",
    					"version": 3,
    					"title": "第1話 助けてと言えないクリエイターはダメなんだよ",
    					"endAt": 1673017199,
    					"broadcastDateLabel": "9月8日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チェイサーゲーム",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5x5f6xog",
    					"version": 2,
    					"title": "第4話 年上のオトコと同級生のオトコ",
    					"endAt": 1673017199,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "理想のオトコ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep16xwf365",
    					"version": 3,
    					"title": "第3話 これって勘違い？",
    					"endAt": 1673017199,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "理想のオトコ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6glfcfyk",
    					"version": 4,
    					"title": "第十話",
    					"endAt": 1673017199,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "闇芝居（生）",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epm71jfxso",
    					"version": 7,
    					"title": "第九話",
    					"endAt": 1673017199,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "闇芝居（生）",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epyivfwxga",
    					"version": 6,
    					"title": "#9 家族は解散可能？現実とSNS恋の三角関係！顔の見えない誰かを想う",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "向かいのバズる家族",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eprv85vxz7",
    					"version": 9,
    					"title": "#1 禁断の出逢い 公安捜査官×ヤクザ",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ケイ×ヤク −あぶない相棒−",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epygunfsup",
    					"version": 7,
    					"title": "【予告】1月19日(木) 23時30分 ~ 放送予定",
    					"endAt": 1674138600,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "ママはバーテンダー～今宵も踊ろう～",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "BS-TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epwnb9lil0",
    					"version": 11,
    					"title": "#3 伝説の裁判官が暴走凶悪犯の愛",
    					"endAt": 1674053940,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "イチケイのカラス",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epyjamwd93",
    					"version": 12,
    					"title": "#3 秘密のデート",
    					"endAt": 1674226740,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "オーバー・タイム",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epikzcsaib",
    					"version": 15,
    					"title": "#3 叱って欲しい女と男！？もりじパリでチャンス到来",
    					"endAt": 1674226740,
    					"broadcastDateLabel": "2008年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "Room Of King",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ept5rj7n31",
    					"version": 7,
    					"title": "#2 無人島からの脱出",
    					"endAt": 1674226740,
    					"broadcastDateLabel": "2002年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ホーム＆アウェイ",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep47pca0js",
    					"version": 10,
    					"title": "第17回 ｢タコ踊り!｣",
    					"endAt": 1672973940,
    					"broadcastDateLabel": "2000年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "温泉へ行こう2",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epd0umpqbu",
    					"version": 6,
    					"title": "第17話",
    					"endAt": 1672974000,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "キッズ･ウォー～ざけんなよ～",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "CBCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epafrm3f25",
    					"version": 8,
    					"title": "【予告】1月22日(日)24時25分 ~ 放送予定",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "アカイリンゴ",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmhzpjmdq",
    					"version": 8,
    					"title": "#10　キャンプに行ったら女がいなかった話・後編",
    					"endAt": 1672930800,
    					"broadcastDateLabel": "12月22日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "合コンに行ったら女がいなかった話",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epq0g65l0t",
    					"version": 2,
    					"title": "第4話（最終回） 夢に向かって",
    					"endAt": 1673017199,
    					"broadcastDateLabel": "12月22日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "超特急、地球を救え。",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epxjypax7c",
    					"version": 8,
    					"title": "第二話《ドラマシャワー》",
    					"endAt": 1672937940,
    					"broadcastDateLabel": "12月22日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "飴色パラドックス",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epti3pil77",
    					"version": 3,
    					"title": "第8話（最終回） パン子、遼平との出会いを思い出す",
    					"endAt": 1672932599,
    					"broadcastDateLabel": "12月22日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "自転車屋さんの高橋くん",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdodz0eqi",
    					"version": 6,
    					"title": "#10 姉妹を襲う衝撃の裏切り！予測不能な結末に涙する",
    					"endAt": 1674140280,
    					"broadcastDateLabel": "12月22日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "Sister",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep66bkgg4m",
    					"version": 17,
    					"title": "episode6　息子さんを僕にください！",
    					"endAt": 1675004340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epihpjtbey",
    					"version": 17,
    					"title": "Final episode　HAPPY HAPPY WEDDING!?",
    					"endAt": 1675004340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9lag24wj",
    					"version": 17,
    					"title": "episode5　Can you“Coming Out”？",
    					"endAt": 1675004340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9asptvsi",
    					"version": 72,
    					"title": "#2　恋が友情を壊す!?　裏切り者が早くも判明!!《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "7月30日(土)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "トモダチゲームＲ４",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep1uljpzxa",
    					"version": 21,
    					"title": "EPISODE 03《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "あのときキスしておけば",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epcjb3yl9g",
    					"version": 88,
    					"title": "#1　金か友情か…究極の心理ゲーム開幕《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "7月23日(土)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "トモダチゲームＲ４",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eprym7zwqs",
    					"version": 21,
    					"title": "EPISODE 04《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "あのときキスしておけば",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2syjpn66",
    					"version": 10,
    					"title": "第7話 ｢養女の秘密｣",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "危険なビーナス",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5fj6ofp4",
    					"version": 67,
    					"title": "#3　まさかのキス!!　新章スタート《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "8月6日(土)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "トモダチゲームＲ４",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epd1ftiixk",
    					"version": 61,
    					"title": "#4　天才VS悪魔 命がけのゲームついに決着!!《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "8月13日(土)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "トモダチゲームＲ４",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epuwzbpyrd",
    					"version": 21,
    					"title": "EPISODE 01《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "あのときキスしておけば",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epxbgotjl5",
    					"version": 21,
    					"title": "EPISODE 02《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "あのときキスしておけば",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep1es877wf",
    					"version": 27,
    					"title": "【予告】1月5日(木)22時 ~ 放送予定",
    					"endAt": 1677596340,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "忍者に結婚は難しい",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eptan0pgas",
    					"version": 14,
    					"title": "ファイナル　十月のチューリップ",
    					"endAt": 1672916340,
    					"broadcastDateLabel": "12月22日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "森村誠一ミステリースペシャル　終着駅シリーズ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epz85btd5m",
    					"version": 8,
    					"title": "Episode３",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "5月15日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "The Usual Night　いつもの夜",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkpr9rpps",
    					"version": 5,
    					"title": "第７話",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "パーフェクトクライム",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkwvohqzy",
    					"version": 5,
    					"title": "＃７　社長は卑怯です",
    					"endAt": 1673794740,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "この男は人生最大の過ちです",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmxtfmlfj",
    					"version": 2,
    					"title": "第10話 東京都江東区亀戸の純レバ丼",
    					"endAt": 1672930799,
    					"broadcastDateLabel": "12月22日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "孤独のグルメ Season5",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epu85fttpc",
    					"version": 3,
    					"title": "第3話",
    					"endAt": 1672930799,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ラブコメの掟～こじらせ女子と年下男子～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epfi6gksyp",
    					"version": 3,
    					"title": "第2話",
    					"endAt": 1672930799,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ラブコメの掟～こじらせ女子と年下男子～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9d2t4d94",
    					"version": 3,
    					"title": "第1話",
    					"endAt": 1674745199,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ラブコメの掟～こじらせ女子と年下男子～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7lsvhwy0",
    					"version": 4,
    					"title": "第6話",
    					"endAt": 1672930799,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不便な便利屋",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epfrch8qnh",
    					"version": 4,
    					"title": "第5話",
    					"endAt": 1672930799,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不便な便利屋",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epj85by7c1",
    					"version": 3,
    					"title": "第4話",
    					"endAt": 1672930799,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不便な便利屋",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ephwvh66x1",
    					"version": 3,
    					"title": "第4話 熊も見ているキノコ狩り",
    					"endAt": 1672930799,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ひとりキャンプで食って寝る",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epv0uzdr6c",
    					"version": 3,
    					"title": "第3話 嬬恋で焼き鳥ぺペロンチーノ",
    					"endAt": 1672930799,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ひとりキャンプで食って寝る",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epuhm9p1gw",
    					"version": 3,
    					"title": "第2話 磯釣りはひとりの始まり",
    					"endAt": 1672930799,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ひとりキャンプで食って寝る",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3kqkodsb",
    					"version": 3,
    					"title": "第1話 富士山でチーズドッグ",
    					"endAt": 1674140399,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ひとりキャンプで食って寝る",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9wv82l3a",
    					"version": 3,
    					"title": "第6話 箱根登山鉄道・塔ノ沢駅 「クリスマス編」",
    					"endAt": 1672930799,
    					"broadcastDateLabel": "2月11日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "鉄オタ道子、2万キロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epolxzkk0j",
    					"version": 3,
    					"title": "第5話 福島県・早戸駅 「絶景渡し船に乗れる駅」",
    					"endAt": 1672930799,
    					"broadcastDateLabel": "2月4日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "鉄オタ道子、2万キロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epe5uzgzm9",
    					"version": 3,
    					"title": "第4話 福島県・大川ダム公園駅 ｢音鉄男子現る……｣",
    					"endAt": 1672930799,
    					"broadcastDateLabel": "1月28日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "鉄オタ道子、2万キロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0trbwzm3",
    					"version": 7,
    					"title": "#4 サクラサクヒ",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2002年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "私立探偵 濱マイク",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epady6fgdl",
    					"version": 7,
    					"title": "#4 女の敵を騙し返す！ＶＳ美容品詐欺",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "チート～詐欺師の皆さん、ご注意ください～",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epduf39nz4",
    					"version": 5,
    					"title": "第16話",
    					"endAt": 1672887600,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "キッズ･ウォー～ざけんなよ～",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "CBCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eph8v9e3bo",
    					"version": 6,
    					"title": "第16回 ｢届かぬ想い｣",
    					"endAt": 1672887540,
    					"broadcastDateLabel": "2000年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "温泉へ行こう2",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2bs02syc",
    					"version": 10,
    					"title": "#8　暗殺者に復讐…衝撃の真実が",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "嘘の戦争",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6w6j9pcj",
    					"version": 10,
    					"title": "#7　宿敵長男に復讐！一族崩壊へ",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "嘘の戦争",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzemglu23",
    					"version": 6,
    					"title": "#24",
    					"endAt": 1672851840,
    					"broadcastDateLabel": "12月21日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "美男＜イケメン＞ですね",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eph8ftxxgp",
    					"version": 10,
    					"title": "授賞式の模様や受賞結果を一挙に紹介！",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "12月21日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "東京ドラマアウォード",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epqxlnaiee",
    					"version": 3,
    					"title": "第10話（最終回） ヤキモチキス＆遠距離恋愛チュウ",
    					"endAt": 1672847999,
    					"broadcastDateLabel": "12月21日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "キス×kiss×キス～メルティングナイト～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epii8l5el6",
    					"version": 2,
    					"title": "第12話（最終回） 夫婦円満の秘密",
    					"endAt": 1672846199,
    					"broadcastDateLabel": "12月21日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "夫婦円満レシピ～交換しない？一晩だけ〜《ドラマParavi》",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ephsdynczl",
    					"version": 20,
    					"title": "第5話《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "刑事ゼロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epbvh4f5nj",
    					"version": 7,
    					"title": "第十話 坂本龍馬､暗殺…",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "JIN -仁-",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep832hlwgc",
    					"version": 21,
    					"title": "第1話《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "刑事ゼロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epyjeghuna",
    					"version": 21,
    					"title": "第2話《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "刑事ゼロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epymd3iukn",
    					"version": 6,
    					"title": "#9 共犯者はあの上司!?逆転劇だ",
    					"endAt": 1672930740,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "小さな巨人",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep573f2g84",
    					"version": 22,
    					"title": "第2話《1/3（火）よる9時 シリーズファイナル放送記念》",
    					"endAt": 1672747140,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "DOCTORS 3 最強の名医",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5iwhfqch",
    					"version": 20,
    					"title": "第3話《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "刑事ゼロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epa8wlvaab",
    					"version": 20,
    					"title": "第4話《猫背椿 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "刑事ゼロ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0ww0mo9e",
    					"version": 21,
    					"title": "第3話《1/3（火）よる9時 シリーズファイナル放送記念》",
    					"endAt": 1672747140,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "DOCTORS 3 最強の名医",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epc8lehnyu",
    					"version": 23,
    					"title": "第1話《1/3（火）よる9時 シリーズファイナル放送記念》",
    					"endAt": 1672747140,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "DOCTORS 3 最強の名医",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eppx1u8bow",
    					"version": 23,
    					"title": "第4話《1/3（火）よる9時 シリーズファイナル放送記念》",
    					"endAt": 1672747140,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "DOCTORS 3 最強の名医",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep295e2zda",
    					"version": 21,
    					"title": "第10話「ディーバ」《season21 元日SP放送記念》",
    					"endAt": 1673438340,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "相棒 season17",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epo455f772",
    					"version": 37,
    					"title": "元日スペシャル　第11話『二人』《season21 元日SP放送記念》",
    					"endAt": 1673438340,
    					"broadcastDateLabel": "2022年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "相棒 season20",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep1anaomqv",
    					"version": 19,
    					"title": "元日スペシャル　第11話「オマエニツミハ」《season21 元日SP放送記念》",
    					"endAt": 1673438340,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "相棒 season19",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5u81m78i",
    					"version": 16,
    					"title": "第10話「サクラ」《season21 元日SP放送記念》",
    					"endAt": 1673438340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "相棒 season16",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3c8i9ypu",
    					"version": 17,
    					"title": "テレビ朝日開局60周年記念　元日スペシャル　第11話「ブラックアウト」《season21 元日SP放送記念》",
    					"endAt": 1673438340,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "相棒 season18",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epf9uuhjr3",
    					"version": 18,
    					"title": "第10話「英雄～罪深き者たち」《season21 元日SP放送記念》",
    					"endAt": 1673438340,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "相棒 season14",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epi56n7wza",
    					"version": 21,
    					"title": "第10話「帰還」《season21 元日SP放送記念》",
    					"endAt": 1673438340,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "相棒 season15",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eps6l6xp8y",
    					"version": 9,
    					"title": "Episode２",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "5月8日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "The Usual Night　いつもの夜",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9d7t0zt0",
    					"version": 5,
    					"title": "第６話",
    					"endAt": 1673708340,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "パーフェクトクライム",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmyvrlovb",
    					"version": 5,
    					"title": "＃６　癒しましょう",
    					"endAt": 1673708340,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "この男は人生最大の過ちです",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epoo3dq5yv",
    					"version": 2,
    					"title": "第9話 千葉県いすみ市大原のブタ肉塩焼ライスとミックスフライ",
    					"endAt": 1672844399,
    					"broadcastDateLabel": "12月21日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "孤独のグルメ Season5",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epy2xp6j1x",
    					"version": 20,
    					"title": "【予告】1月17日（火）21時00分～放送予定",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "星降る夜に",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep37t906d3",
    					"version": 4,
    					"title": "第4話 冷凍餃子と生姜焼き",
    					"endAt": 1672844399,
    					"broadcastDateLabel": "7月22日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "晩酌の流儀",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3mufxrom",
    					"version": 4,
    					"title": "第3話 台湾まぜそば",
    					"endAt": 1672844399,
    					"broadcastDateLabel": "7月15日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "晩酌の流儀",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5p52qylt",
    					"version": 4,
    					"title": "第2話 家焼肉",
    					"endAt": 1672844399,
    					"broadcastDateLabel": "7月8日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "晩酌の流儀",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epn85br2ns",
    					"version": 4,
    					"title": "第1話",
    					"endAt": 1673449199,
    					"broadcastDateLabel": "7月1日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "晩酌の流儀",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epk269phdl",
    					"version": 3,
    					"title": "第8話",
    					"endAt": 1672844399,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "来世ではちゃんとします",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0e47tfpc",
    					"version": 3,
    					"title": "第7話",
    					"endAt": 1672844399,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "来世ではちゃんとします",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplmj0pozu",
    					"version": 3,
    					"title": "第6話",
    					"endAt": 1672844399,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "来世ではちゃんとします",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmwi9a8oj",
    					"version": 6,
    					"title": "#8 爆発！深夜の家族会議！涙と怒り…家族が終わる瞬間",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "向かいのバズる家族",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epryuaiaxh",
    					"version": 21,
    					"title": "【予告】1月3日(火)21時 ~ 放送予定",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "新春ドラマスペシャル　DOCTORS～最強の名医～ファイナル",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epfhw1u44o",
    					"version": 7,
    					"title": "#3 どうして、僕が・・・！？お母さん、助けて！",
    					"endAt": 1673881140,
    					"broadcastDateLabel": "2014年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "僕のいた時間",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epjzowqrd9",
    					"version": 11,
    					"title": "#2 幼きわが子を虐待！SNSで人気の母親に下す判決！",
    					"endAt": 1674053940,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "イチケイのカラス",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epx68my396",
    					"version": 12,
    					"title": "#2 恋する二人",
    					"endAt": 1674226740,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "オーバー・タイム",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epscpbyjdy",
    					"version": 6,
    					"title": "#1 愛と偶然の旅立ち",
    					"endAt": 1674226740,
    					"broadcastDateLabel": "2002年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ホーム＆アウェイ",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdfohfggk",
    					"version": 9,
    					"title": "#3 二人の秘密・・・",
    					"endAt": 1673621940,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "流れ星",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epra7ptgqj",
    					"version": 8,
    					"title": "#3 妻と夫のダブル不倫",
    					"endAt": 1674053940,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不信のとき～ウーマン・ウォーズ～",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epp9no38lz",
    					"version": 17,
    					"title": "【予告】1月19日(木) 23時59分 ~ 放送予定",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "しょうもない僕らの恋愛論",
    					"isAvailable": true,
    					"broadcasterName": "読売テレビ",
    					"productionProviderName": "読売テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epk1ymi6tp",
    					"version": 12,
    					"title": "【予告】1月11日(水)22時00分  ~ 放送予定",
    					"endAt": 1673441940,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "リバーサルオーケストラ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epydpurakr",
    					"version": 7,
    					"title": "【予告】1月8日(日) 21時 ~ 放送予定",
    					"endAt": 1673179200,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "Get Ready!",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdcol7rh8",
    					"version": 11,
    					"title": "【予告】1月23日(月)24時59分 ~ 放送予定",
    					"endAt": 1674489480,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "すきすきワンワン！",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epxv25x0at",
    					"version": 12,
    					"title": "【予告】1月8日(日)22時30分 ~ 放送予定",
    					"endAt": 1673184540,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "ブラッシュアップライフ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7sxibktd",
    					"version": 5,
    					"title": "第15話",
    					"endAt": 1672801200,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "キッズ･ウォー～ざけんなよ～",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "CBCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8voiik7p",
    					"version": 6,
    					"title": "第15回 ｢女将の過ち｣",
    					"endAt": 1672801140,
    					"broadcastDateLabel": "2000年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "温泉へ行こう2",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8m9kc6pk",
    					"version": 11,
    					"title": "【予告】1月14日(土)25時30分 ~ 放送予定※2話以降、毎週土曜25時 ~ 放送予定",
    					"endAt": 1680971399,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "わたしの夫は―あの娘の恋人―",
    					"isAvailable": true,
    					"broadcasterName": "テレビ大阪",
    					"productionProviderName": "テレビ大阪"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmfj2fqq2",
    					"version": 13,
    					"title": "【予告】1月13日(金) 22時 ~ 放送予定",
    					"endAt": 1673614800,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "100万回 言えばよかった",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epilbdov8m",
    					"version": 6,
    					"title": "ep.6 消えたフェロモン彼氏!性欲はアウトソーシング!?の巻",
    					"endAt": 1672763040,
    					"broadcastDateLabel": "12月20日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "私のシてくれないフェロモン彼氏・通常版",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epx2ie7rjy",
    					"version": 6,
    					"title": "【前半ダイジェスト】#1～#6",
    					"endAt": 1674575820,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 2,
    					"seriesTitle": "私のシてくれないフェロモン彼氏・通常版",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep16vqk1p5",
    					"version": 8,
    					"title": "第8話（最終回） 本物のカリスマ",
    					"endAt": 1673364599,
    					"broadcastDateLabel": "12月20日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "完全に詰んだイチ子はもうカリスマになるしかないの",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ephejin3lg",
    					"version": 21,
    					"title": "第4話《北村匠海 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "にじいろカルテ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplimisllu",
    					"version": 5,
    					"title": "第9話 内通者の正体判明!全てが繋がる…黒幕の真の狙いとは一体!? ",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "6月10日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "インビジブル",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eppjtx47e8",
    					"version": 21,
    					"title": "第3話《北村匠海 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "にじいろカルテ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ephmbr4s33",
    					"version": 12,
    					"title": "第九話 あなたが見据えた未来に､私も…",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "リコカツ",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkzteab6n",
    					"version": 22,
    					"title": "第1話《北村匠海 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "にじいろカルテ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epsu82gdoh",
    					"version": 6,
    					"title": "第9話 時効当日最後の告白",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2008年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "流星の絆",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epw0fpfebp",
    					"version": 40,
    					"title": "2nd FLIGHT　空港の中心で愛をさけぶ《千葉雄大 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ-in the sky-",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8kibho4e",
    					"version": 10,
    					"title": "【予告】1月18日(水)22時 ~ 放送予定",
    					"endAt": 1677596340,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "スタンドUPスタート",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epaycywq8v",
    					"version": 36,
    					"title": "4th FLIGHT　嫌いになれない私たち《千葉雄大 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ-in the sky-",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epf6q679dt",
    					"version": 41,
    					"title": "1st FLIGHT　アテンションプリーズ《千葉雄大 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ-in the sky-",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epigq7oc16",
    					"version": 6,
    					"title": "第9話 ペアンの真実を暴け!!命がけの秘密!命がけの手術!医者の覚悟",
    					"endAt": 1672844340,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ブラックペアン",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epwoferxkz",
    					"version": 18,
    					"title": "【予告】1月7日(土)23時40分 ~ 放送予定",
    					"endAt": 1677596340,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "三千円の使いかた",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "東海テレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epgdt32our",
    					"version": 36,
    					"title": "3rd FLIGHT　ENDLESS RAIN《千葉雄大 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ-in the sky-",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epia4imocq",
    					"version": 21,
    					"title": "第2話《北村匠海 出演「星降る夜に」1/17（火）スタート記念》",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "にじいろカルテ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epvl45euhr",
    					"version": 23,
    					"title": "【予告】1月9日(月)21時 ~ 放送予定",
    					"endAt": 1677596340,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "女神の教室～リーガル青春白書～",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epg4s9pjrp",
    					"version": 8,
    					"title": "最終話 世界でひとつの君の花になる",
    					"endAt": 1673960340,
    					"broadcastDateLabel": "12月20日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "君の花になる",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eps2q1l4vp",
    					"version": 20,
    					"title": "最終回",
    					"endAt": 1673956740,
    					"broadcastDateLabel": "12月20日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "科捜研の女 2022",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epjo75mko7",
    					"version": 6,
    					"title": "Episode１",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "5月1日(日)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "The Usual Night　いつもの夜",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2unwtxrx",
    					"version": 5,
    					"title": "第５話",
    					"endAt": 1673621940,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "パーフェクトクライム",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3gsaujqi",
    					"version": 5,
    					"title": "＃５　何だこのモヤモヤ",
    					"endAt": 1673621940,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "この男は人生最大の過ちです",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9kawzlqg",
    					"version": 2,
    					"title": "第8話 東京都渋谷区代々木上原のエマダツィとパクシャパ",
    					"endAt": 1672757999,
    					"broadcastDateLabel": "12月20日(火)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "孤独のグルメ Season5",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep4o7wgx1e",
    					"version": 19,
    					"title": "【予告】1月5日(木)21時00分～放送予定",
    					"endAt": 1672919940,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "警視庁アウトサイダー",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep1b4v1guw",
    					"version": 17,
    					"title": "【予告】1月14日(土)23時00分～放送予定",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "ハマる男に蹴りたい女",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epd55jdxhb",
    					"version": 16,
    					"title": "【予告】1月20日(金)23時15分～放送予定",
    					"endAt": 1674224040,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "リエゾン－こどものこころ診療所－",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epbqf9kt6j",
    					"version": 4,
    					"title": "第1話「正義」後編",
    					"endAt": 1672757999,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "警視庁強行犯係・樋口顕《今野敏サスペンス》",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5enu4x9n",
    					"version": 5,
    					"title": "第1話「正義」前編",
    					"endAt": 1674399599,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "警視庁強行犯係・樋口顕《今野敏サスペンス》",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplhn8f5y6",
    					"version": 3,
    					"title": "第2話 失敗は恋の始まり",
    					"endAt": 1672757999,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "理想のオトコ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplhkcrhar",
    					"version": 2,
    					"title": "第1話 人生最大のモテ期到来!?",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "理想のオトコ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epm5sal9yu",
    					"version": 2,
    					"title": "第12話（最終回） アラサーちゃんの恋の行方",
    					"endAt": 1672757999,
    					"broadcastDateLabel": "2014年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "アラサーちゃん無修正",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkbxcx578",
    					"version": 2,
    					"title": "第11話 恋とセックスとモテメール術",
    					"endAt": 1672757999,
    					"broadcastDateLabel": "2014年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "アラサーちゃん無修正",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epr6rd6jpt",
    					"version": 2,
    					"title": "第10話 アラサー男女の温泉旅行あるある",
    					"endAt": 1672757999,
    					"broadcastDateLabel": "2014年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "アラサーちゃん無修正",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epchlkun3s",
    					"version": 2,
    					"title": "第9話 女のひとりH事情",
    					"endAt": 1672757999,
    					"broadcastDateLabel": "2014年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "アラサーちゃん無修正",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epbljljfai",
    					"version": 3,
    					"title": "第6話",
    					"endAt": 1672757999,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "フリンジマン～愛人の作り方教えます～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmzcnknsx",
    					"version": 3,
    					"title": "第5話",
    					"endAt": 1672757999,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "フリンジマン～愛人の作り方教えます～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplxwda5rb",
    					"version": 3,
    					"title": "第4話",
    					"endAt": 1672757999,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "フリンジマン～愛人の作り方教えます～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0jrdm0y8",
    					"version": 19,
    					"title": "【予告】12月29日（木）21時00分～放送予定",
    					"endAt": 1673524740,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "西村京太郎 トラベルミステリー",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epu6io9yo5",
    					"version": 24,
    					"title": "【予告】12月27日（火）20時～放送予定",
    					"endAt": 1673348340,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "おかしな刑事",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epz4o186h0",
    					"version": 11,
    					"title": "【予告】1月5日(木) 24時59分 ~ 放送予定",
    					"endAt": 1672934280,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "あなたは私におとされたい",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep6mtglkwh",
    					"version": 12,
    					"title": "#3 宿る命、始まる恋",
    					"endAt": 1673708340,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "医師たちの恋愛事情",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epk4wuynv8",
    					"version": 15,
    					"title": "#2 ピンチはチャンス！？大物アーチスト登場！！",
    					"endAt": 1674226740,
    					"broadcastDateLabel": "2008年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "Room Of King",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep02832m3l",
    					"version": 12,
    					"title": "#3 男子、恋にタメ息",
    					"endAt": 1673708340,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "アタシんちの男子",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eptmbx9c3r",
    					"version": 19,
    					"title": "#3 女の敵は絶対に許さない！",
    					"endAt": 1673708340,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BOSS 配信バージョン",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epa8lg2oou",
    					"version": 6,
    					"title": "第14回 ｢喜びの再会｣",
    					"endAt": 1672714740,
    					"broadcastDateLabel": "2000年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "温泉へ行こう2",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "TBS"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epegvamwr1",
    					"version": 5,
    					"title": "第14話",
    					"endAt": 1672714800,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "キッズ･ウォー～ざけんなよ～",
    					"isAvailable": true,
    					"broadcasterName": "TBS",
    					"productionProviderName": "CBCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0snuzrzm",
    					"version": 12,
    					"title": "#10　最終回…なのに新たな恋！？",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "大豆田とわ子と三人の元夫",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epunsoddzz",
    					"version": 10,
    					"title": "#5　一流銀行マンに華麗なる復讐",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "嘘の戦争",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep8a5qi2op",
    					"version": 10,
    					"title": "#6　首謀者と激突…暴かれる正体",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "嘘の戦争",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep78f6yjyn",
    					"version": 5,
    					"title": "第４話",
    					"endAt": 1673535540,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "パーフェクトクライム",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7ajef13k",
    					"version": 5,
    					"title": "＃４　禁断の果実を口に",
    					"endAt": 1673535540,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "この男は人生最大の過ちです",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epwvwzac3y",
    					"version": 4,
    					"title": "第1話",
    					"endAt": 1673621999,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不便な便利屋",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epy9femmfx",
    					"version": 7,
    					"title": "#2 キスで結ばれた二人に忍びよる病魔！！",
    					"endAt": 1673881140,
    					"broadcastDateLabel": "2014年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "僕のいた時間",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epg0p60y2j",
    					"version": 12,
    					"title": "#1 第1話",
    					"endAt": 1674226740,
    					"broadcastDateLabel": "1999年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "オーバー・タイム",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epgpp9z8a3",
    					"version": 12,
    					"title": "#1 型破りの裁判官VS堅物エリート裁判官！バディ誕生",
    					"endAt": 1674053940,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "イチケイのカラス",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2cg8osaj",
    					"version": 13,
    					"title": "#3 真犯人現る！闇夜の決闘！！",
    					"endAt": 1673621940,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "探偵の探偵",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epxl3z4jgl",
    					"version": 9,
    					"title": "#2 命がけの想い",
    					"endAt": 1673621940,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "流れ星",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epv732c18a",
    					"version": 9,
    					"title": "#2 妻と愛人の妊娠戦争・・・",
    					"endAt": 1674053940,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不信のとき～ウーマン・ウォーズ～",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epkxbgddt4",
    					"version": 27,
    					"title": "File:003《伊藤英明 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1677423540,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ダブルス～二人の刑事",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzswh2hfm",
    					"version": 39,
    					"title": "第3話《中谷美紀 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1677423540,
    					"broadcastDateLabel": "2012年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "聖なる怪物たち",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5njwoduu",
    					"version": 40,
    					"title": "第1話《中谷美紀 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1677423540,
    					"broadcastDateLabel": "2012年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "聖なる怪物たち",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epamjxoklm",
    					"version": 27,
    					"title": "File:004《伊藤英明 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1677423540,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ダブルス～二人の刑事",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epcva9adug",
    					"version": 27,
    					"title": "File:002《伊藤英明 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1677423540,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ダブルス～二人の刑事",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplyz4cz4e",
    					"version": 38,
    					"title": "第2話《中谷美紀 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1677423540,
    					"broadcastDateLabel": "2012年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "聖なる怪物たち",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epycbbezd7",
    					"version": 39,
    					"title": "第4話《中谷美紀 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1677423540,
    					"broadcastDateLabel": "2012年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "聖なる怪物たち",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplh2as7vo",
    					"version": 29,
    					"title": "File:001《伊藤英明 出演「レジェンド＆バタフライ」1/27公開記念》",
    					"endAt": 1677423540,
    					"broadcastDateLabel": "2013年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ダブルス～二人の刑事",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7tjo8jwt",
    					"version": 5,
    					"title": "第３話",
    					"endAt": 1673449140,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "パーフェクトクライム",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epo31sge8f",
    					"version": 5,
    					"title": "＃３　乱れて・ま・す・よ",
    					"endAt": 1673449140,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "この男は人生最大の過ちです",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epoz5k9w1p",
    					"version": 6,
    					"title": "【TVer限定】テレビを見た8人",
    					"endAt": 1673269200,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "【エルピス スピンオフ】テレビを見た8人",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep22pfr8l3",
    					"version": 3,
    					"title": "第1話 ソロアフタヌーンティー＆ヘリクルーズ",
    					"endAt": 1673189999,
    					"broadcastDateLabel": "4月6日(水)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ソロ活女子のススメ2",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epjen87ts1",
    					"version": 10,
    					"title": "#3　嘘の強要 刑事に30年分の復讐",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "嘘の戦争",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzxc9jq2d",
    					"version": 10,
    					"title": "#4　裏金５億奪え…政治家に復讐",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "嘘の戦争",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epp9zrze23",
    					"version": 12,
    					"title": "#9　遂にクライマックス！最後の決断・幸せの行方",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "大豆田とわ子と三人の元夫",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplsz1q0ri",
    					"version": 39,
    					"title": "第2話　涙のキス《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "鈍色の箱の中で",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzhyp3979",
    					"version": 38,
    					"title": "第3話　略奪のキス《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "鈍色の箱の中で",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eprsmu7mx8",
    					"version": 39,
    					"title": "第1話　一番近くて、遠いキス《久保田紗友 出演「ハマる男に蹴りたい女」1/14開始記念》",
    					"endAt": 1672757940,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "鈍色の箱の中で",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7xztx8qx",
    					"version": 18,
    					"title": "最終話　これから描く未来には、いつも君がいてほしい",
    					"endAt": 1673704740,
    					"broadcastDateLabel": "12月17日(土)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "ボーイフレンド降臨！",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epg8w0lb31",
    					"version": 5,
    					"title": "第２話",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "パーフェクトクライム",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3zan9ou6",
    					"version": 5,
    					"title": "＃２　人生最大の不覚",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "この男は人生最大の過ちです",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep5awieu5c",
    					"version": 12,
    					"title": "#2 命がけの決断！！",
    					"endAt": 1673708340,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "医師たちの恋愛事情",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epd4t3umpw",
    					"version": 16,
    					"title": "#3 世界で一番ステキなプレゼント",
    					"endAt": 1673362740,
    					"broadcastDateLabel": "1994年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "妹よ",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzebonf7n",
    					"version": 12,
    					"title": "#2 男子のフェロモン",
    					"endAt": 1673708340,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "アタシんちの男子",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epvt0g0mdd",
    					"version": 21,
    					"title": "#2 知りたい…好奇心という罪",
    					"endAt": 1673708340,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BOSS 配信バージョン",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epuv7b0gxb",
    					"version": 6,
    					"title": "【見どころ】ドラマプレゼンター赤ペン瀧川の「エルピス」第8話振り返り！",
    					"endAt": 1673269200,
    					"broadcastDateLabel": "12月16日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 2,
    					"seriesTitle": "エルピス―希望、あるいは災い―",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epg44bvauv",
    					"version": 10,
    					"title": "トークテーマ「ドラマの思い出」",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "12月16日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "Dr.コトー診療所 16年ぶりの同窓会",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epykodgips",
    					"version": 16,
    					"title": "CASE 4《山崎育三郎 出演「リエゾン」1/20（金）スタート記念》",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "グッドパートナー 無敵の弁護士",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7g7nihw4",
    					"version": 16,
    					"title": "CASE 1《山崎育三郎 出演「リエゾン」1/20（金）スタート記念》",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "グッドパートナー 無敵の弁護士",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epomkhgmfm",
    					"version": 16,
    					"title": "CASE 3《山崎育三郎 出演「リエゾン」1/20（金）スタート記念》",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "グッドパートナー 無敵の弁護士",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep21jzb72o",
    					"version": 16,
    					"title": "CASE 2《山崎育三郎 出演「リエゾン」1/20（金）スタート記念》",
    					"endAt": 1673103540,
    					"broadcastDateLabel": "2016年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "グッドパートナー 無敵の弁護士",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epyx0y0ba1",
    					"version": 17,
    					"title": "＃8「最終回！爆笑と号泣の卒業グランプリ」",
    					"endAt": 1674224040,
    					"broadcastDateLabel": "12月16日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "最初はパー",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep0c7vs2g3",
    					"version": 2,
    					"title": "第7話（最終回）",
    					"endAt": 1673607599,
    					"broadcastDateLabel": "12月16日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "記憶捜査3～新宿東署事件ファイル～",
    					"isAvailable": true,
    					"broadcasterName": "テレビ東京",
    					"productionProviderName": "テレビ東京"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epas5t83c8",
    					"version": 8,
    					"title": "第1話",
    					"endAt": 1673701140,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "先に生まれただけの僕",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epybu1anbi",
    					"version": 8,
    					"title": "第1話",
    					"endAt": 1673701140,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ザ・クイズショウ",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epr7nv1v45",
    					"version": 5,
    					"title": "第１話",
    					"endAt": 1673276340,
    					"broadcastDateLabel": "2019年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "パーフェクトクライム",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epc217s6n3",
    					"version": 5,
    					"title": "＃１　奴隷にしてください",
    					"endAt": 1673276340,
    					"broadcastDateLabel": "2020年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "この男は人生最大の過ちです",
    					"isAvailable": true,
    					"broadcasterName": "ABCテレビ",
    					"productionProviderName": "ABCテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epcr35nz0o",
    					"version": 15,
    					"title": "10分くらいでわかる「クレッシェンドで進め」最終エピソードダイジェスト",
    					"endAt": 1673815740,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 2,
    					"seriesTitle": "ZIP!朝ドラマ「クレッシェンドで進め」",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2sv9zynq",
    					"version": 12,
    					"title": "#1 最愛の人は一年の命 契約から始まる愛",
    					"endAt": 1673621940,
    					"broadcastDateLabel": "2010年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "流れ星",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep4l5biyoj",
    					"version": 12,
    					"title": "#2 狙われる命、暴かれる秘密",
    					"endAt": 1673621940,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "探偵の探偵",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep2ehjiq2a",
    					"version": 18,
    					"title": "#1 男女9人で同居！？謎のゲームKINGが今始まる",
    					"endAt": 1674226740,
    					"broadcastDateLabel": "2008年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "Room Of King",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep65rngeuz",
    					"version": 10,
    					"title": "#1 不妊症・・・情事を覗き見してみませんか？",
    					"endAt": 1674053940,
    					"broadcastDateLabel": "2006年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "不信のとき～ウーマン・ウォーズ～",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epuhklzjiq",
    					"version": 9,
    					"title": "#1 難病と闘い今を生きる青年の物語！！あなたは全力で生きてますか？",
    					"endAt": 1673881140,
    					"broadcastDateLabel": "2014年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "僕のいた時間",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epa3w2f8ja",
    					"version": 15,
    					"title": "#3 実は運命の人・・・嘘と本気で揺れる心",
    					"endAt": 1674226740,
    					"broadcastDateLabel": "1997年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "バージンロード",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep7k010mgd",
    					"version": 10,
    					"title": "#2　詐欺で復讐…30年前の嘘と真実",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "嘘の戦争",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epo8kbul5c",
    					"version": 11,
    					"title": "#1＜前編＞　天才詐欺師の復讐劇が開幕",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "嘘の戦争",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eppukyy8d4",
    					"version": 12,
    					"title": "#8　ファミレスの密会～仕事、恋、揺れる感情",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2021年放送",
    					"isNHKContent": false,
    					"isSubtitle": true,
    					"ribbonID": 0,
    					"seriesTitle": "大豆田とわ子と三人の元夫",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ept19srcdx",
    					"version": 12,
    					"title": "【予告】1月16日(月)22時 ~ 放送予定",
    					"endAt": 1681131600,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "罠の戦争",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eprsrcn2ms",
    					"version": 10,
    					"title": "#1＜後編＞　天才詐欺師の復讐劇が開幕",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "2017年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "嘘の戦争",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epiymny27u",
    					"version": 8,
    					"title": "【予告】1月19日(木)24時25分 ～ 放送予定",
    					"endAt": 1680793200,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "インフォーマ",
    					"isAvailable": true,
    					"broadcasterName": "カンテレ",
    					"productionProviderName": "カンテレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eplxlh0uo5",
    					"version": 13,
    					"title": "#45 ついに恋に決着…！？卒業式",
    					"endAt": 1673815740,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "ZIP!朝ドラマ「クレッシェンドで進め」",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "eps57tlkni",
    					"version": 6,
    					"title": "【PR】#45 ついに恋に決着…！？卒業式",
    					"endAt": 1673815740,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 3,
    					"seriesTitle": "ZIP!朝ドラマ「クレッシェンドで進め」",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epetyjj463",
    					"version": 7,
    					"title": "#44(最終話) 僕たちだけの物語、完！！",
    					"endAt": 1673815740,
    					"broadcastDateLabel": "12月16日(金)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "ZIP!朝ドラマ「クレッシェンドで進め」",
    					"isAvailable": true,
    					"broadcasterName": "日テレ",
    					"productionProviderName": "日テレ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epidlkdntx",
    					"version": 7,
    					"title": "【予告】毎週木曜25時29分 ~ 放送中",
    					"endAt": 1675961940,
    					"broadcastDateLabel": "",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "飴色パラドックス",
    					"isAvailable": true,
    					"broadcasterName": "MBS毎日放送",
    					"productionProviderName": "MBS毎日放送"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epyr94pbev",
    					"version": 11,
    					"title": "トークテーマ「変わったこと・変わらなかったこと」",
    					"endAt": 1675177140,
    					"broadcastDateLabel": "12月15日(木)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "Dr.コトー診療所 16年ぶりの同窓会",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep93u0xurg",
    					"version": 18,
    					"title": "episode2　けんかをやめて",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep9angtjxg",
    					"version": 18,
    					"title": "episode4　第三の男",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmhohxdsb",
    					"version": 18,
    					"title": "episode1　OPEN THE DOOR！",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epktl3msti",
    					"version": 6,
    					"title": "第1話 視聴率",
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
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epdv9nq269",
    					"version": 18,
    					"title": "episode3　君の名は。",
    					"endAt": 1674399540,
    					"broadcastDateLabel": "2018年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "おっさんずラブ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epxoifqd85",
    					"version": 18,
    					"title": "【予告】12月22日（木）20時～放送予定",
    					"endAt": 1672916340,
    					"broadcastDateLabel": "12月12日(月)放送分",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 1,
    					"seriesTitle": "森村誠一ミステリースペシャル　終着駅シリーズ",
    					"isAvailable": true,
    					"broadcasterName": "テレビ朝日",
    					"productionProviderName": "テレビ朝日"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epmd8b1nvt",
    					"version": 16,
    					"title": "#3 キスと接点",
    					"endAt": 1674140340,
    					"broadcastDateLabel": "2005年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "スローダンス",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "epzv8gz5y4",
    					"version": 20,
    					"title": "#1 最強アラフォー女刑事、ボスになる！",
    					"endAt": 1673708340,
    					"broadcastDateLabel": "2009年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "BOSS 配信バージョン",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			},
    			{
    				"type": "episode",
    				"content": {
    					"id": "ep3jmsgejw",
    					"version": 9,
    					"title": "#1 ルールと衝突！熱血ドクターが恋に落ちたのは鉄の女！！",
    					"endAt": 1673708340,
    					"broadcastDateLabel": "2015年放送",
    					"isNHKContent": false,
    					"isSubtitle": false,
    					"ribbonID": 0,
    					"seriesTitle": "医師たちの恋愛事情",
    					"isAvailable": true,
    					"broadcasterName": "フジテレビ",
    					"productionProviderName": "フジテレビ"
    				},
    				"isLater": false
    			}
    		],
    		"filterKey": null,
    		"resultCount": 948,
    		"sortKey": "open_at",
    		"tag": {
    			"id": "drama",
    			"name": "ドラマ"
    		}
    	}
    }

</details>
