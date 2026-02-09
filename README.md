# Zenn Public Repository

このリポジトリは[Zenn](https://zenn.dev)で公開するコンテンツを管理しています。

## 📚 Books

### Obsidian Text Generator 実践ガイド

Obsidian Text Generatorプラグインの日本語実践ガイドです。公式ドキュメントを元に、日本語ユーザー向けに構成を最適化し、実例とTipsを豊富に追加しています。

- **目的**: 単純な翻訳ではなく、実践的なガイドを提供
- **対象読者**: Obsidianユーザー、AI活用に興味がある方
- **章数**: 全10章

## 🛠️ ローカル開発

### セットアップ

```bash
# 依存関係のインストール
npm install

# プレビューサーバーの起動
npm run preview
```

ブラウザで http://localhost:8000 を開くと、記事や本のプレビューが確認できます。

### 新しいコンテンツの作成

```bash
# 新しい記事を作成
npm run new:article

# 新しい本を作成
npm run new:book
```

詳細な執筆手順は [`CONTRIBUTING.md`](./CONTRIBUTING.md) をご覧ください。


## 🔄 リポジトリ構成

このリポジトリはGitLabで管理され、GitLab CIを通じてGitHubにミラーリングされています。

- **主リポジトリ**: GitLab (`gitlab.com/yui-dawn/zenn-public`)
- **ミラー**: GitHub (`github.com/yui-dawn/zenn-public`)
- **公開**: Zenn (GitHubリポジトリと連携)

### GitLab CI設定

GitHubへのミラーリングには以下のCI変数が必要です:

- `GITHUB_MIRROR_SSH_KEY`: GitHubリポジトリへのpush権限を持つSSH秘密鍵

## 📖 参考資料

- [Zenn CLIで本を管理する](https://zenn.dev/zenn/articles/zenn-cli-guide)
- [Zennの本の作り方](https://zenn.dev/zenn/articles/how-to-create-book)
- [Obsidian Text Generator公式ドキュメント](https://docs.text-gen.com/)

## 📝 ライセンス

MIT License
