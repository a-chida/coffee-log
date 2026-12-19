# coffee-log

coffee-logは、淹れたコーヒーを記録するWebアプリです。

## 記録できること

- 試したコーヒー豆
- また使いたい、または調整したい抽出レシピ
- 抽出ごとのテイスティングノート

## 開発環境

`mise`によるランタイムと開発ツールのバージョン管理など、開発環境の方針は[AGENTS.md](AGENTS.md)を参照してください。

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

仕様書は`docs/`、アプリのソースコードは`src/`で管理する。以下は実装時に予定している構成です。

```text
coffee-log/
├── README.md                 # アプリ概要と開発環境
├── AGENTS.md                 # リポジトリで作業するときの指示
├── docs/
│   ├── spec.md               # 記録項目、画面の振る舞い、保存・復元の仕様
│   └── data-model.md         # データ項目、関連、バックアップJSONの形式
├── src/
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
│       └── deploy.yml        # GitHub Pagesへの公開
├── package.json
└── vite.config.ts
```
