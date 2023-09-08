## 概要

https://tver.jp/specials にアクセスした際に表示されるコンテンツを取得することが可能。  
基本的にページに表示されるコンテンツの全てが取得可能。

## メソッド

GET

## エンドポイント

`https://service-api.tver.jp/api/v1/callSpecial`

## ヘッダ

| パラメータ           | 値  | 備考 |
| -------------------- | --- | ---- |
| x-tver-platform-type | web |      |

## パラメータ

特に設定不要

## サンプルコード

    $headers = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
    $headers.Add("x-tver-platform-type", " web")
    $response = Invoke-RestMethod 'https://service-api.tver.jp/api/v1/callSpecial' -Method 'GET' -Headers $headers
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
    					"id": "legend-butterfly",
    					"version": 2,
    					"title": "映画「レジェンド＆バタフライ」公開記念",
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
    			},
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
    	}
    }

</details>
