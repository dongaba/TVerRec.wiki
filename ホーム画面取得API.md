## 概要

https://tver.jp/ にアクセスした際に表示されるホームページのコンテンツを取得することが可能。  
基本的にホームページに表示されるコンテンツの全てが取得可能。

## メソッド

GET

## エンドポイント

`https://platform-api.tver.jp/service/api/v1/callHome`

※2026年時点でv1は空のresultを返すため、TVerRec(v3.4.9以降)は`https://platform-api.tver.jp/service/api/v2/callHome`を使用しています。以下の内容はv1時点のものです。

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
    $response = Invoke-RestMethod 'https://platform-api.tver.jp/service/api/v1/callHome?platform_uid=ab41d3b879c0464d82b50f08f4001bb5d51a&platform_token=n0ts0n8ybf0vlouyp3ld8q0mk67jgfzvt811tp0t' -Method 'GET' -Headers $headers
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
    		"components": [
    			{
    				"componentID": "",
    				"type": "billboard",
    				"label": "Billboard",
    				"contents": [
    					{
    						"type": "live",
    						"content": {
    							"id": "lefcl4isgh",
    							"version": 5,
    							"title": "駅伝日本一決定戦！大迫傑が8年ぶりに参戦！",
    							"startAt": 1672528500,
    							"endAt": 1672552800,
    							"liveType": 2,
    							"dvr": {
    								"isDVR": false,
    								"startAt": 0,
    								"endAt": 0
    							},
    							"isNHKContent": false,
    							"onairStartAt": 1672529400,
    							"onairEndAt": 1672552800,
    							"seriesTitle": "ニューイヤー駅伝2023",
    							"isDVRNow": false
    						}
    					},
    					{
    						"type": "live",
    						"content": {
    							"id": "leppb8ht2p",
    							"version": 2,
    							"title": "第99回箱根駅伝 往路",
    							"startAt": 1672610400,
    							"endAt": 1672635900,
    							"liveType": 2,
    							"dvr": {
    								"isDVR": false,
    								"startAt": 0,
    								"endAt": 0
    							},
    							"isNHKContent": false,
    							"onairStartAt": 1672613400,
    							"onairEndAt": 1672635900,
    							"seriesTitle": "第99回箱根駅伝",
    							"isDVRNow": false
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "hs-soccer",
    							"version": 6,
    							"title": "第101回全国高校サッカー選手権",
    							"allowOrder": [
    								{
    									"key": "recommend",
    									"name": "おすすめ"
    								},
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "crossing-year22",
    							"version": 5,
    							"title": "年またぎイッキ見特集",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "drama23-start01",
    							"version": 9,
    							"title": "【放送前にお気に入り登録を！】冬の新ドラマ特集",
    							"allowOrder": [
    								{
    									"key": "recommend",
    									"name": "おすすめ"
    								},
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "variety22-12",
    							"version": 2,
    							"title": "年末年始バラエティ特集",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "tv-crossing22",
    							"version": 9,
    							"title": "テレビ５系列横断！TVer独占祭り",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "classic-2212",
    							"version": 3,
    							"title": "【200作品超配信！】名作ドラマ特集",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "actor-2212",
    							"version": 2,
    							"title": "俳優特集",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srcou13y5t",
    							"version": 6,
    							"title": "グータンヌーボ²",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epnbd7te14",
    							"version": 8,
    							"title": "若林さんと春日さん、今年もトゥースなコンビ愛を見せつけてほしいんです。",
    							"endAt": 1672855080,
    							"broadcastDateLabel": "12月28日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "オードリーさん、ぜひ会ってほしい人がいるんです。",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "中京テレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epwo36i2wo",
    							"version": 11,
    							"title": "【MWL第5～1位】今年もっとも忘れられない名シーンNo.1の栄冠は誰の手に！？最後には感動のフィナーレが…！",
    							"endAt": 1673438340,
    							"broadcastDateLabel": "12月28日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ゴールデンラヴィット！",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epvvbnvowi",
    							"version": 6,
    							"title": "総勢26組によるあら-1グランプリ2022！",
    							"endAt": 1673528340,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "『あらびき団』 年末総決算！あら-1グランプリ2022",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epiv9bvnvm",
    							"version": 5,
    							"title": "【後編】ゴチのクビは最大3人!生放送で発表&最強コスプレ歌合戦4時間半SP",
    							"endAt": 1674122340,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ぐるぐるナインティナイン",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep2wodl6ms",
    							"version": 7,
    							"title": "「Part１」ロコディニッ社ビスブラさや香カベポ天ピ大集結",
    							"endAt": 1673600340,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "カーネクストpresentsオールザッツ漫才2022",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						}
    					}
    				],
    				"optional": {
    					"thv": {
    						"visible": false,
    						"refID": ""
    					}
    				}
    			},
    			{
    				"componentID": "",
    				"type": "banner",
    				"label": "",
    				"contents": [
    					{
    						"type": "banner",
    						"content": {
    							"id": "",
    							"version": 0,
    							"imageURL": "https://statics.tver.jp/images/content/thumbnail/banner/1671768216.jpg",
    							"targetURL": "https://tver.jp/specials/crossing-year22/all22-1226",
    							"aspectRatio": "1:6",
    							"externalBrowser": false
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "banner",
    				"label": "",
    				"contents": [
    					{
    						"type": "banner",
    						"content": {
    							"id": "",
    							"version": 0,
    							"imageURL": "https://statics.tver.jp/images/content/thumbnail/banner/1671170386.jpg",
    							"targetURL": "https://tver.jp/specials/variety22-12/nenmatsu-all1216",
    							"aspectRatio": "1:6",
    							"externalBrowser": false
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "今週開催！スポーツライブ特集",
    				"contents": [
    					{
    						"type": "live",
    						"content": {
    							"id": "lefcl4isgh",
    							"version": 5,
    							"title": "駅伝日本一決定戦！大迫傑が8年ぶりに参戦！",
    							"startAt": 1672528500,
    							"endAt": 1672552800,
    							"liveType": 2,
    							"dvr": {
    								"isDVR": false,
    								"startAt": 0,
    								"endAt": 0
    							},
    							"isNHKContent": false,
    							"onairStartAt": 1672529400,
    							"onairEndAt": 1672552800,
    							"seriesTitle": "ニューイヤー駅伝2023",
    							"isDVRNow": false
    						}
    					},
    					{
    						"type": "live",
    						"content": {
    							"id": "leppb8ht2p",
    							"version": 2,
    							"title": "第99回箱根駅伝 往路",
    							"startAt": 1672610400,
    							"endAt": 1672635900,
    							"liveType": 2,
    							"dvr": {
    								"isDVR": false,
    								"startAt": 0,
    								"endAt": 0
    							},
    							"isNHKContent": false,
    							"onairStartAt": 1672613400,
    							"onairEndAt": 1672635900,
    							"seriesTitle": "第99回箱根駅伝",
    							"isDVRNow": false
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "hs-soccer",
    							"version": 6,
    							"title": "第101回全国高校サッカー選手権",
    							"allowOrder": [
    								{
    									"key": "recommend",
    									"name": "おすすめ"
    								},
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "live",
    						"content": {
    							"id": "lesk4q5sbl",
    							"version": 2,
    							"title": "第99回箱根駅伝 復路",
    							"startAt": 1672696800,
    							"endAt": 1672723080,
    							"liveType": 2,
    							"dvr": {
    								"isDVR": false,
    								"startAt": 0,
    								"endAt": 0
    							},
    							"isNHKContent": false,
    							"onairStartAt": 1672699800,
    							"onairEndAt": 1672723080,
    							"seriesTitle": "第99回箱根駅伝",
    							"isDVRNow": false
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "resume",
    				"label": "続きから再生",
    				"contents": []
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "1月スタートの新ドラマ【予告】",
    				"contents": [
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
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "win23-mon01",
    							"version": 8,
    							"title": "月曜日の新ドラマまとめ",
    							"label": "月",
    							"specialMainID": "drama23-start01",
    							"specialMainTitle": "【放送前にお気に入り登録を！】冬の新ドラマ特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "win23-tue01",
    							"version": 6,
    							"title": "火曜日の新ドラマまとめ",
    							"label": "火",
    							"specialMainID": "drama23-start01",
    							"specialMainTitle": "【放送前にお気に入り登録を！】冬の新ドラマ特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "win23-wed01",
    							"version": 9,
    							"title": "水曜日の新ドラマまとめ",
    							"label": "水",
    							"specialMainID": "drama23-start01",
    							"specialMainTitle": "【放送前にお気に入り登録を！】冬の新ドラマ特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "win23-thu01",
    							"version": 8,
    							"title": "木曜日の新ドラマまとめ",
    							"label": "木",
    							"specialMainID": "drama23-start01",
    							"specialMainTitle": "【放送前にお気に入り登録を！】冬の新ドラマ特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "win23-fri01",
    							"version": 7,
    							"title": "金曜日の新ドラマまとめ",
    							"label": "金",
    							"specialMainID": "drama23-start01",
    							"specialMainTitle": "【放送前にお気に入り登録を！】冬の新ドラマ特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "win23-sat01",
    							"version": 7,
    							"title": "土曜日の新ドラマまとめ",
    							"label": "土",
    							"specialMainID": "drama23-start01",
    							"specialMainTitle": "【放送前にお気に入り登録を！】冬の新ドラマ特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "win23-sun01",
    							"version": 5,
    							"title": "日曜日の新ドラマまとめ",
    							"label": "日",
    							"specialMainID": "drama23-start01",
    							"specialMainTitle": "【放送前にお気に入り登録を！】冬の新ドラマ特集"
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "年末年始はTVer【ドラマ】",
    				"contents": [
    					{
    						"type": "series",
    						"content": {
    							"id": "sr0h71ve5l",
    							"version": 4,
    							"title": "最愛",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srupy1oaxt",
    							"version": 5,
    							"title": "ハコヅメ～たたかう！交番女子～",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srwgy8sfz2",
    							"version": 21,
    							"title": "マイファミリー",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srys5l18tx",
    							"version": 9,
    							"title": "恋はつづくよどこまでも",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sr5y4v4uzr",
    							"version": 11,
    							"title": "未来への10カウント",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srvpji90hi",
    							"version": 4,
    							"title": "BG～身辺警護人～",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srwttibvhk",
    							"version": 5,
    							"title": "TOKYO MER～走る緊急救命室～",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srfh0779aa",
    							"version": 5,
    							"title": "勇者ヨシヒコと悪霊の鍵",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sryixr0lqf",
    							"version": 14,
    							"title": "DOCTORS 最強の名医",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srb204z91w",
    							"version": 5,
    							"title": "イチケイのカラス",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srvc0qjvtp",
    							"version": 11,
    							"title": "おっさんずラブ",
    							"isNHKContent": false
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "年末年始はTVer【バラエティ】",
    				"contents": [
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
    						}
    					},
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
    						}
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
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epiv9bvnvm",
    							"version": 5,
    							"title": "【後編】ゴチのクビは最大3人!生放送で発表&最強コスプレ歌合戦4時間半SP",
    							"endAt": 1674122340,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ぐるぐるナインティナイン",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epxwyci0vv",
    							"version": 6,
    							"title": "【感謝祭2022①】澤部探偵・橋本探偵・石田探偵の年間ベスト",
    							"endAt": 1673708340,
    							"broadcastDateLabel": "12月31日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "探偵！ナイトスクープ",
    							"isAvailable": true,
    							"broadcasterName": "ABCテレビ",
    							"productionProviderName": "ABCテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep2wodl6ms",
    							"version": 7,
    							"title": "「Part１」ロコディニッ社ビスブラさや香カベポ天ピ大集結",
    							"endAt": 1673600340,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "カーネクストpresentsオールザッツ漫才2022",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epvvbnvowi",
    							"version": 6,
    							"title": "総勢26組によるあら-1グランプリ2022！",
    							"endAt": 1673528340,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "『あらびき団』 年末総決算！あら-1グランプリ2022",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epr4zs423i",
    							"version": 11,
    							"title": "【MWL第10～6位】ラヴィット！ファミリー総勢50名全員集合！さらに、OPアクトでサンボマスターが生演奏！",
    							"endAt": 1673438340,
    							"broadcastDateLabel": "12月28日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ゴールデンラヴィット！",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epnbd7te14",
    							"version": 8,
    							"title": "若林さんと春日さん、今年もトゥースなコンビ愛を見せつけてほしいんです。",
    							"endAt": 1672855080,
    							"broadcastDateLabel": "12月28日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "オードリーさん、ぜひ会ってほしい人がいるんです。",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "中京テレビ"
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srui7g7qt9",
    							"version": 10,
    							"title": "SASUKE2022",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epvnjcreqa",
    							"version": 11,
    							"title": "毒舌漫才師ウエストランド　新王者の正体とは？",
    							"endAt": 1673362740,
    							"broadcastDateLabel": "12月26日(月)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "Ｍ-1グランプリ2022 アナザーストーリー ～漫才新時代 魂の叫び～",
    							"isAvailable": true,
    							"broadcasterName": "ABCテレビ",
    							"productionProviderName": "ABCテレビ"
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "episodeRanking",
    				"label": "ドラマランキング",
    				"contents": [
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
    						"rank": 1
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
    						"rank": 4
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
    						"rank": 5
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
    						"rank": 6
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
    						"rank": 7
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
    						"rank": 8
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
    						"rank": 9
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
    						"rank": 10
    					}
    				],
    				"optional": {
    					"id": "drama",
    					"version": 1,
    					"title": "ドラマ"
    				}
    			},
    			{
    				"componentID": "",
    				"type": "episodeRanking",
    				"label": "バラエティランキング",
    				"contents": [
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
    						"rank": 1
    					},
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
    						"rank": 2
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epiv9bvnvm",
    							"version": 5,
    							"title": "【後編】ゴチのクビは最大3人!生放送で発表&最強コスプレ歌合戦4時間半SP",
    							"endAt": 1674122340,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ぐるぐるナインティナイン",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"rank": 3
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epvvbnvowi",
    							"version": 6,
    							"title": "総勢26組によるあら-1グランプリ2022！",
    							"endAt": 1673528340,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "『あらびき団』 年末総決算！あら-1グランプリ2022",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						},
    						"rank": 4
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep7fo8omuj",
    							"version": 7,
    							"title": "年末恒例!街行く人の手帳の中身を調査してみた件",
    							"endAt": 1672574340,
    							"broadcastDateLabel": "12月26日(月)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "月曜から夜ふかし",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"rank": 5
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epr4zs423i",
    							"version": 11,
    							"title": "【MWL第10～6位】ラヴィット！ファミリー総勢50名全員集合！さらに、OPアクトでサンボマスターが生演奏！",
    							"endAt": 1673438340,
    							"broadcastDateLabel": "12月28日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ゴールデンラヴィット！",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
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
    							"id": "ep7ckvru89",
    							"version": 6,
    							"title": "クリスマス3時間スペシャル(1)",
    							"endAt": 1673175420,
    							"broadcastDateLabel": "12月25日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "世界の果てまでイッテQ！",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"rank": 8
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
    						"rank": 9
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epflqhpoeg",
    							"version": 7,
    							"title": "クリスマス特別編▽キンプるヤンキース(秘)最強の刺客",
    							"endAt": 1672583340,
    							"broadcastDateLabel": "12月24日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "King & Princeる。",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"rank": 10
    					}
    				],
    				"optional": {
    					"id": "variety",
    					"version": 1,
    					"title": "バラエティ"
    				}
    			},
    			{
    				"componentID": "",
    				"type": "episodeRanking",
    				"label": "アニメランキング",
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
    						"rank": 3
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
    						"rank": 4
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
    						"rank": 5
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
    				],
    				"optional": {
    					"id": "anime",
    					"version": 1,
    					"title": "アニメ"
    				}
    			},
    			{
    				"componentID": "",
    				"type": "specialContent",
    				"label": "5系列横断！TVer独占祭り",
    				"contents": [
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
    						"isLater": false,
    						"favoriteCount": 16840,
    						"endAt": 1675177140
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epfykitod5",
    							"version": 7,
    							"title": "後藤夫妻（秘）相性！過去の過ちへの葛藤を激白！",
    							"endAt": 1675177140,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "突然ですが占ってもいいですか？",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"isLater": false,
    						"favoriteCount": 780642,
    						"endAt": 1675177140
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep5ne73ibg",
    							"version": 9,
    							"title": "【TVer限定】忘＆新年会でともこ爆弾発言!?激うまパーティ料理で大盛り上がり！",
    							"endAt": 1675151999,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "やすとものどこいこ！？",
    							"isAvailable": true,
    							"broadcasterName": "テレビ大阪",
    							"productionProviderName": "テレビ大阪"
    						},
    						"isLater": false,
    						"favoriteCount": 272036,
    						"endAt": 1675151999
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epyoe43er8",
    							"version": 10,
    							"title": "ＭＣが選ぶ！うさかめハガキＳＰ《前編》",
    							"endAt": 1675133940,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "草彅やすともの うさぎとかめ",
    							"isAvailable": true,
    							"broadcasterName": "読売テレビ",
    							"productionProviderName": "読売テレビ"
    						},
    						"isLater": false,
    						"favoriteCount": 103523,
    						"endAt": 1675133940
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epangmyw5f",
    							"version": 6,
    							"title": "博多華丸・大吉×千鳥×かまいたちのスペシャルトーク",
    							"endAt": 1673352000,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "火曜は全力！華大さんと千鳥くん",
    							"isAvailable": true,
    							"broadcasterName": "カンテレ",
    							"productionProviderName": "カンテレ"
    						},
    						"isLater": false,
    						"favoriteCount": 782359,
    						"endAt": 1673352000
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eplhf15mpg",
    							"version": 12,
    							"title": "お正月に食べたい！北海道お取り寄せ鍋",
    							"endAt": 1675177140,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "バナナマンのせっかくグルメ!!",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						},
    						"isLater": false,
    						"favoriteCount": 211301,
    						"endAt": 1675177140
    					}
    				],
    				"optional": {
    					"specialContent": {
    						"type": "special",
    						"content": {
    							"id": "5series-osusume",
    							"version": 20,
    							"title": "テレビ５系列横断！TVer独占祭り（超オススメ！）",
    							"label": "超オススメ！",
    							"specialMainID": "tv-crossing22",
    							"specialMainTitle": "テレビ５系列横断！TVer独占祭り"
    						}
    					}
    				}
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "俳優特集",
    				"contents": [
    					{
    						"type": "special",
    						"content": {
    							"id": "uchida-1209",
    							"version": 1,
    							"title": "俳優特集（内田理央）",
    							"label": "内田理央",
    							"specialMainID": "actor-2212",
    							"specialMainTitle": "俳優特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "nanao-1209",
    							"version": 1,
    							"title": "俳優特集（菜々緒）",
    							"label": "菜々緒",
    							"specialMainID": "actor-2212",
    							"specialMainTitle": "俳優特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "tsumabuki-1209",
    							"version": 1,
    							"title": "俳優特集（妻夫木聡）",
    							"label": "妻夫木聡",
    							"specialMainID": "actor-2212",
    							"specialMainTitle": "俳優特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "kadowaki-1210",
    							"version": 3,
    							"title": "俳優特集（門脇麦）",
    							"label": "門脇麦",
    							"specialMainID": "actor-2212",
    							"specialMainTitle": "俳優特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "sato-1209",
    							"version": 2,
    							"title": "俳優特集（佐藤健）",
    							"label": "佐藤健",
    							"specialMainID": "actor-2212",
    							"specialMainTitle": "俳優特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "kusanagi-1209",
    							"version": 2,
    							"title": "俳優特集（草彅剛）",
    							"label": "草彅剛",
    							"specialMainID": "actor-2212",
    							"specialMainTitle": "俳優特集"
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "年末年始アニメ特集",
    				"contents": [
    					{
    						"type": "series",
    						"content": {
    							"id": "sr52ujhk7y",
    							"version": 6,
    							"title": "阿波連さんははかれない",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srtsxzl3si",
    							"version": 7,
    							"title": "ドラえもん",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sre3kha5am",
    							"version": 9,
    							"title": "うちの師匠はしっぽがない",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srm4h6i6qm",
    							"version": 6,
    							"title": "悪役令嬢なのでラスボスを飼ってみました",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sr1n23gx6k",
    							"version": 3,
    							"title": "東京リベンジャーズ",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srma4iynf0",
    							"version": 8,
    							"title": "パリピ孔明",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sr94zxmltx",
    							"version": 3,
    							"title": "俺だけ入れる隠しダンジョン",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srolsnect2",
    							"version": 5,
    							"title": "惑星のさみだれ",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sr1cp72kaa",
    							"version": 4,
    							"title": "CUE!",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sr75mnkz4a",
    							"version": 5,
    							"title": "最遊記RELOAD -ZEROIN-",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srnvcardlr",
    							"version": 3,
    							"title": "輪るピングドラム",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srj0ww8jih",
    							"version": 4,
    							"title": "荒ぶる季節の乙女どもよ。",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srxaarjrj8",
    							"version": 5,
    							"title": "虫かぶり姫",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srk15r3hni",
    							"version": 3,
    							"title": "DEATH NOTE",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srn4jvlqyj",
    							"version": 2,
    							"title": "ONE OUTS",
    							"isNHKContent": false
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "箱根駅伝",
    				"contents": [
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep3f6ucp0m",
    							"version": 10,
    							"title": "第99回箱根駅伝まで1週間あまり。美しくも過酷なレースに挑む選手・監督・裏方・兄弟…。「絆」をキーワードに、新春の箱根路に向かう人々を描くドキュメンタリー。",
    							"endAt": 1672585140,
    							"broadcastDateLabel": "12月25日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "箱根駅伝 絆の物語",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep7nep6rpp",
    							"version": 6,
    							"title": "第98回箱根駅伝 全体ダイジェスト",
    							"endAt": 1673708340,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 2,
    							"seriesTitle": "第98回箱根駅伝",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epner7d64y",
    							"version": 6,
    							"title": "第98回箱根駅伝 復路ダイジェスト",
    							"endAt": 1673708340,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 2,
    							"seriesTitle": "第98回箱根駅伝",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epxtcks5fe",
    							"version": 6,
    							"title": "第98回箱根駅伝 往路ダイジェスト",
    							"endAt": 1673708340,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 2,
    							"seriesTitle": "第98回箱根駅伝",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep05kq5bqk",
    							"version": 6,
    							"title": "第99回箱根駅伝 予選会 前半ダイジェスト",
    							"endAt": 1673708340,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 2,
    							"seriesTitle": "第99回箱根駅伝 予選会",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epgmnx800r",
    							"version": 6,
    							"title": "第99回箱根駅伝 予選会 後半ダイジェスト",
    							"endAt": 1673708340,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 2,
    							"seriesTitle": "第99回箱根駅伝 予選会",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epc0kmknkk",
    							"version": 6,
    							"title": "第99回箱根駅伝 予選会 結果発表ダイジェスト",
    							"endAt": 1673708340,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 2,
    							"seriesTitle": "第99回箱根駅伝 予選会",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "live",
    						"content": {
    							"id": "leppb8ht2p",
    							"version": 2,
    							"title": "第99回箱根駅伝 往路",
    							"startAt": 1672610400,
    							"endAt": 1672635900,
    							"liveType": 2,
    							"dvr": {
    								"isDVR": false,
    								"startAt": 0,
    								"endAt": 0
    							},
    							"isNHKContent": false,
    							"onairStartAt": 1672613400,
    							"onairEndAt": 1672635900,
    							"seriesTitle": "第99回箱根駅伝",
    							"isDVRNow": false
    						}
    					},
    					{
    						"type": "live",
    						"content": {
    							"id": "lesk4q5sbl",
    							"version": 2,
    							"title": "第99回箱根駅伝 復路",
    							"startAt": 1672696800,
    							"endAt": 1672723080,
    							"liveType": 2,
    							"dvr": {
    								"isDVR": false,
    								"startAt": 0,
    								"endAt": 0
    							},
    							"isNHKContent": false,
    							"onairStartAt": 1672699800,
    							"onairEndAt": 1672723080,
    							"seriesTitle": "第99回箱根駅伝",
    							"isDVRNow": false
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "編集部おすすめ番組",
    				"contents": [
    					{
    						"type": "episode",
    						"content": {
    							"id": "epc17q06rz",
    							"version": 12,
    							"title": "すぐに読みたい！超豪華漫画家が激選した本当にすごいと思う漫画！",
    							"endAt": 1673621940,
    							"broadcastDateLabel": "12月30日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "人気漫画家が選ぶ！本当にすごい漫画はコレだ！ 2022冬",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ept89513zd",
    							"version": 6,
    							"title": "GENE数原と村重が親密浅草デート！",
    							"endAt": 1673708340,
    							"broadcastDateLabel": "12月30日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "SNSをかいくぐれ",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eprp4sn6ac",
    							"version": 5,
    							"title": "年貢芸人４夜に渡り殿大暴れ▼仰天転身芸人が乱舞＆若手芸人が奇天烈芸を連発",
    							"endAt": 1675436340,
    							"broadcastDateLabel": "12月30日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "年貢芸人",
    							"isAvailable": true,
    							"broadcasterName": "読売テレビ",
    							"productionProviderName": "読売テレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epptzazss8",
    							"version": 6,
    							"title": "芸能界の嘘つき王が今夜決定！即興で１００人を欺け",
    							"endAt": 1673538780,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "嘘。-欺きファイトクラブ-",
    							"isAvailable": true,
    							"broadcasterName": "読売テレビ",
    							"productionProviderName": "読売テレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epelwm79ni",
    							"version": 7,
    							"title": "1000回ボケろ!過酷なバス旅に悪戦苦闘",
    							"endAt": 1672757880,
    							"broadcastDateLabel": "12月27日(火)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "見取り図×ニューヨークのなりたいテレビ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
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
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep9w7vjzbp",
    							"version": 7,
    							"title": "新時代の大スクープにきつねダンスしてブラボー！手のひら返しSP",
    							"endAt": 1672930740,
    							"broadcastDateLabel": "12月28日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "八方・今田のよしもと楽屋ニュース2022",
    							"isAvailable": true,
    							"broadcasterName": "ABCテレビ",
    							"productionProviderName": "ABCテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep0chsxwro",
    							"version": 12,
    							"title": "2大100均ショップ常連が選ぶ最強アイテムBEST10！2時間SP",
    							"endAt": 1673949600,
    							"broadcastDateLabel": "12月27日(火)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "家事ヤロウ!!!",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						}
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
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep7ckvru89",
    							"version": 6,
    							"title": "クリスマス3時間スペシャル(1)",
    							"endAt": 1673175420,
    							"broadcastDateLabel": "12月25日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "世界の果てまでイッテQ！",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epx7h6pzcs",
    							"version": 18,
    							"title": " ",
    							"endAt": 1673276340,
    							"broadcastDateLabel": "12月26日(月)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "＋90000アラウンド",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ept0kig7o4",
    							"version": 10,
    							"title": "クリスマス３時間スペシャル！聖なる夜に50年以上連れ添う夫婦の愛のストーリー",
    							"endAt": 1673244000,
    							"broadcastDateLabel": "12月25日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ポツンと一軒家",
    							"isAvailable": true,
    							"broadcasterName": "ABCテレビ",
    							"productionProviderName": "ABCテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epw4uadgzx",
    							"version": 3,
    							"title": "やりすぎ都市伝説 2022冬",
    							"endAt": 1674226799,
    							"broadcastDateLabel": "12月23日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ウソかホントかわからない やりすぎ都市伝説",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "テレビ東京"
    						}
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
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "ender",
    				"label": "まもなく配信終了",
    				"contents": [
    					{
    						"type": "episode",
    						"content": {
    							"id": "epck5wq4f9",
    							"version": 5,
    							"title": "“最果ての終点”長期取材だから出会えた絶景&人&美味",
    							"endAt": 1672549140,
    							"broadcastDateLabel": "12月25日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "1日1便 乗ってきました",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"startAt": 1671951600,
    						"endAt": 1672549140
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epriilh2gy",
    							"version": 5,
    							"title": "モランボンvs超一流和食料理人",
    							"endAt": 1672559940,
    							"broadcastDateLabel": "12月17日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ジョブチューン ～アノ職業のヒミツぶっちゃけます!",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						},
    						"startAt": 1671278400,
    						"endAt": 1672559940
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epupy7y3xs",
    							"version": 5,
    							"title": "鍋つゆアレンジバトル第2弾",
    							"endAt": 1672559940,
    							"broadcastDateLabel": "12月17日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ジョブチューン ～アノ職業のヒミツぶっちゃけます!",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						},
    						"startAt": 1671278400,
    						"endAt": 1672559940
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep1c20khl0",
    							"version": 5,
    							"title": "第38話　間諜(かんちょう)網殲滅",
    							"endAt": 1672563540,
    							"broadcastDateLabel": "12月19日(月)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "楚喬伝（そきょうでん）～いばらに咲く花～",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "BS12 トゥエルビ"
    						},
    						"startAt": 1671440400,
    						"endAt": 1672563540
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep5znccg3v",
    							"version": 7,
    							"title": "漆黒の日本海で奇跡のカニを…城島から後輩たちへ重大発表が",
    							"endAt": 1672563540,
    							"broadcastDateLabel": "12月4日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ザ！鉄腕！DASH!!",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"startAt": 1670151480,
    						"endAt": 1672563540
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epx6gh2k4x",
    							"version": 5,
    							"title": "第37話　それぞれの思惑",
    							"endAt": 1672563540,
    							"broadcastDateLabel": "12月19日(月)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "楚喬伝（そきょうでん）～いばらに咲く花～",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "BS12 トゥエルビ"
    						},
    						"startAt": 1671440400,
    						"endAt": 1672563540
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ephlg23x9z",
    							"version": 2,
    							"title": "第9話 福島県郡山市舞木町 ドライブインの焼肉定食",
    							"endAt": 1672566899,
    							"broadcastDateLabel": "12月25日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "孤独のグルメ Season9",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "ＢＳテレ東"
    						},
    						"startAt": 1671962100,
    						"endAt": 1672566899
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epm78e06o3",
    							"version": 6,
    							"title": "八村倫太郎が食リポで今年イチのハプニング！？",
    							"endAt": 1672570800,
    							"broadcastDateLabel": "12月25日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "アッコにおまかせ！",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						},
    						"startAt": 1671966000,
    						"endAt": 1672570800
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep7fo8omuj",
    							"version": 7,
    							"title": "年末恒例!街行く人の手帳の中身を調査してみた件",
    							"endAt": 1672574340,
    							"broadcastDateLabel": "12月26日(月)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "月曜から夜ふかし",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"startAt": 1672063200,
    						"endAt": 1672574340
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ephber6kqe",
    							"version": 21,
    							"title": "第10話「黒いコートの女」",
    							"endAt": 1672574400,
    							"broadcastDateLabel": "12月21日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": true,
    							"ribbonID": 0,
    							"seriesTitle": "相棒 season21",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						},
    						"startAt": 1671627540,
    						"endAt": 1672574400
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eppcein68j",
    							"version": 5,
    							"title": "第29話　ととのいゲスト：大原優乃",
    							"endAt": 1672577580,
    							"broadcastDateLabel": "12月15日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "サバンナ高橋の、サウナの神さま",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "TOKYO MX"
    						},
    						"startAt": 1671108840,
    						"endAt": 1672577580
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eps36014vz",
    							"version": 6,
    							"title": "第28話　ととのいゲスト：森咲智美",
    							"endAt": 1672577580,
    							"broadcastDateLabel": "12月1日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "サバンナ高橋の、サウナの神さま",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "TOKYO MX"
    						},
    						"startAt": 1669899240,
    						"endAt": 1672577580
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep6wvrg54s",
    							"version": 6,
    							"title": "#8",
    							"endAt": 1672578000,
    							"broadcastDateLabel": "12月25日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ウオメシ～おいSea！食卓～",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "福島中央テレビ"
    						},
    						"startAt": 1671973200,
    						"endAt": 1672578000
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epkkbqcnc2",
    							"version": 7,
    							"title": "エクアドルの本場のバナナに…塚本高史が出会った（#320）",
    							"endAt": 1672578000,
    							"broadcastDateLabel": "2002年放送",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "【期間限定】世界ウルルン滞在記",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"startAt": 1671368400,
    						"endAt": 1672578000
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep7cs9gk5u",
    							"version": 19,
    							"title": "#01　雲上の晴れ間",
    							"endAt": 1672579740,
    							"broadcastDateLabel": "11月20日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": true,
    							"ribbonID": 0,
    							"seriesTitle": "invert 城塚翡翠 倒叙集",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						},
    						"startAt": 1668954300,
    						"endAt": 1672579740
    					}
    				],
    				"optional": {
    					"id": "all",
    					"version": 1,
    					"title": "すべて"
    				}
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "ピックアップニュース",
    				"contents": [
    					{
    						"type": "episode",
    						"content": {
    							"id": "epxvbnb0oe",
    							"version": 6,
    							"title": "【カバディ日本代表】『選手収入はゼロ』それでもカバディに人生捧げる選手　食費も節約し活動資金に…マイナー競技を続けるアスリートのリアル",
    							"endAt": 1703836800,
    							"broadcastDateLabel": "11月25日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "MBSニュース特集",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						}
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
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep6elugzp9",
    							"version": 6,
    							"title": "ママが悩み相談できる『産後ケア事業』利用者同士の交流なども…しかし「知らない人が本当に多い」",
    							"endAt": 1703664000,
    							"broadcastDateLabel": "11月24日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "MBSニュース特集",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epyvrdckm0",
    							"version": 5,
    							"title": "【解説】今年は“短い”年末年始の休み 多数派は「自宅で過ごす」？",
    							"endAt": 2556111540,
    							"broadcastDateLabel": "12月13日(火)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "日テレNEWSセレクト",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep8nzk7tms",
    							"version": 3,
    							"title": "こども家庭庁ってなに？",
    							"endAt": 1673276399,
    							"broadcastDateLabel": "12月26日(月)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "秒でＮＥＷＳ１８０",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "テレビ東京"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epcn3i91h4",
    							"version": 5,
    							"title": "【解説】最初の“発症者”から3年 コロナ禍での変化",
    							"endAt": 2556111540,
    							"broadcastDateLabel": "12月8日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "日テレNEWSセレクト",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ephmuh3noz",
    							"version": 8,
    							"title": "蕎麦＆餅も激安！年末の業務スーパーで必ず買うものは？",
    							"endAt": 1674485940,
    							"broadcastDateLabel": "12月22日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "【しらべてみたら】Live News イット！特集",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epj1hbx706",
    							"version": 6,
    							"title": "【解説】法人税\"増税\"で「賃上げ」「雇用」にブレーキ？ 防衛費\"増額\"",
    							"endAt": 2556111540,
    							"broadcastDateLabel": "12月12日(月)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "日テレNEWSセレクト",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epkxma040m",
    							"version": 16,
    							"title": "お正月の食材もコストコで爆買い！最高金額はいくら？",
    							"endAt": 1674399540,
    							"broadcastDateLabel": "12月20日(火)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "【しらべてみたら】Live News イット！特集",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep0u8c7eky",
    							"version": 6,
    							"title": "91歳で介護する側に立つ『現役介護職員』…70年の経験から学ぶ「働く意義」“生涯自分らしく生き抜きたい”",
    							"endAt": 1703232000,
    							"broadcastDateLabel": "11月23日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "MBSニュース特集",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epqatz3slp",
    							"version": 9,
    							"title": "【解説】今年のシニアトレンド「推し活で若返り」…107歳もJリーグ応援！試合翌日は「血圧安定」",
    							"endAt": 2556111540,
    							"broadcastDateLabel": "12月7日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "日テレNEWSセレクト",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep8d6rmw0t",
    							"version": 6,
    							"title": "【解説】ジェネリック医薬品“供給不足”2年以上…いつまで続く？ その背景は",
    							"endAt": 2556111540,
    							"broadcastDateLabel": "12月6日(火)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "日テレNEWSセレクト",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epdn80m9cb",
    							"version": 23,
    							"title": "日本大使公邸占拠事件 テロリストとの攻防127日",
    							"endAt": 1674313140,
    							"broadcastDateLabel": "12月19日(月)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "【しらべてみたら】Live News イット！特集",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep1welcqxj",
    							"version": 6,
    							"title": "【政治解説】なぜ？岸田内閣 支持率3ポイント増 “下げ止まり”の理由は？ 世論調査",
    							"endAt": 2556111540,
    							"broadcastDateLabel": "12月4日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "日テレNEWSセレクト",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epxwnhsf4h",
    							"version": 25,
    							"title": "ラーメンに初挑戦！外国人が食べてみたい“日本の味”",
    							"endAt": 1674140340,
    							"broadcastDateLabel": "12月15日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "【しらべてみたら】Live News イット！特集",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "special",
    				"label": "年末年始公開中の特集",
    				"contents": [
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "classic-2212",
    							"version": 3,
    							"title": "【200作品超配信！】名作ドラマ特集",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "crossing-year22",
    							"version": 5,
    							"title": "年またぎイッキ見特集",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "drama23-start01",
    							"version": 9,
    							"title": "【放送前にお気に入り登録を！】冬の新ドラマ特集",
    							"allowOrder": [
    								{
    									"key": "recommend",
    									"name": "おすすめ"
    								},
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "movie-lageri",
    							"version": 3,
    							"title": "映画「ラーゲリより愛を込めて」公開記念特集",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "actor-2212",
    							"version": 2,
    							"title": "俳優特集",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "movie-ichikei",
    							"version": 2,
    							"title": "映画『イチケイのカラス』公開記念特集",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "tv-crossing22",
    							"version": 9,
    							"title": "テレビ５系列横断！TVer独占祭り",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "live",
    							"version": 4,
    							"title": "年末年始ライブ特集",
    							"allowOrder": [
    								{
    									"key": "recommend",
    									"name": "おすすめ"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "sauna22",
    							"version": 2,
    							"title": "TVerサウナアワード受賞番組",
    							"allowOrder": [
    								{
    									"key": "recommend",
    									"name": "おすすめ"
    								},
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "anime-2212",
    							"version": 2,
    							"title": "アニメ特集",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "variety22-12",
    							"version": 2,
    							"title": "年末年始バラエティ特集",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "hs-soccer",
    							"version": 6,
    							"title": "第101回全国高校サッカー選手権",
    							"allowOrder": [
    								{
    									"key": "recommend",
    									"name": "おすすめ"
    								},
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "past-popular",
    							"version": 21,
    							"title": "過去人気番組特集",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "topics",
    				"label": "トピックス",
    				"contents": [
    					{
    						"type": "topic",
    						"content": {
    							"id": "toqq2tfvpk",
    							"version": 77,
    							"title": "『水ダウ』バラエティ番組でTVer史上最速200万再生！クロちゃん「モンスターラブ」最終回が5日で達成",
    							"createdAt": 1672048831,
    							"content": {
    								"type": "series",
    								"content": {
    									"id": "srf5mcrw4o",
    									"version": 10,
    									"title": "水曜日のダウンタウン",
    									"isNHKContent": false
    								}
    							},
    							"targetURL": "https://plus.tver.jp/news/130559/detail/"
    						}
    					},
    					{
    						"type": "topic",
    						"content": {
    							"id": "tok85jg6bc",
    							"version": 66,
    							"title": "いつまでもみんなが笑顔で牛丼を食べられますように…『エルピス』が視聴者に与えてくれた“希望”の効能",
    							"createdAt": 1672120835,
    							"content": {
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
    								}
    							},
    							"targetURL": "https://plus.tver.jp/news/130609/detail/"
    						}
    					},
    					{
    						"type": "topic",
    						"content": {
    							"id": "to8t5ci8ho",
    							"version": 145,
    							"title": "『silent』は恋愛だけじゃない、大きな愛の物語だった",
    							"createdAt": 1671768037,
    							"content": {
    								"type": "series",
    								"content": {
    									"id": "sr1dvhg7rz",
    									"version": 24,
    									"title": "silent",
    									"isNHKContent": false
    								}
    							},
    							"targetURL": "https://plus.tver.jp/news/130342/detail/"
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "banner",
    				"label": "",
    				"contents": [
    					{
    						"type": "banner",
    						"content": {
    							"id": "",
    							"version": 0,
    							"imageURL": "https://statics.tver.jp/images/content/thumbnail/banner/1671508147.jpg",
    							"targetURL": "https://tver.jp/specials/drama23-start01/win23-all01",
    							"aspectRatio": "1:6",
    							"externalBrowser": false
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "banner",
    				"label": "",
    				"contents": [
    					{
    						"type": "banner",
    						"content": {
    							"id": "",
    							"version": 0,
    							"imageURL": "https://statics.tver.jp/images/content/thumbnail/banner/1671503457.jpg",
    							"targetURL": "https://tver.jp/_s/campaign/2223year/index.html",
    							"aspectRatio": "1:6",
    							"externalBrowser": true
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "banner",
    				"label": "",
    				"contents": [
    					{
    						"type": "banner",
    						"content": {
    							"id": "",
    							"version": 0,
    							"imageURL": "https://statics.tver.jp/images/content/thumbnail/banner/1671681555.jpg",
    							"targetURL": "https://tver.jp/episodes/eponjyulzi",
    							"aspectRatio": "1:6",
    							"externalBrowser": false
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "newer",
    				"label": "新着",
    				"contents": [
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
    							"version": 14,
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
    					}
    				],
    				"optional": {
    					"id": "all",
    					"version": 1,
    					"title": "すべて"
    				}
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "【期間限定】名作ドラマ配信中",
    				"contents": [
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "classic-2212",
    							"version": 3,
    							"title": "【200作品超配信！】名作ドラマ特集",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "love22-12",
    							"version": 3,
    							"title": "【ジャンル毎】恋愛",
    							"label": "恋愛",
    							"specialMainID": "classic-2212",
    							"specialMainTitle": "【200作品超配信！】名作ドラマ特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "youth22-12",
    							"version": 2,
    							"title": "【ジャンル毎】青春",
    							"label": "青春",
    							"specialMainID": "classic-2212",
    							"specialMainTitle": "【200作品超配信！】名作ドラマ特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "mystery22-12",
    							"version": 3,
    							"title": "【ジャンル毎】ミステリ・サスペンス",
    							"label": "ミステリ・サスペンス",
    							"specialMainID": "classic-2212",
    							"specialMainTitle": "【200作品超配信！】名作ドラマ特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "comedy22-12",
    							"version": 3,
    							"title": "【ジャンル毎】コメディ",
    							"label": "コメディ",
    							"specialMainID": "classic-2212",
    							"specialMainTitle": "【200作品超配信！】名作ドラマ特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "human22-12",
    							"version": 4,
    							"title": "【ジャンル毎】ヒューマン",
    							"label": "ヒューマン",
    							"specialMainID": "classic-2212",
    							"specialMainTitle": "【200作品超配信！】名作ドラマ特集"
    						}
    					},
    					{
    						"type": "special",
    						"content": {
    							"id": "medical22-12",
    							"version": 2,
    							"title": "【ジャンル毎】医療",
    							"label": "医療",
    							"specialMainID": "classic-2212",
    							"specialMainTitle": "【200作品超配信！】名作ドラマ特集"
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "名作ドラマ【編集部オススメ】",
    				"contents": [
    					{
    						"type": "series",
    						"content": {
    							"id": "srz78zdgrd",
    							"version": 7,
    							"title": "夜行観覧車",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sriizryu2p",
    							"version": 2,
    							"title": "パーフェクトクライム",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sr44y7mm5e",
    							"version": 5,
    							"title": "ゆとりですがなにか",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srvc0qjvtp",
    							"version": 11,
    							"title": "おっさんずラブ",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srv8ska1xc",
    							"version": 3,
    							"title": "大豆田とわ子と三人の元夫",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srmrf3yf9r",
    							"version": 2,
    							"title": "バージンロード",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sryfsp5mk5",
    							"version": 5,
    							"title": "罠の戦争",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srhwgg51y2",
    							"version": 9,
    							"title": "義母と娘のブルース 2022年謹賀新年スペシャル",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srmdw68ai2",
    							"version": 3,
    							"title": "スローダンス",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sr1n07xjxq",
    							"version": 2,
    							"title": "妹よ",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srpp7r4awo",
    							"version": 3,
    							"title": "お兄ちゃん、ガチャ",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srvrabpb5q",
    							"version": 3,
    							"title": "結婚できないにはワケがある。",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sris5v59mf",
    							"version": 3,
    							"title": "流れ星",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srkewwndch",
    							"version": 2,
    							"title": "あのときキスしておけば",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srtxalw6u2",
    							"version": 2,
    							"title": "主に泣いてます",
    							"isNHKContent": false
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "FNSドキュメンタリー大賞",
    				"contents": [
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
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep855vc8oo",
    							"version": 42,
    							"title": "“拡張”する家族のカタチ",
    							"endAt": 1673881140,
    							"broadcastDateLabel": "6月21日(火)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "FNSドキュメンタリー大賞2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epy9cbekhq",
    							"version": 25,
    							"title": "半歩でも前へ 信じて伝える～津波を知らない子どもたちへ～",
    							"endAt": 1673881140,
    							"broadcastDateLabel": "7月8日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "FNSドキュメンタリー大賞2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "めんこいテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep0yg0t7le",
    							"version": 26,
    							"title": "母と妻と娘と－あなたが愛した伊豆山－",
    							"endAt": 1673881140,
    							"broadcastDateLabel": "7月22日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "FNSドキュメンタリー大賞2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "テレビ静岡"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epjapwhc9s",
    							"version": 25,
    							"title": "命のバトン～移植医療後進国ニッポン～",
    							"endAt": 1673881140,
    							"broadcastDateLabel": "7月29日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "FNSドキュメンタリー大賞2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "テレビ新広島"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep8wu2np6g",
    							"version": 24,
    							"title": "カノジョと私の家族のカタチ",
    							"endAt": 1673881140,
    							"broadcastDateLabel": "8月12日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "FNSドキュメンタリー大賞2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "カンテレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epwjvh1t0p",
    							"version": 23,
    							"title": "風を創る",
    							"endAt": 1673967540,
    							"broadcastDateLabel": "8月16日(火)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "FNSドキュメンタリー大賞2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "AKT秋田テレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep2i7kirci",
    							"version": 21,
    							"title": "花咲かおじさん 櫻街道まっしぐら～櫻田武、52歳。～",
    							"endAt": 1673881140,
    							"broadcastDateLabel": "9月2日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "FNSドキュメンタリー大賞2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "FTV福島テレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epfadh6r0q",
    							"version": 20,
    							"title": "最後の声～死因究明から未来を描く解剖医～",
    							"endAt": 1673881140,
    							"broadcastDateLabel": "9月9日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "FNSドキュメンタリー大賞2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "NST"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epc8jqi7fg",
    							"version": 19,
    							"title": "逆転バカ",
    							"endAt": 1673881140,
    							"broadcastDateLabel": "9月27日(火)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "FNSドキュメンタリー大賞2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "石川テレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epaddfp1dy",
    							"version": 18,
    							"title": "キャンサーパンサー ～がんになったので、描いてみた～",
    							"endAt": 1673967540,
    							"broadcastDateLabel": "10月26日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "FNSドキュメンタリー大賞2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "富山テレビ放送"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ept1d7964a",
    							"version": 17,
    							"title": "秘境の牛医",
    							"endAt": 1673881140,
    							"broadcastDateLabel": "11月11日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "FNSドキュメンタリー大賞2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "テレビ宮崎"
    						}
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
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eplxq24iac",
    							"version": 11,
    							"title": "ジェンダーレスですけど何か？",
    							"endAt": 1673881140,
    							"broadcastDateLabel": "12月8日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "FNSドキュメンタリー大賞2022",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "TOSテレビ大分"
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "配信限定！オリジナル企画",
    				"contents": [
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep0l4c11hp",
    							"version": 6,
    							"title": "【TVer特別企画】ひやまとみゆきの2年5か月に及ぶ愛の物語～記憶喪失編～",
    							"endAt": 1680037140,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "○○のクセがスゴいネタGP",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep6amw6rh6",
    							"version": 17,
    							"title": "【TVer特別企画】ひやまとみゆきの2年5か月に及ぶ愛の物語～出逢い編～",
    							"endAt": 1679432340,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "○○のクセがスゴいネタGP",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epeq1g083b",
    							"version": 7,
    							"title": "年納め大デトックス2時間SP！「お掃除大好きなヤツ」「2022年 愚痴納め」「ほんとにあったある意味怖い話」",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "【TVer特別企画】上田と女が吠える夜",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epgb2djy6w",
    							"version": 17,
    							"title": "【TVer特別企画】河本の対応についに尾形激怒！？",
    							"endAt": 1678827540,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "○○のクセがスゴいネタGP",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep0218hjo1",
    							"version": 21,
    							"title": "【TVer特別企画】河本の的確なダメ出し＆ムチャブリに尾形タジタジ…",
    							"endAt": 1678222740,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "○○のクセがスゴいネタGP",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eprjh0pf5u",
    							"version": 30,
    							"title": "【TVer特別企画】尾形の言動に河本激怒！？2人がオススメの若手芸人も登場！",
    							"endAt": 1677617940,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "○○のクセがスゴいネタGP",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epp1ecf0c4",
    							"version": 6,
    							"title": "1分1秒も無駄にしたくない女が大集合SP！「待ち合わせの時間のどれくらい前に到着する？」「食事にかける時間は！？」等",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "【TVer特別企画】上田と女が吠える夜",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epyr6v79la",
    							"version": 24,
    							"title": "【TVer限定】とろサーモン久保田『カメラ発見＆複雑ドッキリ』（2020年）<ロンハーネット＃26>",
    							"endAt": 1685285940,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "ロンドンハーツ",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epw10cv6d2",
    							"version": 30,
    							"title": "【TVer限定】霜降り明星せいやの『偽マジック特番で大ダマシ!!』（2019年）<ロンハーネット＃25>",
    							"endAt": 1684681140,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "ロンドンハーツ",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep63ghdvm6",
    							"version": 6,
    							"title": "彼氏・旦那が好きすぎる女が大集合！ 夢中すぎて周りが見えない女たちに上田が猛ツッコミ！好きすぎてやってしまう驚きの行動が明らかに！",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "【TVer特別企画】上田と女が吠える夜",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epftnsf2zu",
    							"version": 34,
    							"title": "【TVer限定】狩野英孝の『連続汚しドッキリ8連発!!』（2016年）<ロンハーネット＃24>",
    							"endAt": 1684076340,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "ロンドンハーツ",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epjcvjg4dn",
    							"version": 28,
    							"title": "【TVer特別企画】千鳥？のモノマネSHOW開幕！",
    							"endAt": 1675976340,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "○○のクセがスゴいネタGP",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epmmkrvpk8",
    							"version": 7,
    							"title": "芸能界の天然クイーンが大集合！別次元のピュアエピソードに上田が猛ツッコミ！何も信じられないヤツの気の休まらない日常アレコレ",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "【TVer特別企画】上田と女が吠える夜",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epn3cu8p1q",
    							"version": 41,
    							"title": "【TVer限定】パンサー尾形の『偽ラジオドッキリ』（2016年）<ロンハーネット＃23>",
    							"endAt": 1683471540,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "ロンドンハーツ",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epfknvjmo7",
    							"version": 18,
    							"title": "#1 アナザースカイ（出川哲朗・クロアチア）",
    							"endAt": 1682866740,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "神回だけ見せます！",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "日テレ"
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "映画「レジェバタ」公開記念",
    				"contents": [
    					{
    						"type": "series",
    						"content": {
    							"id": "srvpji90hi",
    							"version": 4,
    							"title": "BG～身辺警護人～",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sr5y4v4uzr",
    							"version": 11,
    							"title": "未来への10カウント",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sra42yo6t9",
    							"version": 4,
    							"title": "ダブルス～二人の刑事",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srv1lfbdr6",
    							"version": 3,
    							"title": "山崎豊子「女系家族」",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sretigvpcb",
    							"version": 4,
    							"title": "聖なる怪物たち",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sronae8eon",
    							"version": 4,
    							"title": "ドラマSP　十万分の一の偶然",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sr02a9h76a",
    							"version": 2,
    							"title": "僕の初恋をキミに捧ぐ《野村周平出演「泣くな研修医」スタート記念》",
    							"isNHKContent": false
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "映画 イチケイのカラス 記念",
    				"contents": [
    					{
    						"type": "series",
    						"content": {
    							"id": "srb204z91w",
    							"version": 5,
    							"title": "イチケイのカラス",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sras2qnxhr",
    							"version": 5,
    							"title": "素敵な選TAXI",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srkg7092fi",
    							"version": 9,
    							"title": "救命病棟24時（第2シリーズ）",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srj0vspzip",
    							"version": 3,
    							"title": "BOSS 配信バージョン",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srerklr5zg",
    							"version": 3,
    							"title": "僕のいた時間",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "src20wuxar",
    							"version": 2,
    							"title": "アタシんちの男子",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sris5v59mf",
    							"version": 3,
    							"title": "流れ星",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srdvkatyiv",
    							"version": 2,
    							"title": "医師たちの恋愛事情",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srudmlwt6u",
    							"version": 4,
    							"title": "のだめカンタービレ",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sr0ytdm33n",
    							"version": 3,
    							"title": "ビーチボーイズ",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srtutvuyfv",
    							"version": 2,
    							"title": "昼顔～平日午後3時の恋人たち～",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sryxr845yw",
    							"version": 3,
    							"title": "ゴシップ＃彼女が知りたい本当の○○",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srgqgx7629",
    							"version": 2,
    							"title": "氷の世界",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srfbc31bmh",
    							"version": 2,
    							"title": "WITH LOVE",
    							"isNHKContent": false
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "映画『ラーゲリ』公開記念",
    				"contents": [
    					{
    						"type": "series",
    						"content": {
    							"id": "srkr0cnzhb",
    							"version": 3,
    							"title": "流星の絆",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srdemn0zgj",
    							"version": 11,
    							"title": "リコカツ",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srwgy8sfz2",
    							"version": 21,
    							"title": "マイファミリー",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srqxuy7prn",
    							"version": 5,
    							"title": "ブラックペアン",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srkkg582ex",
    							"version": 7,
    							"title": "JIN -仁-",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srdet3e55w",
    							"version": 12,
    							"title": "インビジブル",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "sr9kzsg64q",
    							"version": 3,
    							"title": "小さな巨人",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "series",
    						"content": {
    							"id": "srbd6lvaos",
    							"version": 3,
    							"title": "仰げば尊し",
    							"isNHKContent": false
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep1h5bb5or",
    							"version": 7,
    							"title": "　",
    							"endAt": 1676818740,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "【予告】映画『ラーゲリより愛を込めて』",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "サウナアワード受賞作品",
    				"contents": [
    					{
    						"type": "episode",
    						"content": {
    							"id": "epjkd5mh3p",
    							"version": 8,
    							"title": "「サウナ旅の世界」",
    							"endAt": 1673337600,
    							"broadcastDateLabel": "6月21日(火)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "マツコの知らない世界",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep225e16mi",
    							"version": 33,
    							"title": "謎の勇者とサウナで“ととのい”体験",
    							"endAt": 1673337600,
    							"broadcastDateLabel": "9月14日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "かまいたちの掟",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "さんいん中央テレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epuv3c7v1y",
    							"version": 2,
    							"title": "【サウナアワード特別賞受賞】IMPACTors参戦！ ととのえサウナ！",
    							"endAt": 1673337600,
    							"broadcastDateLabel": "7月30日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ABChanZOO",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "テレビ東京"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epb60mfncz",
    							"version": 35,
    							"title": "あのパイセンと初めての“ととのい”",
    							"endAt": 1673337600,
    							"broadcastDateLabel": "10月8日(土)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "蛙亭イワクラ使節団 ～伊藤と肥満とサイダーと～",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "テレビ宮崎"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epdqe8v64e",
    							"version": 41,
    							"title": "【サウナアワード特別賞】聖地 サウナしきじで“ととのい”初体験！ 水風呂＆絶品サウナ飯",
    							"endAt": 1673362740,
    							"broadcastDateLabel": "9月15日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "霜降り明星のあてみなげ",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "静岡朝日テレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epmjkr1h92",
    							"version": 8,
    							"title": "【サウナアワード特別賞】青森県の極上サウナと極上サ飯を紹介！",
    							"endAt": 1673337600,
    							"broadcastDateLabel": "9月23日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "サウナは旅の目的地in青森県",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "青森テレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epgpdbk72x",
    							"version": 21,
    							"title": "賞金の使い道は？霜降り明星がサウナアワード特別賞に歓喜！！",
    							"endAt": 1673362740,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 3,
    							"seriesTitle": "霜降り明星のあてみなげ",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "静岡朝日テレビ"
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "TVerで楽しめる音楽番組！",
    				"contents": [
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep6dx9k4g3",
    							"version": 14,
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
    						}
    					},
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
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epzbgh3prt",
    							"version": 5,
    							"title": "Adoレコード大賞スペシャルメドレー",
    							"endAt": 1673598540,
    							"broadcastDateLabel": "12月30日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "第64回輝く！日本レコード大賞",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						}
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
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep1ttm2mom",
    							"version": 13,
    							"title": "初コントdisc1",
    							"endAt": 1673535540,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "藤井風テレビ　with シソンヌ・ヒコロヒー",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eplij5f2ml",
    							"version": 10,
    							"title": "加藤浩次が直撃！！広瀬すず・永瀬廉・桐谷健太の心に刺さった“グッとフレーズ”とは！？",
    							"endAt": 1673513940,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "この歌詞が刺さった！グッとフレーズ",
    							"isAvailable": true,
    							"broadcasterName": "TBS",
    							"productionProviderName": "TBS"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epnjckly9z",
    							"version": 7,
    							"title": "GAO＆川畑要＆元Whiteberry有嬉登場！",
    							"endAt": 1673535540,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "名曲！ジェネチェンFES～世代を入れ替えてヒットソングを歌いまくれ！～",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epzicchbfw",
    							"version": 5,
    							"title": "ミライ合唱プロジェクト〜つながろう、音楽の力で。〜　総合司会にジャニーズWESTの小瀧望を迎え、小瀧自身も投稿動画に挑戦。世界中から集まった歌声動画、互いの響きで生を感じながら奏でる2000人の歌声、国内外からの生中継参加、すべてがつながり、音楽の力をあなたに届けます。",
    							"endAt": 1673402040,
    							"broadcastDateLabel": "12月28日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "1万人の第九2022 LIFE is SYMPHONY",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						}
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
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epi9z0g0fr",
    							"version": 18,
    							"title": "“凄腕ギタリストが集結”ギター特集!!【視聴者リクエスト配信！】",
    							"endAt": 1673362740,
    							"broadcastDateLabel": "1月23日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "関ジャム 完全燃SHOW",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epococx6wc",
    							"version": 28,
    							"title": "ミュージシャンの裏トーク「皆アレどうしてる？」【視聴者リクエスト配信！】",
    							"endAt": 1673362740,
    							"broadcastDateLabel": "10月9日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "関ジャム 完全燃SHOW",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epwdkk9hfb",
    							"version": 24,
    							"title": "あいみょんが影響を受けた 『人生のラブソング』【視聴者リクエスト配信！】",
    							"endAt": 1673362740,
    							"broadcastDateLabel": "9月4日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "関ジャム 完全燃SHOW",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						}
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epx0gokcdo",
    							"version": 26,
    							"title": "【清塚信也持ち込み企画】プロでも分からない音の不思議【視聴者リクエスト配信！】",
    							"endAt": 1673362740,
    							"broadcastDateLabel": "4月17日(日)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "関ジャム 完全燃SHOW",
    							"isAvailable": true,
    							"broadcasterName": "テレビ朝日",
    							"productionProviderName": "テレビ朝日"
    						}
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
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "banner",
    				"label": "",
    				"contents": [
    					{
    						"type": "banner",
    						"content": {
    							"id": "",
    							"version": 0,
    							"imageURL": "https://statics.tver.jp/images/content/thumbnail/banner/1657605949.jpg",
    							"targetURL": "https://tver.jp/_s/campaign/tverid_promotion/index.html?utm_source=home&utm_medium=banner&utm_campaign=id",
    							"aspectRatio": "1:6",
    							"externalBrowser": true
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "talent",
    				"label": "俳優の出演番組をチェック",
    				"contents": [
    					{
    						"type": "talent",
    						"content": {
    							"id": "t000401",
    							"version": 20,
    							"name": "小栗　旬",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t00041c",
    							"version": 22,
    							"name": "綾瀬　はるか",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t000423",
    							"version": 22,
    							"name": "戸田　恵梨香",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t00048d",
    							"version": 23,
    							"name": "田中　圭",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t000459",
    							"version": 22,
    							"name": "吉高　由里子",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t0003f3",
    							"version": 22,
    							"name": "佐藤　健",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t01249d",
    							"version": 20,
    							"name": "松坂　桃李",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t000427",
    							"version": 22,
    							"name": "榮倉　奈々",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t000502",
    							"version": 20,
    							"name": "妻夫木　聡",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t011e94",
    							"version": 23,
    							"name": "高橋　一生",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t0004ac",
    							"version": 21,
    							"name": "柴咲　コウ",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t00f4fb",
    							"version": 23,
    							"name": "高畑　充希",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t024a48",
    							"version": 21,
    							"name": "賀来　賢人",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t0004ca",
    							"version": 21,
    							"name": "多部　未華子",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					},
    					{
    						"type": "talent",
    						"content": {
    							"id": "t03ecdf",
    							"version": 21,
    							"name": "磯村　勇斗",
    							"existsThumbnail": true
    						},
    						"isFavorite": false
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "horizontal",
    				"label": "ご当地番組",
    				"contents": [
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "zone1",
    							"version": 59,
    							"title": "関東エリアのご当地番組",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "zone2",
    							"version": 62,
    							"title": "関西エリアのご当地番組",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "zone3",
    							"version": 44,
    							"title": "中部エリアのご当地番組",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "zone4",
    							"version": 28,
    							"title": "北海道・東北エリアのご当地番組",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "zone5",
    							"version": 26,
    							"title": "中国・四国エリアのご当地番組",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					},
    					{
    						"type": "specialMain",
    						"content": {
    							"id": "zone6",
    							"version": 34,
    							"title": "九州・沖縄エリアのご当地番組",
    							"allowOrder": [
    								{
    									"key": "newer",
    									"name": "新着順"
    								}
    							]
    						}
    					}
    				]
    			},
    			{
    				"componentID": "",
    				"type": "newer",
    				"label": "ドラマ新着",
    				"contents": [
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
    					}
    				],
    				"optional": {
    					"id": "drama",
    					"version": 1,
    					"title": "ドラマ"
    				}
    			},
    			{
    				"componentID": "",
    				"type": "newer",
    				"label": "バラエティ新着",
    				"contents": [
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
    							"id": "ep6dx9k4g3",
    							"version": 14,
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
    					}
    				],
    				"optional": {
    					"id": "variety",
    					"version": 1,
    					"title": "バラエティ"
    				}
    			},
    			{
    				"componentID": "",
    				"type": "newer",
    				"label": "アニメ新着",
    				"contents": [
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
    						"startAt": 1672498802,
    						"endAt": 1673103599
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epw70up9pc",
    							"version": 4,
    							"title": "第13話 THE BLADE IS ME",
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
    						"startAt": 1672498801,
    						"endAt": 1673103599
    					},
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
    						"startAt": 1672475700,
    						"endAt": 1673078400
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epz937uqqw",
    							"version": 11,
    							"title": "22話「惑星のさみだれ」",
    							"endAt": 1673025840,
    							"broadcastDateLabel": "12月9日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "惑星のさみだれ",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"startAt": 1672421100,
    						"endAt": 1673025840
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epz0unbxef",
    							"version": 14,
    							"title": "11話「朝日奈家」",
    							"endAt": 1673025840,
    							"broadcastDateLabel": "9月16日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "惑星のさみだれ",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"startAt": 1672421100,
    						"endAt": 1673025840
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epy4dp1k9m",
    							"version": 14,
    							"title": "４話「朝日奈氷雨と東雲半月」",
    							"endAt": 1673025840,
    							"broadcastDateLabel": "7月29日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "惑星のさみだれ",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"startAt": 1672421100,
    						"endAt": 1673025840
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epxox6bsna",
    							"version": 15,
    							"title": "12話「精霊アニマと獣の騎士団」",
    							"endAt": 1673025840,
    							"broadcastDateLabel": "9月23日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "惑星のさみだれ",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"startAt": 1672421100,
    						"endAt": 1673025840
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epvrqk5li9",
    							"version": 13,
    							"title": "16話「雪待と昴」",
    							"endAt": 1673025840,
    							"broadcastDateLabel": "10月28日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "惑星のさみだれ",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"startAt": 1672421100,
    						"endAt": 1673025840
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ept7gw2l9r",
    							"version": 14,
    							"title": "14話「騎士 宙野花子」",
    							"endAt": 1673025840,
    							"broadcastDateLabel": "10月14日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "惑星のさみだれ",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"startAt": 1672421100,
    						"endAt": 1673025840
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epstn9p3g3",
    							"version": 14,
    							"title": "９話「秋谷稲近」",
    							"endAt": 1673025840,
    							"broadcastDateLabel": "9月2日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "惑星のさみだれ",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"startAt": 1672421100,
    						"endAt": 1673025840
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eprervd9bi",
    							"version": 12,
    							"title": "24話「終わるものと続くもの」",
    							"endAt": 1673025840,
    							"broadcastDateLabel": "12月23日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "惑星のさみだれ",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"startAt": 1672421100,
    						"endAt": 1673025840
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epr8w0e468",
    							"version": 13,
    							"title": "10話「ヘカトンバイオンと獣の騎士団」",
    							"endAt": 1673025840,
    							"broadcastDateLabel": "9月9日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "惑星のさみだれ",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"startAt": 1672421100,
    						"endAt": 1673025840
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epovsxypqa",
    							"version": 16,
    							"title": "15話「雨宮夕日と東雲兄弟」",
    							"endAt": 1673025840,
    							"broadcastDateLabel": "10月21日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "惑星のさみだれ",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"startAt": 1672421100,
    						"endAt": 1673025840
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epnumrtj5b",
    							"version": 13,
    							"title": "20話「アニマとアニムス」",
    							"endAt": 1673025840,
    							"broadcastDateLabel": "11月25日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "惑星のさみだれ",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"startAt": 1672421100,
    						"endAt": 1673025840
    					}
    				],
    				"optional": {
    					"id": "anime",
    					"version": 1,
    					"title": "アニメ"
    				}
    			},
    			{
    				"componentID": "",
    				"type": "newer",
    				"label": "報道・ドキュメンタリー新着",
    				"contents": [
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep10m58gji",
    							"version": 5,
    							"title": "【ミヤネ屋】突然の拘束、過酷な取り調べ、懲役6年の実刑…中国でスパイ疑惑で逮捕された男性の壮絶生活",
    							"endAt": 1703926740,
    							"broadcastDateLabel": "12月20日(火)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "厳選！ytvニュース特集",
    							"isAvailable": true,
    							"broadcasterName": "読売テレビ",
    							"productionProviderName": "読売テレビ"
    						},
    						"startAt": 1672390800,
    						"endAt": 1703926740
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
    						"startAt": 1672387201,
    						"endAt": 1673621999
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
    						"startAt": 1672377840,
    						"endAt": 1674046439
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epy9p6tnqr",
    							"version": 5,
    							"title": "鳥谷敬ナビゲート～丸山城志郎～",
    							"endAt": 1672938599,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "リスタート~きのうの自分を超えていけ~",
    							"isAvailable": true,
    							"broadcasterName": "テレビ大阪",
    							"productionProviderName": "テレビ大阪"
    						},
    						"startAt": 1672333800,
    						"endAt": 1672938599
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epvnek0vnz",
    							"version": 5,
    							"title": "鳥谷敬ナビゲート～安田祐香～",
    							"endAt": 1672938599,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "リスタート~きのうの自分を超えていけ~",
    							"isAvailable": true,
    							"broadcasterName": "テレビ大阪",
    							"productionProviderName": "テレビ大阪"
    						},
    						"startAt": 1672333800,
    						"endAt": 1672938599
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epq8cm4ijd",
    							"version": 5,
    							"title": "鳥谷敬ナビゲート～阿部翔太～",
    							"endAt": 1672938599,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "リスタート~きのうの自分を超えていけ~",
    							"isAvailable": true,
    							"broadcasterName": "テレビ大阪",
    							"productionProviderName": "テレビ大阪"
    						},
    						"startAt": 1672333800,
    						"endAt": 1672938599
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epiqtx8ql8",
    							"version": 5,
    							"title": "鳥谷敬ナビゲート～熊谷敬宥～",
    							"endAt": 1672938599,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "リスタート~きのうの自分を超えていけ~",
    							"isAvailable": true,
    							"broadcasterName": "テレビ大阪",
    							"productionProviderName": "テレビ大阪"
    						},
    						"startAt": 1672333800,
    						"endAt": 1672938599
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep3qcle73c",
    							"version": 5,
    							"title": "鳥谷敬ナビゲート～一ノ瀬メイ～",
    							"endAt": 1672938599,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "リスタート~きのうの自分を超えていけ~",
    							"isAvailable": true,
    							"broadcasterName": "テレビ大阪",
    							"productionProviderName": "テレビ大阪"
    						},
    						"startAt": 1672333800,
    						"endAt": 1672938599
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epy1ju0hne",
    							"version": 3,
    							"title": "人への投資はミライを担う世代へ！ミライは教育にあり",
    							"endAt": 1672923599,
    							"broadcastDateLabel": "12月29日(木)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "ミライの歩き方",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "テレビ東京"
    						},
    						"startAt": 1672323300,
    						"endAt": 1672923599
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
    						"startAt": 1672300806,
    						"endAt": 1673535599
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epxvbnb0oe",
    							"version": 6,
    							"title": "【カバディ日本代表】『選手収入はゼロ』それでもカバディに人生捧げる選手　食費も節約し活動資金に…マイナー競技を続けるアスリートのリアル",
    							"endAt": 1703836800,
    							"broadcastDateLabel": "11月25日(金)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "MBSニュース特集",
    							"isAvailable": true,
    							"broadcasterName": "MBS毎日放送",
    							"productionProviderName": "MBS毎日放送"
    						},
    						"startAt": 1672300800,
    						"endAt": 1703836800
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epppsr2fx0",
    							"version": 8,
    							"title": "コピー機を使ったアート集団ついに登場！",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月28日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "CoA",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"startAt": 1672248000,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epsatlgp9e",
    							"version": 9,
    							"title": "助産院～親子がうまれるとき～　ザ・ドキュメンタリー",
    							"endAt": 1673452799,
    							"broadcastDateLabel": "12月28日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "BUZZOOKAチャンネル「やさしいニュース」",
    							"isAvailable": true,
    							"broadcasterName": "テレビ大阪",
    							"productionProviderName": "テレビ大阪"
    						},
    						"startAt": 1672245300,
    						"endAt": 1673452799
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep1raal68w",
    							"version": 4,
    							"title": "小澤征悦が菅義偉前総理を直撃！ニッポン農業の明るい未来！",
    							"endAt": 1674658799,
    							"broadcastDateLabel": "12月28日(水)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "THE MAKERS　～突破の条件～",
    							"isAvailable": true,
    							"broadcasterName": "テレビ東京",
    							"productionProviderName": "テレビ東京"
    						},
    						"startAt": 1672242900,
    						"endAt": 1674658799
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
    						"startAt": 1672218000,
    						"endAt": 2556111540
    					}
    				],
    				"optional": {
    					"id": "news_documentary",
    					"version": 1,
    					"title": "報道・ドキュメンタリー"
    				}
    			},
    			{
    				"componentID": "",
    				"type": "newer",
    				"label": "スポーツ新着",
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
    						"startAt": 1672483200,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epb6enexfi",
    							"version": 5,
    							"title": "2回戦 浜松開誠館(静岡)×大津(熊本)",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月31日(土)配信分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "高校サッカー 全国大会 フルマッチ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "民間放送43社"
    						},
    						"startAt": 1672483200,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep9j5up7d9",
    							"version": 5,
    							"title": "2回戦 尚志(福島)×国見(長崎)",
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
    						"startAt": 1672483200,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep70keh15c",
    							"version": 5,
    							"title": "2回戦 浜松開誠館(静岡)×大津(熊本)",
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
    						"startAt": 1672483200,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epeauyk8np",
    							"version": 5,
    							"title": "2回戦 尚志(福島)×国見(長崎)",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月31日(土)配信分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "高校サッカー 全国大会 フルマッチ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "民間放送43社"
    						},
    						"startAt": 1672482600,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "ep6dwfq9t3",
    							"version": 5,
    							"title": "2回戦 前橋育英(群馬)×四学香川西(香川)",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月31日(土)配信分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "高校サッカー 全国大会 フルマッチ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "民間放送43社"
    						},
    						"startAt": 1672482600,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epzuuiwnt3",
    							"version": 6,
    							"title": "2回戦 東山(京都)×聖和学園(宮城)",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月31日(土)配信分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "高校サッカー 全国大会 フルマッチ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "民間放送43社"
    						},
    						"startAt": 1672480800,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epx024xp0r",
    							"version": 5,
    							"title": "2回戦 盛岡商(岩手)×履正社(大阪)",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月31日(土)配信分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "高校サッカー 全国大会 フルマッチ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "民間放送43社"
    						},
    						"startAt": 1672480800,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epwe7ol360",
    							"version": 5,
    							"title": "2回戦 青森山田(青森)×広島皆実(広島)",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月31日(土)配信分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "高校サッカー 全国大会 フルマッチ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "民間放送43社"
    						},
    						"startAt": 1672480800,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epxmpy2bl6",
    							"version": 5,
    							"title": "2回戦 昌平(埼玉)×近江(滋賀)",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月31日(土)配信分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "高校サッカー 全国大会 フルマッチ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "民間放送43社"
    						},
    						"startAt": 1672480200,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epo8tdk1c3",
    							"version": 5,
    							"title": "2回戦 近大和歌山(和歌山)×國學院久我山(東京A)",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月31日(土)配信分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "高校サッカー 全国大会 フルマッチ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "民間放送43社"
    						},
    						"startAt": 1672480200,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epm4w5uymd",
    							"version": 5,
    							"title": "2回戦 日大藤沢(神奈川)×米子北(鳥取)",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月31日(土)配信分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "高校サッカー 全国大会 フルマッチ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "民間放送43社"
    						},
    						"startAt": 1672480200,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epb4zf2j85",
    							"version": 5,
    							"title": "2回戦 明桜(秋田)×飯塚(福岡)",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月31日(土)配信分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "高校サッカー 全国大会 フルマッチ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "民間放送43社"
    						},
    						"startAt": 1672480200,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epuicsn7yv",
    							"version": 5,
    							"title": "2回戦 高川学園(山口)×富山第一(富山)",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月31日(土)配信分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "高校サッカー 全国大会 フルマッチ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "民間放送43社"
    						},
    						"startAt": 1672479600,
    						"endAt": 1680274740
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "eptpxcn9ac",
    							"version": 8,
    							"title": "2回戦 成立学園(東京B)×日本文理(新潟)",
    							"endAt": 1680274740,
    							"broadcastDateLabel": "12月31日(土)配信分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "高校サッカー 全国大会 フルマッチ",
    							"isAvailable": true,
    							"broadcasterName": "日テレ",
    							"productionProviderName": "民間放送43社"
    						},
    						"startAt": 1672479600,
    						"endAt": 1680274740
    					}
    				],
    				"optional": {
    					"id": "sports",
    					"version": 1,
    					"title": "スポーツ"
    				}
    			},
    			{
    				"componentID": "",
    				"type": "newer",
    				"label": "その他 新着",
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
    						"startAt": 1672473600,
    						"endAt": 1673621940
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
    						"startAt": 1672154640,
    						"endAt": 1673277840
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
    						"startAt": 1672110000,
    						"endAt": 1672714800
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epfsxyooot",
    							"version": 8,
    							"title": "特別編 iScream<前編>",
    							"endAt": 1673277840,
    							"broadcastDateLabel": "12月26日(月)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "MUSIC BOX -3Minutes-",
    							"isAvailable": true,
    							"broadcasterName": "ABCテレビ",
    							"productionProviderName": "ABCテレビ"
    						},
    						"startAt": 1672068120,
    						"endAt": 1673277840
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
    						"startAt": 1671937200,
    						"endAt": 1673146800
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
    						"startAt": 1671861600,
    						"endAt": 1673674140
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epierzqdhm",
    							"version": 5,
    							"title": "特別編 PSYCHIC FEVER from EXILE TRIBE",
    							"endAt": 1673277840,
    							"broadcastDateLabel": "12月20日(火)放送分",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 0,
    							"seriesTitle": "MUSIC BOX -3Minutes-",
    							"isAvailable": true,
    							"broadcasterName": "ABCテレビ",
    							"productionProviderName": "ABCテレビ"
    						},
    						"startAt": 1671550200,
    						"endAt": 1673277840
    					},
    					{
    						"type": "episode",
    						"content": {
    							"id": "epsc0u3qwg",
    							"version": 17,
    							"title": "【予告】映画『Dr.コトー診療所』90秒",
    							"endAt": 1673621940,
    							"broadcastDateLabel": "",
    							"isNHKContent": false,
    							"isSubtitle": false,
    							"ribbonID": 1,
    							"seriesTitle": "Dr.コトー診療所",
    							"isAvailable": true,
    							"broadcasterName": "フジテレビ",
    							"productionProviderName": "フジテレビ"
    						},
    						"startAt": 1668783600,
    						"endAt": 1673621940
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
    						"startAt": 1650024000,
    						"endAt": 1677682740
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
    						"startAt": 1643702400,
    						"endAt": 1675177140
    					}
    				],
    				"optional": {
    					"id": "other",
    					"version": 1,
    					"title": "その他"
    				}
    			}
    		],
    		"latestNews": {
    			"id": 187,
    			"openAt": 1671006600,
    			"updatedAt": 1671006710
    		},
    		"popup": null
    	}
    }

</details>
