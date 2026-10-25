## 概要

https://tver.jp/newer にアクセスした際に表示されるコンテンツを取得することが可能。  
現状では 100 件のデータが返却される。  
新着情報はエンドポイントを変えることでジャンルによる絞り込みも可能。  
基本的にページに表示されるコンテンツの全てが取得可能。

## メソッド

GET

## エンドポイント

`https://service-api.tver.jp/api/v1/callNewerDetail/{ジャンル}`

※`platform-api.tver.jp`の同名API(`https://platform-api.tver.jp/service/api/v1/callNewerDetail`)にも、`platform_uid`と`platform_token`をクエリに付ければ同じ内容でアクセスできます。トークンなしでは使用できません。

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
    $response = Invoke-RestMethod 'https://service-api.tver.jp/api/v1/callNewerDetail/all' -Method 'GET' -Headers $headers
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
    				"id": "all",
    				"version": 1,
    				"title": "すべて"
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
    						"id": "epgem8uact",
    						"version": 8,
    						"title": "東野八瀬オーディション",
    						"endAt": 1673794740,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ランジャタイのがんばれ地上波！",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672593300,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epgq0wbd84",
    						"version": 11,
    						"title": "アンジュルムに根ホリ葉ホリ・未公開特別編",
    						"endAt": 1673794740,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ホリケンのみんなともだち",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672592400,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epu7bss2hz",
    						"version": 13,
    						"title": "特別編　イワクラと吉住の2022",
    						"endAt": 1673794740,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "イワクラと吉住の番組",
    						"isAvailable": true,
    						"broadcasterName": "テレビ朝日",
    						"productionProviderName": "テレビ朝日"
    					},
    					"startAt": 1672591500,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epx1kdo7yq",
    						"version": 6,
    						"title": "超気持ちいい！マンガみたいな奇跡に菜々緒絶叫",
    						"endAt": 1673881140,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ぴったり10万円",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672591200,
    					"endAt": 1673881140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epoil0x8cl",
    						"version": 2,
    						"title": "超過酷！世界のヤバ道トラック運転手密着旅",
    						"endAt": 1675004399,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "THEパニックドライブ",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672590600,
    					"endAt": 1675004399
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epqtem64mr",
    						"version": 5,
    						"title": "大阪・西成VS東京・蒲田でロケ土産話バトル",
    						"endAt": 1673796240,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ロケバナシGP",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672590300,
    					"endAt": 1673796240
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
    						"id": "eppcxh7mkl",
    						"version": 5,
    						"title": "年貢芸人お正月三夜連続SP①▼魔術芸人？＆ＳＭ芸人㊙ネタ連打に殿ご立腹？",
    						"endAt": 1675436340,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "年貢芸人",
    						"isAvailable": true,
    						"broadcasterName": "読売テレビ",
    						"productionProviderName": "読売テレビ"
    					},
    					"startAt": 1672590000,
    					"endAt": 1675436340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ephd4aq0py",
    						"version": 11,
    						"title": "台湾「永康街」汁なし担々麺",
    						"endAt": 1673796540,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "屋台メシ部、はじめました Season2",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "BS日テレ"
    					},
    					"startAt": 1672588800,
    					"endAt": 1673796540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epn1tab5sj",
    						"version": 8,
    						"title": "持ってる男＆動じない男決定戦！",
    						"endAt": 1673881140,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "コムドットって何？",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672587000,
    					"endAt": 1673881140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epvy8wgrbx",
    						"version": 7,
    						"title": "ヘリコプターで日本横断“開運”5人旅!!",
    						"endAt": 1673670540,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "King & Princeる。",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672586700,
    					"endAt": 1673670540
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epffxr79kg",
    						"version": 7,
    						"title": "人気芸人が東西真っ二つにわかれ、珠玉のネタで大激突！",
    						"endAt": 1673783940,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "笑いの王者が大集結！ドリーム東西ネタ合戦2023",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "TBS"
    					},
    					"startAt": 1672586100,
    					"endAt": 1673783940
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
    						"id": "eptfvq5ttd",
    						"version": 5,
    						"title": "激シブの“ジモ泉”発見！『かわら屋敷温泉』(2)",
    						"endAt": 1675177140,
    						"broadcastDateLabel": "12月24日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "中島知子のおんせんさんぽ",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "TOSテレビ大分"
    					},
    					"startAt": 1672585200,
    					"endAt": 1675177140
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
    						"id": "epdnejtx27",
    						"version": 6,
    						"title": "本当にスゴいモノマネ714ネタ厳選ベスト20",
    						"endAt": 1675004399,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ものまねのプロ216人がガチで選んだ　いま本当にスゴい！ものまねランキング",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672585200,
    					"endAt": 1675004399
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
    						"id": "epqnab8k46",
    						"version": 6,
    						"title": "特別ルール導入でハプニング＆お笑い満載の旅！",
    						"endAt": 1673794740,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "有吉の冬休み2023 密着77時間in沖縄",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672583400,
    					"endAt": 1673794740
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
    					"startAt": 1672583400,
    					"endAt": 1673873940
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
    						"id": "epmdr77st4",
    						"version": 3,
    						"title": "またまた それやっちゃう？あの大ヒット曲 ご本人は何点出せるのか新春SP",
    						"endAt": 1674997199,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ＴＨＥカラオケ★バトル",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672578001,
    					"endAt": 1674997199
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epriag4t2b",
    						"version": 7,
    						"title": "ウズベキスタン・大自然の荒馬に…井上芳雄が出会った（#405）",
    						"endAt": 1673787600,
    						"broadcastDateLabel": "2004年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "【期間限定】世界ウルルン滞在記",
    						"isAvailable": true,
    						"broadcasterName": "MBS毎日放送",
    						"productionProviderName": "MBS毎日放送"
    					},
    					"startAt": 1672578000,
    					"endAt": 1673787600
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep1tq5oy64",
    						"version": 6,
    						"title": "新春スペシャル！京都＆奈良で古社・古寺巡礼！国宝・重文ざんまい！～京都二大古社で初詣！世界遺産 興福寺＆飛鳥時代創建の當麻寺でお宝仏像・名建築～",
    						"endAt": 1673348340,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ぶらぶら美術・博物館",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "BS日テレ"
    					},
    					"startAt": 1672577640,
    					"endAt": 1673348340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epyxv4w7ur",
    						"version": 6,
    						"title": "第5部　東野幸治＆ナイナイがMC！",
    						"endAt": 1673081940,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "笑って年越し！世代対決 昭和芸人 vs 平成・令和芸人",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672574400,
    					"endAt": 1673081940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epw5mj0ce7",
    						"version": 6,
    						"title": "あけましていい正月だなスペシャル",
    						"endAt": 1673794740,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ドリフに大挑戦スペシャル",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672574400,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epurxstftu",
    						"version": 8,
    						"title": "0円食堂が初の海外へ!台湾0泊2日の弾丸ロケで小籠包とタピオカ作り&広瀬すず・櫻井翔が参戦!富士山舞台に自転車対決&手作り“おっぱい”で1m超のモンスター釣れ! (2)",
    						"endAt": 1673171940,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ザ！鉄腕！DASH!!",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672574400,
    					"endAt": 1673171940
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
    					"startAt": 1672574400,
    					"endAt": 1673690340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eptmo6si2z",
    						"version": 6,
    						"title": "第4部　東野幸治＆ナイナイがMC！",
    						"endAt": 1673081940,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "笑って年越し！世代対決 昭和芸人 vs 平成・令和芸人",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672574400,
    					"endAt": 1673081940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eppsmxl4jz",
    						"version": 6,
    						"title": "第3部　東野幸治＆ナイナイがMC！",
    						"endAt": 1673081940,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "笑って年越し！世代対決 昭和芸人 vs 平成・令和芸人",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672574400,
    					"endAt": 1673081940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epoh9iwm3z",
    						"version": 5,
    						"title": "チェック３＆４",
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
    					"startAt": 1672574400,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epmem4yvbf",
    						"version": 8,
    						"title": "0円食堂が初の海外へ!台湾0泊2日の弾丸ロケで小籠包とタピオカ作り&広瀬すず・櫻井翔が参戦!富士山舞台に自転車対決&手作り“おっぱい”で1m超のモンスター釣れ! (3)",
    						"endAt": 1673171940,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ザ！鉄腕！DASH!!",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672574400,
    					"endAt": 1673171940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epj87il7ze",
    						"version": 8,
    						"title": "0円食堂が初の海外へ!台湾0泊2日の弾丸ロケで小籠包とタピオカ作り&広瀬すず・櫻井翔が参戦!富士山舞台に自転車対決&手作り“おっぱい”で1m超のモンスター釣れ! (1)",
    						"endAt": 1673171940,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ザ！鉄腕！DASH!!",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672574400,
    					"endAt": 1673171940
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
    					"startAt": 1672574400,
    					"endAt": 1673690340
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
    					"startAt": 1672574400,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epcafglfwr",
    						"version": 5,
    						"title": "第7部　東野幸治＆ナイナイがMC！",
    						"endAt": 1673081940,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "笑って年越し！世代対決 昭和芸人 vs 平成・令和芸人",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672574400,
    					"endAt": 1673081940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epbs2d6itc",
    						"version": 6,
    						"title": "第6部　東野幸治＆ナイナイがMC！",
    						"endAt": 1673081940,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "笑って年越し！世代対決 昭和芸人 vs 平成・令和芸人",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672574400,
    					"endAt": 1673081940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep9z81db7f",
    						"version": 5,
    						"title": "内村・宮川・千鳥が初笑い4時間SP",
    						"endAt": 1673179140,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "笑神様は突然に…",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672574400,
    					"endAt": 1673179140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep9x0yhi5p",
    						"version": 8,
    						"title": "チェック５＆６",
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
    					"startAt": 1672574400,
    					"endAt": 1673794740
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
    					"startAt": 1672574400,
    					"endAt": 1673690340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep1ulhypm3",
    						"version": 5,
    						"title": "内村・宮川・千鳥が初笑い4時間SP",
    						"endAt": 1673179140,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "笑神様は突然に…",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672574400,
    					"endAt": 1673179140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep0sp2esbu",
    						"version": 6,
    						"title": "第2部　東野幸治＆ナイナイがMC！",
    						"endAt": 1673081940,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "笑って年越し！世代対決 昭和芸人 vs 平成・令和芸人",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672574400,
    					"endAt": 1673081940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep03k769kd",
    						"version": 11,
    						"title": "第1部　東野幸治＆ナイナイがMC！",
    						"endAt": 1673081940,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "笑って年越し！世代対決 昭和芸人 vs 平成・令和芸人",
    						"isAvailable": true,
    						"broadcasterName": "日テレ",
    						"productionProviderName": "日テレ"
    					},
    					"startAt": 1672574400,
    					"endAt": 1673081940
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
    					"startAt": 1672563600,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eptw6f96x0",
    						"version": 2,
    						"title": "ファイナリスト芸人が夢の競演！幻の優勝ネタ祭り",
    						"endAt": 1675004399,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "新春！幻の優勝ネタ祭り",
    						"isAvailable": true,
    						"broadcasterName": "テレビ東京",
    						"productionProviderName": "テレビ東京"
    					},
    					"startAt": 1672560007,
    					"endAt": 1675004399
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
    					"startAt": 1672560000,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epumjehtln",
    						"version": 7,
    						"title": "「路上でキス願望!?バラエティーで生き残りをかける女性タレント大集合！」",
    						"endAt": 1673767740,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "東野＆吉田のほっとけない人",
    						"isAvailable": true,
    						"broadcasterName": "MBS毎日放送",
    						"productionProviderName": "MBS毎日放送"
    					},
    					"startAt": 1672558200,
    					"endAt": 1673767740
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
    					"startAt": 1672552800,
    					"endAt": 1673708340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epfd6yamgd",
    						"version": 9,
    						"title": "各曜日の人気コーナーお正月スペシャル版！",
    						"endAt": 1673189940,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "よ～いドン！お正月スペシャル",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1672548600,
    					"endAt": 1673189940
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep4fzkawxw",
    						"version": 6,
    						"title": "金バク！2023 お年玉大放出SP",
    						"endAt": 1673604000,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "金バク！",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "OHK 岡山放送"
    					},
    					"startAt": 1672546800,
    					"endAt": 1673604000
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epwp5w297o",
    						"version": 6,
    						"title": "秋田出身の芸能人が秋田を語る",
    						"endAt": 1673755140,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "秋田県人会新春トーク　とっぴんぱらりのぷぅ",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "AKT秋田テレビ"
    					},
    					"startAt": 1672545600,
    					"endAt": 1673755140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epmbwoklss",
    						"version": 17,
    						"title": "年越しSP 2022→2023【中編】 2023踊り初め！ダンスメドレー☆新春10連発メドレー ほか",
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
    					"startAt": 1672545600,
    					"endAt": 1673794740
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
    						"id": "epwe9gmr48",
    						"version": 5,
    						"title": "城めぐり酒蔵めぐり！西国街道300キロ",
    						"endAt": 1673751600,
    						"broadcastDateLabel": "2022年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "吉田類の酒場放浪記",
    						"isAvailable": true,
    						"broadcasterName": "TBS",
    						"productionProviderName": "BS-TBS"
    					},
    					"startAt": 1672542000,
    					"endAt": 1673751600
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epuojow7wk",
    						"version": 6,
    						"title": "第13話「来年も一緒に遊びたい！」",
    						"endAt": 1673146800,
    						"broadcastDateLabel": "2022年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "宇崎ちゃんは遊びたい！ω",
    						"isAvailable": true,
    						"broadcasterName": "ABCテレビ",
    						"productionProviderName": "ABCテレビ"
    					},
    					"startAt": 1672542000,
    					"endAt": 1673146800
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epumy68snh",
    						"version": 7,
    						"title": "オズワルド伊藤×クセ強新婚さん 予選会をモニタリング！",
    						"endAt": 1675177140,
    						"broadcastDateLabel": "",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 3,
    						"seriesTitle": "新婚さんいらっしゃい！",
    						"isAvailable": true,
    						"broadcasterName": "ABCテレビ",
    						"productionProviderName": "ABCテレビ"
    					},
    					"startAt": 1672542000,
    					"endAt": 1675177140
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
    					"startAt": 1672542000,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep61578ne2",
    						"version": 6,
    						"title": "＃136「2023年大注目の若手落語家SP」",
    						"endAt": 1675220340,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "らくごのお時間",
    						"isAvailable": true,
    						"broadcasterName": "MBS毎日放送",
    						"productionProviderName": "MBS毎日放送"
    					},
    					"startAt": 1672542000,
    					"endAt": 1675220340
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep1qvg1152",
    						"version": 18,
    						"title": "年越しSP 2022→2023【後編】2023年最初のフェスSP",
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
    					"startAt": 1672542000,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep99flb3g0",
    						"version": 5,
    						"title": "アメリカ日本代表の兄に憧れプロサッカー選手を目指す娘へ",
    						"endAt": 1674352440,
    						"broadcastDateLabel": "2022年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "グッと！地球便",
    						"isAvailable": true,
    						"broadcasterName": "読売テレビ",
    						"productionProviderName": "読売テレビ"
    					},
    					"startAt": 1672538100,
    					"endAt": 1674352440
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epz6r38734",
    						"version": 14,
    						"title": "#123　峯岸みなみ×福田萌子×田中みな実",
    						"endAt": 1675177140,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "グータンヌーボ²",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1672534800,
    					"endAt": 1675177140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epz1u4xtg5",
    						"version": 7,
    						"title": "#96　水原希子×サーヤ×田中みな実",
    						"endAt": 1675177140,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "グータンヌーボ²",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1672534800,
    					"endAt": 1675177140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epww6xuml7",
    						"version": 17,
    						"title": "#119　與 真司郎×伊藤俊介×満島真之介",
    						"endAt": 1675177140,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "グータンヌーボ²",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1672534800,
    					"endAt": 1675177140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eptalasapv",
    						"version": 8,
    						"title": "#59　数原龍友×朝倉海×満島真之介",
    						"endAt": 1675177140,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "グータンヌーボ²",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1672534800,
    					"endAt": 1675177140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eppefpsdie",
    						"version": 9,
    						"title": "#143　今井翼×神尾楓珠×満島真之介",
    						"endAt": 1675177140,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "グータンヌーボ²",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1672534800,
    					"endAt": 1675177140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "eplkz65jna",
    						"version": 10,
    						"title": "#72　松丸亮吾×吉野北人×満島真之介",
    						"endAt": 1675177140,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "グータンヌーボ²",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1672534800,
    					"endAt": 1675177140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epkpeg9bim",
    						"version": 16,
    						"title": "#93　市川猿之助×濱家隆一×満島真之介",
    						"endAt": 1675177140,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "グータンヌーボ²",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1672534800,
    					"endAt": 1675177140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epce5dktij",
    						"version": 7,
    						"title": "#111　水原佑果×岩倉美里×西野七瀬",
    						"endAt": 1675177140,
    						"broadcastDateLabel": "2021年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "グータンヌーボ²",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1672534800,
    					"endAt": 1675177140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epc68gyrfw",
    						"version": 26,
    						"title": "#56　日高光啓×兼近大樹×満島真之介",
    						"endAt": 1675177140,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "グータンヌーボ²",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1672534800,
    					"endAt": 1675177140
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep56nf0yhp",
    						"version": 9,
    						"title": "#50　玄理×岡崎紗絵×長谷川京子",
    						"endAt": 1675177140,
    						"broadcastDateLabel": "2020年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "グータンヌーボ²",
    						"isAvailable": true,
    						"broadcasterName": "カンテレ",
    						"productionProviderName": "カンテレ"
    					},
    					"startAt": 1672534800,
    					"endAt": 1675177140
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
    						"id": "epti2msh9j",
    						"version": 5,
    						"title": "ナジャとミッツが大阪の喫茶店めぐり",
    						"endAt": 1673135999,
    						"broadcastDateLabel": "1月1日(日)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "片っ端から喫茶店シーズン⑤",
    						"isAvailable": true,
    						"broadcasterName": "テレビ大阪",
    						"productionProviderName": "テレビ大阪"
    					},
    					"startAt": 1672531200,
    					"endAt": 1673135999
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
    					"startAt": 1672523700,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "ep0td1x9yl",
    						"version": 7,
    						"title": "久保みねヒャダ明けましてこじらせナイト寿スペシャル",
    						"endAt": 1673794740,
    						"broadcastDateLabel": "12月31日(土)放送分",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "久保みねヒャダ こじらせナイト",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672516800,
    					"endAt": 1673794740
    				},
    				{
    					"type": "episode",
    					"content": {
    						"id": "epszeq6jp8",
    						"version": 7,
    						"title": "ネタパレ常連！実力派芸人SP！",
    						"endAt": 1673794740,
    						"broadcastDateLabel": "2022年放送",
    						"isNHKContent": false,
    						"isSubtitle": false,
    						"ribbonID": 0,
    						"seriesTitle": "ネタパレ",
    						"isAvailable": true,
    						"broadcasterName": "フジテレビ",
    						"productionProviderName": "フジテレビ"
    					},
    					"startAt": 1672510500,
    					"endAt": 1673794740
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
    				}
    			]
    		}
    	}
    }

</details>
