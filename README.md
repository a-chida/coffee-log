# coffee-log

coffee-logは、淹れたコーヒーを記録するWebアプリです。

## 記録できること

- 試したコーヒー豆
- また使いたい、または調整したい抽出レシピ
- 抽出ごとのテイスティングノート

## 開発環境

`mise`によるランタイムと開発ツールのバージョン管理など、開発環境の方針は[AGENTS.md](AGENTS.md)を参照してください。

### ローカルでの起動

`mise`をインストールした環境で、リポジトリのルートから次のコマンドを実行してください。
Node.jsのバージョンは[mise.toml](mise.toml)で指定しています。

```sh
mise install
mise exec -- npm ci
mise exec -- npm run dev
```

ブラウザでターミナルに表示されたURLを開きます。既定のURLは<http://localhost:5173>です。

### 型チェック・Lint・整形チェック・ビルド

ローカルでは次のコマンドで確認できます。GitHub ActionsのCIでも同じチェックを実行します。

```sh
mise exec -- npm run typecheck
mise exec -- npm run lint
mise exec -- npm run format:check
mise exec -- npm run build
```

整形を適用するには、`mise exec -- npm run format`を実行します。

### 技術スタック

- 公開先：GitHub Pages
- 利用形態：iPhoneのホーム画面から起動するPWA
- 言語：TypeScript
- UIライブラリ：React
- ビルドツール：Vite
- データ保存：コーヒー豆、抽出レシピ、テイスティングノートは、Dexieを使って端末内のIndexedDBに自動保存する。

### バックアップと復元

必要なときに記録をJSONファイルとして書き出し、そのファイルを読み込んで復元できるようにする。

### ディレクトリ構成

仕様書は`docs/`、アプリのソースコードは`src/`で管理します。ツリーには今後追加する予定のファイルとディレクトリも含めています。

```text
coffee-log/
├── README.md                 # アプリ概要と開発環境
├── AGENTS.md                 # リポジトリで作業するときの指示
├── docs/
│   ├── spec.md               # 記録項目、画面の振る舞い、保存・復元の仕様
│   └── data-model.md         # データ項目、関連、バックアップJSONの形式
├── src/
│   ├── main.tsx              # Reactアプリの起動
│   ├── App.tsx
│   ├── features/
│   │   ├── beans/            # コーヒー豆の一覧・編集
│   │   ├── recipes/          # 抽出レシピの一覧・編集
│   │   ├── tastings/         # テイスティングノートの一覧・編集
│   │   └── backup/           # JSONの書き出し・復元
│   └── db/                   # Dexieの定義とスキーマ移行
├── public/
│   └── icons/                # PWAのアイコン
├── .github/
│   └── workflows/
│       ├── ci.yml            # 型チェック、Lint、整形チェック、ビルド
│       └── deploy.yml        # GitHub Pagesへの公開
├── eslint.config.js
├── index.html
├── mise.toml
├── package-lock.json
├── package.json
├── tsconfig.json
└── vite.config.ts
```
