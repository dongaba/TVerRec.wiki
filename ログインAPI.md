## 概要

TVer ID(メールアドレス/パスワード)でログインし、ログイン済みセッション(`member_sid`)を取得するためのAPI。

**TVerRec本体では使用していません。** ログインにはreCAPTCHAのトークン(`recaptcha_token`)が必須で、ブラウザ上でのみ発行できるため、スクリプトのみで自動ログインすることは困難です。そのため、`member_sid`はブラウザから取り出して設定する方式を採っています([[platform_uid、platform_token、member_sidの取得]]参照)。

## メソッド

POST

## エンドポイント

`https://member-api.tver.jp/v2/api/members/login`

## ヘッダ

| パラメータ | 値 | 備考 |
| --- | --- | --- |
| Content-Type | application/x-www-form-urlencoded |  |

## パラメータ

| パラメータ | 値 | 備考 |
| --- | --- | --- |
| email | TVer IDのメールアドレス |  |
| password | TVer IDのパスワード |  |
| platform_uid | {platform_uid} | [[トークン取得API]]で取得した UID |
| save_session | true / false | ログイン状態を保存するか |
| recaptcha_action | login |  |
| recaptcha_token | {reCAPTCHAトークン} | ブラウザでreCAPTCHAを通して取得する必要がある |

同一セッションのCookie(`tversdk.plfProfiles_ce`、`tversdk.plfBrowserID_ce`、`tversdk.plfDeviceType_ce`、`iuid`など)が事前に設定されていることを想定した流れになっています。これらは`ce-api.tver.jp/echo`と`ic.tver.jp/dmgr`へのアクセスで設定されます。

## サンプルコード

    $body = @{
        email = "{メールアドレス}"
        password = "{パスワード}"
        platform_uid = $platformUID
        save_session = "false"
        recaptcha_action = "login"
        recaptcha_token = "{reCAPTCHAトークン}"
    }
    Invoke-RestMethod "https://member-api.tver.jp/v2/api/members/login" -Method POST -Body $body -ContentType "application/x-www-form-urlencoded" -WebSession $session

## レスポンス

レスポンスは未確認です。
