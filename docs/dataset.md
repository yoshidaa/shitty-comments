# 標本データ仕様 v0.1

data/cases.jsonl は1行1標本（UTF-8 JSON Lines）。対象はコメント単位を基本とするが、会話・対照例・逸話・未確認報告・合成例も採用する。related_idsで関係を表す。IDは永続、分類変更時も変えない。

| フィールド | 意味 |
|---|---|
| id | SC-001 等 |
| kind | comment / reply / episode / contrast / reported / synthetic |
| context | 元投稿・会話の文脈の匿名化要約 |
| utterance | 発言の匿名化要旨（逐語引用ではない） |
| source | chat_screenshot / chat_user_report / chat_example |
| status | candidate / borderline / contrast / insufficient |
| primary | taxonomy v0.2 の候補コード、または null |
| alternatives | 副候補コード |
| tags | 発言構造・ポジション等の暫定タグ |
| observation | 画像／報告から言えること |
| hypothesis | 発生機序の仮説。本人の心理の事実ではない |
| caveat | 反例、情報不足、妥当な解釈 |
| related_ids | 関連標本 |
| reaction | R0〜R5の観測または候補の時系列。空配列はなし／不明 |
| scores | 4軸、未評価はnull。実測値ではない |
| score_basis | chat_example のみ過去の例示スコア。未評価はnull |

本データは公開用に要約・匿名化した研究メモで、原資料に代わる証拠ではない。日付・固有名詞・アカウント・個人の健康情報・元投稿URLは必要最小限に抽象化。匿名化による文体・韻律・ニュアンスの損失あり。収集日時は原投稿日と異なり、一部は対話から正確に復元できないので今回は個別日付を入れていない。

分類は暫定注釈。candidateでも必ず悪質とは限らない。borderlineとcontrastは判定器の負例・難例として重要。原画像は公開リポジトリに置かない。追加時には元投稿とコメントを別に記録し、発話対象や前後関係を確認する。スクショ外の事実・引用の真偽は未検証とする。

データ検証：ID一意性、related_idsの参照整合、分類コードの整合、scoresの範囲、statusとnullの扱い。統計的な代表性・評価者一致は未検証。これは意図的に気になった事例の収集であり、SNS全体の発生割合や個人属性の推定には使えない。
