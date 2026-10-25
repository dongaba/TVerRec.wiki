## 概要

TVer の Web サイト(tver.jp)が現在使用している新しい世代の API です。[[TVer APIリファレンス]]に掲載している`platform-api.tver.jp`/`service-api.tver.jp`の旧APIとは別に、`contents-api.tver.jp`で提供されています。TVerRecはこれらをまだ使用していませんが、旧APIが今後廃止された場合の移行先として整理しておきます。

エンドポイントやホストの一覧は、Web サイトが読み込む `https://s.tver.jp/setting.js` の`TVerSettings`で確認できます([[TVerのホスト一覧]])。このページの内容はWebサイトのJavaScriptから抽出したパスを、実際に呼び出して確認したものです。

## 共通事項

- ベースURL: `https://contents-api.tver.jp/contents/api`
- メソッド: GET
- ヘッダ: `x-tver-platform-type: web` が必須
- `platform_uid`/`platform_token`: 下表のAPIはいずれも**不要**です(付けても動作は変わりません)
- エラー時は `{"api_version":"v0.xxx","code":4002,"display_message":"..."}` の形式で返ります(`4002`=見つからない、`4004`=パラメータ不正)
- 旧APIの`result`で包まれた構造や`camelCase`とは異なり、キー名は`snake_case`が多く、構造も異なります

## API一覧

| エンドポイント(ベースURL以降) | 内容 | 備考 |
| --- | --- | --- |
| `v2/episodes/{エピソードID}` | エピソードの情報 |  |
| `v1/series/{シリーズID}` | シリーズの情報 |  |
| `v1/talents/{タレントID}` | タレントの情報 |  |
| `v1/talents/{タレントID}/episodes` | タレントの出演エピソード一覧 | `next_cursor`/`sort_key`によるページングがあります(Webサイトの実装より) |
| `v1/episodes/{エピソードID}/talents` | エピソードの出演タレント一覧 |  |
| `v1/episodes/{エピソードID}/similar_series` | 似ているシリーズの一覧 |  |
| `v1/callHome` | ホーム画面のコンテンツ | 旧API(`platform-api`の`v1/callHome`)は空を返しますが、こちらは内容が返ります |
| `v1/news/latest` | 最新のお知らせ |  |
| `v1/page/search` | 検索画面(フロア)の構成 | `keyword`を付けても内容は同じでした(キーワード検索は別API) |
| `v1/page/special_live` | 特別ライブの一覧ページ |  |
| `v1/specials/{特集メインID}/contents/{特集サブID}` | 特集サブのコンテンツ |  |


### エピソードの情報

`GET https://contents-api.tver.jp/contents/api/v2/episodes/{エピソードID}`

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

    {
        "episode": {
            "ads_enabled": true,
            "broadcast_date_label": "10月18日(日)放送分",
            "broadcast_provider_id": "bs8",
            "can_preview": false,
            "close_at": "2026-10-25T00:54:00Z",
            "content_oaolflag": 1,
            "copyright": "ⒸBSフジ",
            "date_label": "10/18(日)放送",
            "description": "今回のテーマは「増刊号⑳」\r\nお待たせ！北野快浬が初MC。\r\n森脇健児＆お見送り芸人しんいちの未公開トーク満載！\r\n浦が吠えた！菅田琳寧に闘…",
            "duration": 1263,
            "end_at": "2026-10-25T00:54:00Z",
            "end_label": "10/25(日)9:54 終了",
            "episode_type": "main_story",
            "genres": [
                {
                    "id": "variety",
                    "name": "バラエティ"
                }
            ],
            "horizontal_thumbnail_path": "/images/content/thumbnail/episode/xlarge/ep38ukvulo.jpg?v=7bc21753",
            "id": "ep38ukvulo",
            "index_no": 686,
            "is_available": true,
            "is_nhk": false,
            "is_subtitle": false,
            "like_count": 1381,
            "open_at": "2026-10-18T00:55:00Z",
            "player_metadata": {
                "episode_id": "ep38ukvulo",
                "is_allow_cast": true,
                "streaks": {
                    "media_id": "e2888770664f41ebbd53144d11672151",
                    "ovp_player_callback_id": "ref:bs8______ephjp6o5lv",
                    "project_id": "tver-mcc",
                    "video_ref_id": "bs8______ephjp6o5lv"
                },
                "video": {
                    "account_id": "6415476078001",
                    "channel_id": "local",
                    "player_id": "KouR89v2n",
                    "video_ref_id": "bs8______ephjp6o5lv"
                }
            },
            "preview_contents_duration": 30,
            "preview_start_time": 0,
            "production_provider": {
                "display_name": "BSフジ",
                "id": 17,
                "name": "BSフジ",
                "short_name": "BSフジ"
            },
            "share": {
                "text": "まいど！ジャーニィ～\n#TVer",
                "url": "https://tver.jp/episodes/ep38ukvulo?utm_medium=share"
            },
            "staff": [],
            "start_at": "2026-10-18T00:55:00Z",
            "sub_genres": [
                {
                    "id": "talk",
                    "name": "トーク"
                }
            ],
            "svod": [],
            "talents": [
                {
                    "genre1": "アイドルユニット",
                    "genre2": "",
                    "genre3": "",
                    "id": "t0577c1",
                    "name": "Boys be",
                    "name_kana": "ボーイズビー",
                    "thumbnail_url": ""
                }
            ],
            "title": "#686「増刊号⑳」お待たせ！北野快浬が初MC。浦が菅田琳寧に挑戦状",
            "view_status": {
                "end_at": 1792889640,
                "start_at": 1792284900
            }
        },
        "season": {
            "id": "ssd5g4o1iv",
            "season_number": 2,
            "title": "本編"
        },
        "series": {
            "description": "出演メンバーが「興味がある」「身の回りで流行っている」「マイブーム」など身近な話題を基に、テーマに沿ったゲストを迎え、トークを繰り広げ、関西…",
            "favorite_count": 84543,
            "horizontal_thumbnail_path": "/images/content/thumbnail/series/xlarge/srcnh85c6c.jpg?v=c3ac8939",
            "id": "srcnh85c6c",
            "is_channel_default_series": false,
            "title": "まいど！ジャーニィ～",
            "title_kana": "マイド！ジャーニィー",
            "version": 18
        }
    }

</details>

### シリーズの情報

`GET https://contents-api.tver.jp/contents/api/v1/series/{シリーズID}`

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

    {
        "broadcast_provider": {
            "id": "tx",
            "name": "テレ東",
            "short_name": "テレ東"
        },
        "copyright": "Copyright(c)TV TOKYO Corporation All rights reserved.",
        "description": "「ガイアの夜明け」では、ニッポンの再生を目指し奮闘する人たちを追い続けていきます。事実はニュースで、真実はガイアで。",
        "favorite_count": 502001,
        "genres": [
            {
                "id": "news_documentary",
                "name": "報道／ドキュメンタリー"
            }
        ],
        "horizontal_thumbnail_path": "/images/content/thumbnail/series/xlarge/sr7x3ce7ak.jpg?v=b7efa8d9",
        "id": "sr7x3ce7ak",
        "is_channel_default_series": false,
        "official_site_url": "https://www.tv-tokyo.co.jp/gaia/",
        "official_twitter_url": "https://twitter.com/TVTOKYO_DOUGA",
        "production_provider": {
            "display_name": "テレ東",
            "id": 142,
            "name": "テレ東",
            "short_name": "テレ東"
        },
        "share": {
            "text": "ガイアの夜明け\n#TVer",
            "url": "https://tver.jp/series/sr7x3ce7ak?utm_medium=share"
        },
        "start_date_label": "",
        "sub_genres": [
            {
                "id": "business",
                "name": "ビジネス"
            }
        ],
        "svods": [
            {
                "name": "テレ東BIZ",
                "url": "https://txbiz.tv-tokyo.co.jp/gaia?utm_source=tver&utm_medium=link&utm_…"
            }
        ],
        "talents": [
            {
                "genre1": "俳優",
                "genre2": "",
                "genre3": "",
                "id": "t02bba0",
                "name": "長谷川 博己",
                "name_kana": "ハセガワ ヒロキ",
                "thumbnail_path": "/images/content/thumbnail/talent/small/t02bba0.jpg?v=d315f413"
            }
        ],
        "title": "ガイアの夜明け",
        "title_kana": "ガイアノヨアケ",
        "version": 13
    }

</details>

### タレントの情報

`GET https://contents-api.tver.jp/contents/api/v1/talents/{タレントID}`

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

    {
        "birth_day": "1985/2/8",
        "blood_type": "AB",
        "born_place": "兵庫県",
        "color": "",
        "constellation": "みずがめ座",
        "debut_motive": "",
        "debut_work": "仔犬のワルツ （日本テレビ） 鴻池聖香役",
        "debut_year": "",
        "gender": "女",
        "genres": [
            "女優"
        ],
        "id": "t00fe57",
        "major_works": [
            {
                "title": "ゲゲゲの女房 （NHKテレビ）",
                "year": "2010"
            }
        ],
        "members": "",
        "name": "松下 奈緒",
        "name_kana": "マツシタ ナオ",
        "sns_share_body": {
            "body": "松下 奈緒の出演者情報",
            "hashtags": [
                "#TVer"
            ],
            "url": "https://tver.jp/talents/t00fe57?utm_medium=share"
        },
        "special_skill": "クラシックピアノ",
        "thumbnail_path": "/images/content/thumbnail/talent/small/t00fe57.jpg?v=28030cc0",
        "version": 30
    }

</details>

### タレントの出演エピソード一覧

`GET https://contents-api.tver.jp/contents/api/v1/talents/{タレントID}/episodes`

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

    {
        "episodes": [
            {
                "broadcast_date_label": "10月24日(土)放送分",
                "broadcast_provider": {
                    "id": "ex",
                    "name": "テレビ朝日",
                    "short_name": "テレビ朝日"
                },
                "description": "木曜ドラマ「アナログナース～デジタルってなんなんだよ!?～」\n毎週木曜よる9時～放送中\n\n「ドクターX」「ザ・トラベルナース」の世界線と交差…",
                "duration": 700,
                "end_at": "2026-12-31T14:59:00Z",
                "favorite_count": 415297,
                "horizontal_thumbnail_path": "/images/content/thumbnail/episode/xlarge/epbfynx264.jpg?v=b74f1ad9",
                "id": "epbfynx264",
                "is_available": true,
                "is_ending_soon": false,
                "is_nhk": false,
                "is_subtitle": false,
                "production_provider": {
                    "display_name": "テレビ朝日",
                    "id": 138,
                    "name": "テレビ朝日",
                    "short_name": "テレビ朝日"
                },
                "ribbon_id": 2,
                "series": {
                    "description": "デジタル時代の盲点を暴く、新時代の痛快医療ドラマが開幕！\n\n主演【松下奈緒】×脚本【中園ミホ】\n\n舞台は、大AI時代に突入した医療現場。\n高…",
                    "id": "sr3nt1h10j",
                    "title": "アナログナース～デジタルってなんなんだよ!?～",
                    "title_kana": "アナログナースデジタルッテナンナンダヨ",
                    "version": 12
                },
                "title": "第1話 スペシャルダイジェスト",
                "version": 13
            }
        ],
        "next_cursor": ""
    }

</details>

### エピソードの出演タレント一覧

`GET https://contents-api.tver.jp/contents/api/v1/episodes/{エピソードID}/talents`

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

    {
        "talents": [
            {
                "genre1": "アイドルユニット",
                "genre2": "",
                "genre3": "",
                "id": "t0577c1",
                "name": "Boys be",
                "name_kana": "ボーイズビー",
                "thumbnail_path": ""
            }
        ]
    }

</details>

### 似ているシリーズの一覧

`GET https://contents-api.tver.jp/contents/api/v1/episodes/{エピソードID}/similar_series`

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

    {
        "series": [
            {
                "description": "「K-ROOM」は、世界の音楽シーンを席巻するK-POPを「流行」だけではなく「音楽文化」として深く掘り下げる番組です。\r\nK-POP月間ラ…",
                "horizontal_thumbnail_path": "/images/content/thumbnail/series/xlarge/srya8h3yym.jpg?v=7a37e363",
                "id": "srya8h3yym",
                "title": "K-ROOM",
                "title_kana": "ケイルーム",
                "version": 3
            }
        ]
    }

</details>

### ホーム画面のコンテンツ

`GET https://contents-api.tver.jp/contents/api/v1/callHome`

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

    {
        "categoryTabs": [],
        "components": [
            {
                "componentID": "billboard.",
                "contents": [
                    {
                        "content": {
                            "broadcastDateLabel": "10月16日(金)放送分",
                            "broadcasterName": "TBS",
                            "canPreview": true,
                            "contentDuration": 30,
                            "duration": 3167,
                            "endAt": 1800622799,
                            "id": "epa4w61gy3",
                            "isAvailable": true,
                            "isChannelDefaultSeries": false,
                            "isEndingSoon": false,
                            "isNHKContent": false,
                            "isSubtitle": true,
                            "previewStartTime": 3003,
                            "productionProviderName": "TBS",
                            "ribbonID": 0,
                            "seriesID": "sroognf1ih",
                            "seriesTitle": "LOST10",
                            "stVideoRefID": "29097_2120430_1000169799",
                            "thumbnailPath": "/images/content/thumbnail/episode/xlarge/epa4w61gy3.jpg?v=370412da",
                            "title": "＃1 Lost Way",
                            "version": 6
                        },
                        "type": "episode"
                    }
                ],
                "label": "BILLBOARD",
                "optional": {
                    "thv": {
                        "refID": "prod_thv",
                        "visible": true
                    }
                },
                "type": "billboard"
            }
        ],
        "latestNews": {
            "anchorText": "ヘルプページはこちら",
            "ankerText": "ヘルプページはこちら",
            "id": 1337,
            "label": "お知らせ",
            "openAt": 1791446400,
            "targetURL": "https://help.tver.jp/hc/ja/articles/62991658232217",
            "thumbnailPath": "",
            "thumbnailURL": "",
            "title": "TVer IDのログイン時に「メールアドレス認証」「パスワード再設定」が求められる場合について",
            "updatedAt": 1791447125
        },
        "tags": [],
        "useFavoritedFlag": false
    }

</details>

### 最新のお知らせ

`GET https://contents-api.tver.jp/contents/api/v1/news/latest`

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

    {
        "news": {
            "id": 1337,
            "label": "お知らせ",
            "open_at": "2026-10-08T08:00:00Z",
            "title": "TVer IDのログイン時に「メールアドレス認証」「パスワード再設定」が求められる場合について",
            "updated_at": "2026-10-08T08:12:05Z"
        }
    }

</details>

### 検索画面(フロア)の構成

`GET https://contents-api.tver.jp/contents/api/v1/page/search`

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

    {
        "floor": {
            "sections": [
                {
                    "items": [
                        {
                            "title": "新着",
                            "transition": {
                                "page_id": "newer",
                                "transition_id": "newer"
                            }
                        }
                    ],
                    "section_id": "purpose-search-section",
                    "section_template_id": "purpose-search-section",
                    "title": "目的から探す",
                    "tracking": {
                        "key": "eyJzZWN0aW9uX2lkIjoicHVycG9zZS1zZWFyY2gtc2VjdGlvbiJ9"
                    }
                }
            ]
        },
        "page_id": "search",
        "tracking": {
            "imp_enabled": true,
            "key": "search",
            "request_id": "req_31b61ffd-959b-4d9c-b23f-00146da09658"
        }
    }

</details>

### 特別ライブの一覧ページ

`GET https://contents-api.tver.jp/contents/api/v1/page/special_live`

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

    {
        "floor": {
            "sections": [
                {
                    "items": [
                        {
                            "broadcast_provider_id": "ntvsp",
                            "caption": "10/25(日) 11:45 日テレ",
                            "id": "le9kaejdr6",
                            "image_path": "/images/content/thumbnail/live/xlarge/le9kaejdr6.jpg?v=4cfd254a",
                            "item_type": "special_live",
                            "live_status": "before",
                            "share": {
                                "text": "スターツスポーツスペシャル　第44回　全日本大学女子駅伝\n#TVer",
                                "url": "https://tver.jp/live/special/le9kaejdr6?utm_medium=share"
                            },
                            "start_at": "2026-10-25T02:45:00Z",
                            "subtitle": "スターツスポーツスペシャル　第44回　全日本大学女子駅伝",
                            "svods": [],
                            "thumbnail_labels": [
                                {
                                    "kind": "live_before",
                                    "label": "配信予定"
                                }
                            ],
                            "title": "スターツスポーツスペシャル　第44回　全日本大学女子駅伝",
                            "tracking": {
                                "key": "eyJzZWN0aW9uX2lkIjoibGl2ZS1lcGlzb2RlLXNjaGVkdWxlLXNlY3Rpb24ifQ==:0"
                            },
                            "video_tags": []
                        }
                    ],
                    "section_id": "live-episode-schedule-section",
                    "section_template_id": "content-rail",
                    "title": "配信予定",
                    "tracking": {
                        "key": "eyJzZWN0aW9uX2lkIjoibGl2ZS1lcGlzb2RlLXNjaGVkdWxlLXNlY3Rpb24ifQ=="
                    },
                    "transition": {
                        "page_id": "splive_list",
                        "transition_id": "splive_list",
                        "type": "scheduled"
                    }
                }
            ]
        },
        "hero": {
            "sections": [
                {
                    "section_id": "special-live-header-section",
                    "section_template_id": "navigation-bar",
                    "title": "ライブ",
                    "tracking": {
                        "key": "eyJzZWN0aW9uX2lkIjoic3BlY2lhbC1saXZlLWhlYWRlci1zZWN0aW9uIn0="
                    }
                }
            ]
        },
        "page_id": "splive_top",
        "tracking": {
            "imp_enabled": true,
            "key": "splive_top",
            "request_id": "req_1f7dde29-12c5-459e-b21c-8615e96a1965"
        }
    }

</details>

### 特集サブのコンテンツ

`GET https://contents-api.tver.jp/contents/api/v1/specials/{特集メインID}/contents/{特集サブID}`

<details>
<summary>レスポンス例はこちら</summary>

配列は先頭の1要素のみ、長い文字列は省略して掲載しています。

    {
        "contents": {
            "content": {
                "contents": [
                    {
                        "content": {
                            "allow_platforms": [
                                "android"
                            ],
                            "dvr": {
                                "allow_platforms": [],
                                "end_at": 0,
                                "is_dvr": false,
                                "start_at": 0
                            },
                            "end_at": 1792940340,
                            "episode_cc": "",
                            "id": "letj1u5ij1",
                            "is_dvr_now": false,
                            "is_nhk_content": false,
                            "live_type": 2,
                            "onair_end_at": 1792940340,
                            "onair_start_at": 1792917900,
                            "series_title": "SMBC日本シリーズ2026",
                            "start_at": 1792917000,
                            "thumbnail_path": "/images/content/thumbnail/live/xlarge/letj1u5ij1.jpg?v=3ecc656f",
                            "title": "第2戦「ＤｅＮＡｖｓソフトバンク」",
                            "version": 16
                        },
                        "favorite_count": 131599,
                        "type": "live"
                    }
                ],
                "id": "niseries-all",
                "label": "SMBC 日本シリーズ 2026",
                "special_main_id": "nipponseries",
                "special_main_title": "SMBC 日本シリーズ 2026",
                "thumbnail_path": "/images/content/thumbnail/special/xlarge/niseries-all.jpg?v=5696b757",
                "title": "SMBC 日本シリーズ 2026",
                "version": 6
            },
            "type": "special"
        },
        "sort_key": "recommend"
    }

</details>

## 未確認のAPI(Webサイトの実装に存在するもの)

次のパスはWebサイトのJavaScriptに存在しますが、有効な引数が特定できておらず、レスポンスは確認できていません。ルート自体は存在すると思われます(「見つかりません」は該当IDなしの応答)。

| パス | 状況 |
| --- | --- |
| `v1/pages/{page_id}` | ページ構成(Webの実装に存在)。主要な`page_id`は未特定(`newer`、`drama`など複数を試行しましたが見つかりませんでした) |
| `v1/channels/{url_key}` | チャンネル(局)ページ。`ex`、`tx`などは見つかりませんでした(`url_key`の形式が未特定) |
| `v1/realtime_episodes/{id}、v1/page/realtime_episodes/{id}` | リアルタイム配信エピソード。ダミーIDでは見つかりませんでした |
| `v1/live_episodes/{id}` | ライブエピソード。ダミーIDでは見つかりませんでした |
| `v1/page/special_live/list` | パラメータ不足のエラー(必要なパラメータが未特定) |
| `v1/special_main_share/{code}、v1/special_main_share/{id}/contents` | 特集のシェア用。シェアコードの形式が不正というエラー |

関連: ユーザー情報系のAPIは[[User APIリファレンス]]を参照してください。
