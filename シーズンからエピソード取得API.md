## 概要

シーズン ID を使って番組エピソードを取得することがが可能。

## メソッド

GET

## エンドポイント

`https://platform-api.tver.jp/service/api/v1/callSeasonEpisodes/{シーズンID}`

{シーズン ID}には`s`で始まる8文字のシーズンID、または`ss`で始まる10文字のシーズンIDを指定します。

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
    $response = Invoke-RestMethod 'https://platform-api.tver.jp/service/api/v1/callSeasonEpisodes/s0000035?platform_uid=ab41d3b879c0464d82b50f08f4001bb5d51a&platform_token=n0ts0n8ybf0vlouyp3ld8q0mk67jgfzvt811tp0t' -Method 'GET' -Headers $headers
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
    				"type": "live",
    				"content": {
    					"id": "le23xnn7ta",
    					"version": 3,
    					"title": "ガイアの夜明け【回転寿司サバイバル！～脱100円と新たな挑戦～】",
    					"startAt": 1673010000,
    					"endAt": 1673013240,
    					"liveType": 1,
    					"dvr": {
    						"isDVR": false,
    						"startAt": 0,
    						"endAt": 0
    					},
    					"isNHKContent": false,
    					"onairStartAt": 1673010000,
    					"onairEndAt": 1673013240,
    					"seriesTitle": "ガイアの夜明け",
    					"isDVRNow": false
    				},
    				"favoriteCount": 201914
    			}
    		]
    	}
    }

</details>
