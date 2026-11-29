# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：外部のMCPサーバーと自分で公開したmcp_server.pyはどの様に区別されているのかが難しかった． 

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：mcp_server.py にmake_quizを追加
- 結果：[tool call]   glossary_make_quiz({'lecture': 99})
[tool return] glossary_make_quiz -> 第99回の用語は用語集にありません。用意されている回: 1, 2, 3, 4, 6…
[usage] 入力 5,487 tokens / 出力 104 tokens / モデル応答 2 回
- 気づき・疑問：mcp_server.pyを変更しただけではmake_quizが正常に呼び出されなかったので mcp_agent.py の INSTRUCTIONS に
  - 確認問題や復習問題を求められたら make_quiz を使う。
を追加した．
