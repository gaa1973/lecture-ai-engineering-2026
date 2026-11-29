# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：MCPのサーバー（用語集・fetch・AWS）を足すと、どれもエージェントから呼べた。AWSは1つ足しただけでツールが5個増え、数が多いと感じた。用語集は答えを出すためのもとだねで、MCPの機能ではない（MCPは、それを呼ぶためのつなぎ口）。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を1行足した。変更したファイルはこれだけで、エージェント側（`app/mcp_servers.json`・`app/mcp_agent.py`）は変えていない
- 結果：
  - ツール一覧：足す前は `glossary_` のツールが `glossary_search_glossary` の1個だけだった。足したあとは、ツールが7個から8個になり、`glossary_get_lecture_summary` が増えた
  - 質問「第2回では何を学びますか？」：`[tool call]` は `glossary_get_lecture_summary({'lecture': 2})`。`[tool return]` は第2回の要点ファイルの本文。回答は第2回のテーマ（ファインチューニングとLoRA）と演習の内容、末尾に「（関連する回：第2回）」
  - `[usage]`：入力 5,942・出力 200 tokens、モデル応答 2回
  - `uv run pytest -q`：21 passed
- 気づき・疑問：サーバー側にツールを足すと、クライアントは一覧を聞いて取ってくるので、クライアントを変えなくても使えた。公開するものとつなぐ先は設定で決まるが、設定を足すこと自体はAIにもできる。人が止められるかどうかは、MCPではなく、承認の仕組み（第3回の承認など）で決まると思った。
