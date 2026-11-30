# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]:aws_aws___search_documentation({'search_phrase': 'What is versioning in Amazon S3', 'topics': ['general']})
- 気づき・疑問：
/
## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：glossary_search_glossaryをmcp_server.pyに追加する
宿題の要略を聞く
- 結果：作ったglossary_search_glossaryを使って適切で簡単な説明を出した
......................                                                                               [100%]
22 passed in 4.51s
テストを全て通過した
- 気づき・疑問：glossary_search_glossaryがあることによってより適切で正確な回答を出してくれる。
