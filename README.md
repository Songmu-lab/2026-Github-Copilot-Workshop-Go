# GitHub Copilot ワークショップ（Go）

演習の手順は講師からの配布 URL を参照してください。

## 開発環境の準備

デスクトップ版を使う場合は、演習前に [VS Code を最新の安定版に更新](https://code.visualstudio.com/docs/enterprise/updates)してください。内蔵の更新機能を使う場合は `Check for Updates`、パッケージマネージャーでインストールした場合はその更新コマンドを使います。Codespaces のブラウザー版では GitHub が配信する Stable 版を使います。

GitHub Codespaces でこのリポジトリを開くか、Docker が動作する環境で VS Code の [Dev Containers 拡張機能](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)を使い、`Dev Containers: Reopen in Container` を実行してください。既存の環境に設定変更を反映する場合はコンテナを再ビルドしてください。再ビルドでは VS Code 本体は更新されません。

コンテナには Go 1.27 系、Node.js 26 LTS、GitHub CLI、GitHub Copilot CLI が入ります。ターミナルで演習ディレクトリに移動し、ツールを確認してください。

```sh
cd pomodoro
go version
node --version
gh --version
copilot --version
```

イメージ内の Go が演習の推奨ツールチェーンより古い場合、演習ディレクトリで初めて Go コマンドを実行したときに新しいツールチェーンがダウンロードされます。VS Code で GitHub MCP Server を使う場合は、ワークスペースの MCP 設定を確認し、求められたら GitHub にサインインしてください。
