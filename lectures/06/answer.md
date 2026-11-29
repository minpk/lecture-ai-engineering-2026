# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：mcp_servers.jsonに3つのMCPサーバが登録されている状態だが、質問によってどのサーバに問い合わせるべきかはどのように判断しているのだろうか？AWSに関する質問を投げたとき、glossaryとfetchへの問い合わせは実行されているのかいないのか、わからなかった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：自身のローカルPCにインストールしているcodex cliにawsのMCPサーバを登録した。
    - 登録はgit bashで`codex mcp add aws-knowledge --url https://knowledge-mcp.global.api.aws
`で実施
    - ~/.codex/config.tomlに以下が追記されたことを確認した。
    ```~/.codex/config.toml
    [mcp_servers.aws-knowledge]
    url = "https://knowledge-mcp.global.api.aws"
    ```
    - codexデスクトップアプリの設定画面にて、aws knowledgeというmcpサーバが登録されていることを確認した。
- 結果：AWSのサービスを調べるだけなら上記のMCPサーバの登録でよいが、リソースを操作する場合は異なるMCPサーバを登録する必要がある。その場合は以下を追記する。
```~/.codex/config.toml
[mcp_servers.aws_api]
command = "uvx"
args = ["--from", "awslabs.aws-api-mcp-server@latest", "awslabs.aws-api-mcp-server.exe"]

[mcp_servers.aws_api.env]
AWS_REGION = "ap-northeast-1"
AWS_PROFILE = "default"
```
- 気づき・疑問：このとき、AWS CLIの認証設定が済んでいて、uvxコマンドが使えることが必要。コマンドが実行できる権限になっているか、設定をする必要がある。

