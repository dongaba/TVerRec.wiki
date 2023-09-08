## 概要

他の API コールで必要となる`platform_uid`と`platform_token`を取得することが可能。  
コールする度に新しい`platform_uid`と`platform_token`が付与される。  
ここで取得した`platform_uid`と`platform_token`は数カ月間は継続使用ができる模様。

## メソッド

POST

## エンドポイント

`https://platform-api.tver.jp/v2/api/platform_users/browser/create`

## ヘッダ

特に設定不要

## パラメータ

特に設定不要

## サンプルコード

    $headers = New-Object "System.Collections.Generic.Dictionary[[String],[String]]"
    $headers.Add("Content-Type", "application/x-www-form-urlencoded")
    $body = "device_type=pc"
    $response = Invoke-RestMethod 'https://platform-api.tver.jp/v2/api/platform_users/browser/create' -Method 'POST' -Headers $headers -Body $body
    $response | ConvertTo-Json

## レスポンス

<details>
<summary>レスポンス例はこちら</summary>

    {
    	"api_version": "v2",
    	"code": 0,
    	"message": "",
    	"type": "hash",
    	"result": {
    		"platform_uid": "8d11206e6d37479896779213a4ab8c0d9709",
    		"platform_ad_uuid": "3dee14ea-605d-4688-a666-67adf316b02f",
    		"platform_token": "9ctqx215rh89jt3ygli3qskgeqlp4gk1r23161es",
    		"browser_id": "tf38ohym3h00qncpyyhby4zlanhsowpmfeeo",
    		"device_type": "pc",
    		"agreement_version": ""
    	}
    }

</details>
