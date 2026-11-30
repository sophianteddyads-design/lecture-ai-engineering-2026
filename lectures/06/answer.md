# 第6回 解答

## 演習

- STEP 1 のツールの名前：`glossary_search_glossary`（サーバー名 `glossary` ＋ `_` ＋ 関数名 `search_glossary`）。`[server] glossary: コマンドで起動（uv run python -m app.mcp_server）` と表示され、モデルに見えているツールは1個だった。説明文と引数は、第3回に関数を直接登録したときと同じだった。
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`（入力 715 tokens／出力 135 tokens／モデル応答 2回）
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`（入力 2,232 tokens／出力 114 tokens／モデル応答 2回）
- STEP 4 の [tool call]：`[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})` と `[tool call]   aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets overview', 'topics': ['general']})` の2回（入力 11,160 tokens／出力 157 tokens／モデル応答 3回）
- 気づき・疑問：
  - 設定ファイルにサーバーを書き足すだけで、エージェントのコードを変えずにツールが増えた。`command` があるものは自分の環境で起動し、`url` があるものは外部のサーバーに接続していた。
  - STEP 3 で返ってきたページの冒頭は「Documentation Index」で、サイトのトップページそのものではなく、ドキュメントの目次が取得されていた可能性がある。要約の元になった内容を、tool return で確かめる必要がある。
  - STEP 4 では、日本語で1回検索したあと、英語の検索語でもう1回検索していた。AWS のツールの説明文が英語なので、英語のほうが当たりやすいと判断した可能性がある。そのぶんモデル応答が3回、入力が 11,160 tokens に増えた。
  - STEP 4 の回答の最後に「関連する回：第1回（または講座内でS3を扱う回）」と付いた。指示文の「回答の最後に関係する回を示す」に従い、講座と関係ない質問にも無理に回を付けている。外部のツールを足すと、講座用に書いた指示文と合わない場面が出る。

## 宿題

- 取り組んだレベル：基礎
- やったこと：サーバー側の app/mcp_server.py の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行書き足し、用語集サーバーから get_lecture_summary を公開した。エージェント側（app/mcp_agent.py）は変えていない。`git status` で変更が出たのは、mcp_server.py と、演習の STEP 3・4 で書き足した app/mcp_servers.json の2つで、mcp_agent.py は変わっていないことを確かめた。同じ質問「第2回では何を学びますか？」を、変更前と変更後に `--trace` 付きで実行して比べた。
- 結果：
  - `--list-tools` のツールは7個から8個になり、`[glossary_get_lecture_summary]` が増えた（glossary 2個、fetch 1個、aws 5個）。
  - `uv run pytest -q` は 21 passed。

| 項目 | 変更前 | 変更後 |
|---|---|---|
| ツール呼び出し | `glossary_search_glossary({'query': '第2回'})` | `glossary_get_lecture_summary({'lecture': 2})` |
| ツールが返した内容 | LoRA など、第2回で扱う用語の定義 | 第2回の要点（data/lectures/02.md：ねらい・要点・演習） |
| 回答 | 「LoRA や QLoRA などの PEFT について学ぶ」と、用語の説明だけ | 「ファインチューニングと LoRA」として、事前学習とファインチューニングの違い（向く場面・向かない場面）、SFT、PEFT と LoRA、Colab での LoRA 学習の演習を挙げた |
| 入力／出力トークン | 5,487／137 | 5,942／197 |
| モデル応答 | 2回 | 2回 |

- 気づき・疑問：
  - エージェントは起動するたびにサーバーへツールの一覧を問い合わせるので、サーバー側を1行変えるだけで、エージェント側を変えずに新しいツールが使えた。ツールを作る側と使う側を分けられるという、MCP の利点を実感した。
  - 変更前は、回の要点を返すツールが無いので、モデルは用語集を「第2回」で検索して代わりにしていた。返ってくるのは個々の用語の定義だけで、事前学習とファインチューニングの違い、SFT、演習の内容など、回の全体像が抜け落ちていた。ツールが無いときも、モデルは手持ちのツールでそれらしく答えてしまうので、答えの根拠を trace で確かめる必要がある。
  - 変更後は、引数が文字列 `'第2回'` から整数 `2` に変わった。モデルはツールの名前・説明文・引数の型を見て、質問に合うツールと引数を選び直している。
  - ツールが8個に増え、AWS のツールの説明文は長い英文なので、毎回の入力トークンが増えている。使わないサーバーも設定に入れたままにすると、すべての質問で費用がかかる点が気になった。