## 概要

エピソード ID を使って番組説明を取得することがが可能。  
[[番組情報取得API]]と類似しているが、エピソード番号の取得や番組説明はこの方法でしか取得できない一方で、シリーズ名などは取得できないなど一長一短。

## メソッド

GET

## エンドポイント

`https://statics.tver.jp/content/episode/{エピソードID}.json`

{エピソード ID}には`ep`で始まる 10 文字のエピソード ID を指定します。

## ヘッダ

特に設定不要

## パラメータ

特に設定不要

## サンプルコード

    $response = Invoke-RestMethod 'https://statics.tver.jp/content/episode/ep1rebtxqr.json' -Method 'GET' -Headers $headers
    $response | ConvertTo-Json

## レスポンス

<details>
<summary>レスポンス例はこちら</summary>

    {
    	"id": "ep1rebtxqr",
    	"version": 2,
    	"video": {
    		"videoID": "6317690347112",
    		"accountID": "3971130137001",
    		"playerID": "Eyc2R2Jow",
    		"channelID": "tx"
    	},
    	"title": "常識を破る異色のスーパー　昭和スタイル？肉がなぜ格安？",
    	"seriesID": "sr7x3ce7ak",
    	"seasonID": "s0000035",
    	"description": "食品スーパーが進化▽「売り切れ御免」で激安実現の店。次なる挑戦は、肉のすべての部位を売り切る専門店▽「量り売り」でロスゼロを目指す店。秘策はダイハツとのコラボ！　［期間限定無料配信］　※内容は放送日時点の情報であり、変更の場合があります。　テレビ東京系にて毎週金曜 夜10時より放送中！",
    	"no": 1044,
    	"broadcastProviderLabel": "テレビ東京",
    	"productionProviderLabel": "テレビ東京",
    	"broadcastDateLabel": "12月16日(金)放送分",
    	"broadcastProviderID": "tx",
    	"isSubtitle": false,
    	"copyright": "Copyright(c)TV TOKYO Corporation All rights reserved.",
    	"viewStatus": {
    		"startAt": 1671803640,
    		"endAt": 1673013239
    	},
    	"isAllowCast": true,
    	"share": {
    		"text": "ガイアの夜明け\n#TVer",
    		"url": "https://tver.jp/lp/episodes/ep1rebtxqr"
    	},
    	"tags": {},
    	"isNHKContent": false,
    	"svod": [
    		{
    			"name": "Paravi（パラビ）",
    			"url": "https://www.paravi.jp/title/20166?utm_source=tver_tx&utm_medium=groupsite&utm_campaign=banner&utm_content=gaia"
    		},
    		{
    			"name": "テレ東BIZ",
    			"url": "https://txbiz.tv-tokyo.co.jp/gaia?utm_source=tver&utm_medium=link&utm_campaign=gaia"
    		}
    	]
    }

</details>
