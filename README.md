# GitHub Copilot ワークショップ（Go）

演習の手順は講師からの配布 URL を参照してください。

## 開発環境の準備

GitHub Codespaces でこのリポジトリを開くか、Docker が動作する環境で VS Code の [Dev Containers 拡張機能](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)を使い、`Dev Containers: Reopen in Container` を実行してください。既存の環境に設定変更を反映する場合はコンテナを再ビルドしてください。

VS Code の拡張機能一覧に従って Go と GitHub Copilot をインストールし、コンテナには Go 1.27 系、Node.js 26 LTS、GitHub CLI、GitHub Copilot CLI を用意します。ターミナルで演習ディレクトリに移動し、ツールを確認してください。

```sh
cd pomodoro
go version
node --version
gh --version
copilot --version
```

イメージ内の Go が演習の推奨ツールチェーンより古い場合、演習ディレクトリで初めて Go コマンドを実行したときに新しいツールチェーンがダウンロードされます。VS Code で GitHub MCP Server を使う場合は、ワークスペースの MCP 設定を確認し、求められたら GitHub にサインインしてください。

VS Code 本体のバージョンはコンテナに含まれず、このリポジトリでも固定しません。デスクトップ版は VS Code の更新機能、Codespaces のブラウザー版は GitHub が提供する Stable 版を使用します。拡張機能もバージョンを固定せず、Marketplace の更新を利用します。
