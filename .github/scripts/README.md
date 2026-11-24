# スクリプト・ワークフロー 開発者向け情報

## リポジトリ構成

```
.github/
├── scripts/
│   ├── generate_index.py       # GitHub Pages用コンテンツ生成スクリプト
│   ├── index_template.html     # HTMLテンプレート
│   ├── diagram_scripts.html    # 図（.mmd）のページ専用の表示スクリプト
│   └── pages/
│       ├── index.md            # トップページコンテンツ
│       ├── favicon.ico
│       ├── ogp.png             # OGP画像
│       └── google4123a069949cdebd.html  # Google Search Console 所有権確認ファイル
└── workflows/
    ├── pages.yml               # GitHub Pagesへの公開ワークフロー
    └── release-archive.yml     # Zipアーカイブ生成ワークフロー

```

ビルド時に生成される公開サイト（`pages/`）の主な構成は以下のとおりです。

```
pages/
├── index.html              # トップページ（index.md から生成）
├── sitemap.xml             # generate_index.py が生成
├── robots.txt              # generate_index.py が生成
├── google*.html            # 所有権確認ファイル（scripts/pages/ からそのまま配置）
├── assets/
│   └── vendor/             # ワークフローが npm から取得して配置するライブラリ
│       ├── mermaid.min.js
│       ├── svg-pan-zoom.min.js
│       ├── LICENSE-mermaid.txt
│       ├── LICENSE-svg-pan-zoom.txt
│       └── VERSIONS.txt    # 実際に取得したバージョンの記録
└── {version}/              # 各リリースのコンテンツ
```

## generate_index.py の処理概要

以下の処理をまとめて行います。

### 1. トップページ生成
`pages/index.md`を処理してトップページの`index.html`を生成します。
`index.md`にはバージョン一覧を挿入するプレースホルダ`<!-- FILE_LIST -->`が含まれており、後述のバージョン一覧リンクが埋め込まれます。

### 2. リリースバージョンの展開
Gitのタグ（`v*`形式）からリリースを取得し、トップページにはタグの作成日付順に並べることで、バージョン一覧は新しい順に表示されます。

なお、メジャーバージョン1（`v1.*`）はインデックスに含まれません。
これらのリリースはGitHubリポジトリのReleasesから引き続き取得可能です。

### 3. バージョンごとのindex.html生成
各バージョンフォルダ内の`README.md`をもとに、各フォルダの`index.html`を生成します。
`index.html`にはフォルダ内のコンテンツ一覧とリンクが含まれます（ディレクトリリスト風）。

`pages/assets/`配下はライブラリ置き場のため、ページ生成・ファイル一覧・サイトマップの対象外です。
また、トップページの一覧には所有権確認ファイル（`google*.html`）や`robots.txt`・`sitemap.xml`などは表示されません。

### 4. Mermaidファイルのビジュアライズ
`.mmd`ファイルが含まれる場合、Mermaid.jsで可視化されるHTML（`{ファイル名}.html`）を生成します。
ファイル一覧では`.mmd`ファイルにプレビューへのリンクが付きます。

図の表示に必要なスクリプトは`diagram_scripts.html`に切り出しており、**`.mmd`由来のページにだけ**テンプレートの`{diagram_scripts}`へ挿入されます。
通常の`index.html`には図のスクリプトが含まれないため、生成されるファイルが小さくなります。

- Mermaid / svg-pan-zoom は外部CDNから読み込まず、自サイトの`assets/vendor/`から`<script src>`で読み込みます。別ファイルとして配信されるため、ブラウザのキャッシュが効きます。
- `diagram_scripts.html`内の`__VENDOR__`は、生成時に各ページから`assets/vendor`への相対パスに置き換えられます（ローカルでファイルを開いた場合も動作させるため）。
- `diagram_scripts.html`は`str.format()`を通さないため、中身は通常のJavaScriptとして記述できます（波括弧の二重化は不要）。
- `assets/vendor/`に`mermaid.min.js`または`svg-pan-zoom.min.js`が存在しない場合、警告を表示します（その場合、図のページは表示されません）。ローカルで実行する場合は、ワークフローと同様にライブラリを`pages/assets/vendor/`へ配置してください。

### 5. sitemap.xml・robots.txtの生成
`pages/sitemap.xml`を生成します。最新バージョンほど高い優先度（priority）が設定されます。
あわせて`pages/robots.txt`を生成し、全クロールの許可とサイトマップの場所を通知します。

```
User-agent: *
Allow: /

Sitemap: https://gif.digital.go.jp/sitemap.xml
```

## Google Search Console

ドメインの所有権確認のため、`pages/google4123a069949cdebd.html`をサイトのルートに配置しています。
Search Consoleでの確認に必要なため、削除・リネームしないでください。

## バージョン番号の方針

バージョン2系には`2.01`のようなバージョンが存在します。以後、セマンティックバージョニング（`MAJOR.MINOR.PATCH`）に準拠してください。

## ワークフロー

### pages.yml（ビルド・デプロイ）

`workflow_dispatch`による手動実行のみ対応しています。実行時に`publish_pages`オプションを選択できます。

| `publish_pages` | 動作 |
|---|---|
| `false`（デフォルト） | ビルドのみ。成果物を`gif-site-{実行番号}`としてArtifactsに1日間保存 |
| `true` | ビルド後にGitHub Pagesへデプロイ |

成果物を公開前にダウンロードしてローカルで確認してからデプロイすることが推奨されます。
ビルド処理の概要は以下のとおりです。

1. `pages/`に`.github/scripts/pages/`の内容（`index.md`・`favicon.ico`・`ogp.png`・`google*.html`）を展開
2. `v*`形式のタグからメジャーバージョン2以降のコンテンツを`pages/{version}/`に展開（`.github`フォルダは除外）
3. 図の表示に使うライブラリ（Mermaid / svg-pan-zoom）をnpmで取得し、`pages/assets/vendor/`に配置（ライセンスファイルと`VERSIONS.txt`も出力）
4. Pythonの`markdown`ライブラリをインストール
5. `generate_index.py`を実行してHTML・`sitemap.xml`・`robots.txt`を生成

#### ライブラリのバージョン管理

ライブラリのバージョンは`pages.yml`の「Vendor diagram libraries (self-hosted)」ステップの環境変数で固定しています。

| 環境変数 | ライブラリ |
|---|---|
| `MERMAID_VERSION` | mermaid |
| `SVG_PAN_ZOOM_VERSION` | svg-pan-zoom |

更新する場合はこの値を変更し、experimentalリポジトリで図の表示を確認してください。
実際に取得されたバージョンはビルドログおよび`assets/vendor/VERSIONS.txt`で確認できます。

### release-archive.yml（Zipアーカイブ生成）

`v*`形式のタグが付いたリリース時に自動実行され、GitHubリリースのアーティファクトとして登録されます。
以下はアーカイブから除外されます。

- `.github/`
- 名前が`.`で始まるファイル・フォルダ（`.gitignore`、`.vscode/`などのdotファイル）。全階層が対象です

## HTMLテンプレート

`index_template.html`はPythonの`str.format()`構文を使用しています。
CSSブロックの`{`と`}`は`{{`と`}}`でエスケープされているため、VS CodeでCSSの警告が表示される場合があります。
`.vscode/settings.json`に以下を追加してください。

```json
{
  "css.validate": false,
  "html.validate.scripts": false,
  "html.validate.styles": false
}
```

テンプレートのプレースホルダは以下のとおりです。

| プレースホルダ | 内容 |
|---|---|
| `{meta_seo}` | SEO・OGPのメタタグ、`<title>` |
| `{older_banner}` | 旧バージョン閲覧時のバナー |
| `{body}` | 本文 |
| `{diagram_scripts}` | 図のページのみ`diagram_scripts.html`の内容（それ以外は空） |
