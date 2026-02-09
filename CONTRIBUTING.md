# Zenn 記事・書籍の投稿手順

## 📋 前提条件

- ✅ Zenn CLIがインストール済み（`package.json`に含まれている）
- ✅ GitHubリポジトリがZennと連携済み
- ✅ GitLabからGitHubへの自動ミラーリング設定済み

## 🆕 新しい記事を作成

### 1. 記事ファイルを作成

```bash
npm run new:article
# または
npx zenn-cli new:article
```

これで `articles/` ディレクトリに新しいMarkdownファイルが作成されます。

### 2. スラッグ（URL）を指定したい場合

```bash
npx zenn-cli new:article --slug my-awesome-article
```

`articles/my-awesome-article.md` が作成されます。

### 3. フロントマターを編集

作成されたファイルの先頭にあるYAML部分を編集：

```yaml
---
title: "記事のタイトル"
emoji: "📝"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["zenn", "markdown"]
published: false # true にすると公開
---
```

### 4. 本文を執筆

フロントマター以下にMarkdownで記事を執筆します。

---

## 📚 新しい書籍を作成

### 1. 書籍のディレクトリを作成

```bash
npm run new:book
# または
npx zenn-cli new:book --slug my-book
```

`books/my-book/` ディレクトリが作成されます。

### 2. config.yamlを編集

```yaml
title: "書籍のタイトル"
summary: "書籍の説明"
topics: ["zenn", "book"]
published: false
price: 0 # 無料 or 200/500/1000/1500/2000/5000
```

### 3. 章ファイルを作成

```bash
cd books/my-book/
touch 01-introduction.md
touch 02-chapter-two.md
```

### 4. config.yamlに章の順序を指定

```yaml
chapters:
  - 01-introduction
  - 02-chapter-two
```

### 5. 各章を執筆

```markdown
---
title: "章のタイトル"
free: true # 無料公開する章は true
---

章の本文をここに書きます。
```

---

## 👀 プレビュー

### ローカルでプレビュー

```bash
npm run preview
# または
npx zenn-cli preview
```

ブラウザで `http://localhost:8000` を開くと、執筆中の記事・書籍をプレビューできます。

---

## 🚀 公開手順

### 1. フロントマターで公開設定

**記事の場合**:
```yaml
published: true
```

**書籍の場合** (`config.yaml`):
```yaml
published: true
```

### 2. Gitにコミット

```bash
git add articles/my-article.md
# または
git add books/my-book/

git commit -m "Add new article: タイトル"
```

### 3. GitLabにpush

```bash
git push origin main
```

### 4. 自動ミラーリング

GitLab CI が自動的にGitHubへミラーリングします（`.gitlab-ci.yml`で設定済み）。

### 5. Zennで確認

数分後、[Zennのダッシュボード](https://zenn.dev/dashboard)で記事・書籍が反映されます。

---

## 📝 執筆のワークフロー

### 推奨フロー

1. **ブランチを作成**
   ```bash
   git checkout -b feature/article-name
   ```

2. **記事を作成・執筆**
   ```bash
   npx zenn-cli new:article --slug article-name
   # 執筆...
   ```

3. **プレビューで確認**
   ```bash
   npm run preview
   ```

4. **コミット・push**
   ```bash
   git add articles/article-name.md
   git commit -m "Add article: タイトル"
   git push origin feature/article-name
   ```

5. **マージリクエスト（任意）**
   - GitLabでMRを作成
   - レビュー後、mainにマージ

6. **公開**
   - `published: true` に変更
   - mainブランチにマージ
   - 自動的にGitHub → Zennへ反映

---

## 🔧 便利なコマンド

### 記事一覧を表示

```bash
npx zenn-cli list:articles
```

### 書籍一覧を表示

```bash
npx zenn-cli list:books
```

### Zenn CLIのバージョン確認

```bash
npx zenn-cli --version
```

### Zenn CLIのヘルプ

```bash
npx zenn-cli --help
```

---

## 📂 ディレクトリ構造

```
.
├── articles/              # 記事（Markdown）
│   ├── article-1.md
│   └── article-2.md
├── books/                 # 書籍
│   ├── book-1/
│   │   ├── config.yaml
│   │   ├── cover.png（任意）
│   │   ├── 01-intro.md
│   │   └── 02-chapter.md
│   └── book-2/
├── package.json           # Zenn CLI設定
├── .gitignore
└── README.md
```

---

## ⚠️ 注意事項

### 記事のslug（ファイル名）

- 12〜50文字
- 英小文字、数字、ハイフン（`-`）のみ
- 例: `my-first-article`

### 書籍のslug（ディレクトリ名）

- 記事と同じルール

### 公開前のチェックリスト

- [ ] タイトルが適切か
- [ ] トピックス（topics）が設定されているか
- [ ] 誤字脱字がないか
- [ ] プレビューで表示を確認したか
- [ ] `published: true` に設定したか

### 画像の配置

画像は以下のいずれかの方法で配置：

1. **外部ホスティング**（推奨）
   - Imgur、Gyazoなど
   - URLを記事に埋め込む

2. **GitHubリポジトリ**
   - `images/` ディレクトリに配置
   - 相対パスで参照

---

## 🔗 参考リンク

- [Zenn CLIガイド](https://zenn.dev/zenn/articles/zenn-cli-guide)
- [Zenn Markdown記法](https://zenn.dev/zenn/articles/markdown-guide)
- [Zennのダッシュボード](https://zenn.dev/dashboard)

---

## 💡 Tips

### 下書き保存

`published: false` のままGitにpushすれば、Zenn上では下書きとして保存されます。

### 記事のURL

公開後のURLは以下の形式になります：
```
https://zenn.dev/ユーザー名/articles/スラッグ名
```

### 書籍のURL

```
https://zenn.dev/ユーザー名/books/スラッグ名
```

### ローカルプレビューが見れない場合

```bash
# プロセスを確認
lsof -i :8000

# プロセスを終了
kill -9 <PID>

# 再度プレビュー起動
npm run preview
```
