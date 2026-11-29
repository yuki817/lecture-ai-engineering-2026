# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： `glossary_search_glossary`
- STEP 2 の [tool call]： `glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]： `fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]： `aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})`, `aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning Amazon S3'})`
- 気づき・疑問：
  - MCPサーバーを設定するだけで、エージェントに追加のツールを提供できた。
  - ツール名にはサーバー名が含まれるため、複数サーバーのMCPを追加しても区別しやすい。
  - MCPサーバーを利用する方法は、自作する、公開されているものを取得する、外部のサーバーにアクセスする、の3通りある。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：Claude CodeとCodexのMCPサーバーの設定方法を調査した（調査日：2026年11月29日）
  - [Claude Code](https://code.claude.com/docs/en/mcp)
  - [Codex](https://learn.chatgpt.com/docs/extend/mcp)
- 結果：
  - Claude Codeは演習と同じJSON形式を使用しているが、通信方式をtypeで明示できる。
  - CodexはTOML形式を使用しているが、command、args、urlといった設定項目は演習と共通している。
  - Claude CodeとCodexでは、設定ファイルを直接編集するだけでなく、CLIのコマンドでもMCPサーバーを追加できる。

| 比較項目 | 演習 | Claude Code | Codex |
|---|---|---|---|
| 設定形式 | JSON | JSON | TOML |
| 設定ファイル | app/mcp_servers.json | .mcp.json、~/.claude.json | .codex/config.toml、~/.codex/config.toml |
| コマンドで起動する方法 | command、args | type: stdio、command、args | command、args |
| URLで接続する方法 | url | type: http、url | url |
| 有効になる範囲 | 設定を読み込むエージェント | プロジェクト単位（ローカル、チーム共有）、ユーザー単位 | プロジェクト単位、ユーザー単位 |
| CLIで追加する方法 | なし | claude mcp add | codex mcp add |

- 気づき・疑問：
  - Claude CodeとCodexでも、公開されているMCPサーバーをローカル環境で起動する方法と、外部で稼働しているMCPサーバーに接続する方法がある。
  - MCPは共通規格だが、設定ファイルの形式や保存場所、設定項目はエージェントによって異なる。
  - 設定形式は異なるものの、command、args、url などの基本的な設定項目は共通している。
  - 実際のAI開発ツールでは、MCPサーバーの設定範囲を選択できる。個人で利用するツールと、プロジェクト内でチームメンバーと共有するツールを分けて管理できる点が便利だと感じた。
  - MCPの通信規格だけでなく、設定ファイルの形式も共通化されれば、異なるエージェント間で設定を移行しやすくなるのではないかと感じた。
