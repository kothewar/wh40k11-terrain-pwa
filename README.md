# Warhammer 40,000 11版 地形判定 PWA

Warhammer 40,000 11版の地形・隠密状態（Hidden）・遮蔽物ボーナス（Benefit of Cover）を判定する非公式ツールのPWA版です。
基準は11版 Core Rules §13＋2026-12-09公式Update Log。公式ルールが優先します。

## ファイル構成

```
index.html            判定ツール本体（判定チャート＋対話判定）
manifest.webmanifest  PWAマニフェスト
sw.js                 service worker（オフラインキャッシュ）
icons/icon-192.png    アイコン 192×192
icons/icon-512.png    アイコン 512×512
README.md             このファイル
```

すべてのパスは相対パスなので、ドメイン直下でもサブパス（例: GitHub Pagesのプロジェクトサイト）でもそのまま動きます。
PWAとしてインストール／オフライン動作させるには、HTTPSで配信する必要があります（localhostは例外で可）。

## ローカルで確認する

```sh
cd wh40k11-terrain-pwa
python3 -m http.server 8000
# ブラウザで http://localhost:8000/ を開く
```

## デプロイ手順

### GitHub Pages

1. GitHubにリポジトリを作成する（例: `wh40k11-terrain-pwa`）。
2. このフォルダの中身（`index.html`、`manifest.webmanifest`、`sw.js`、`icons/`）をリポジトリのルートにpushする。
3. リポジトリの **Settings → Pages** を開く。
4. **Build and deployment → Source** を「Deploy from a branch」にする。
5. Branchに `main`、フォルダに `/ (root)` を選んで保存する。
6. 数分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で公開される。

### Render Static Site

1. [Render](https://render.com/) のダッシュボードで **New → Static Site** を選ぶ。
2. GitHubリポジトリ（上記と同じものでよい）を接続する。
3. 設定は次のとおりにする。
   - **Build Command**: 空欄のまま（ビルド不要）。空欄にできない場合は `echo ok` と入れる。
   - **Publish Directory**: `.`（リポジトリのルート）。このフォルダをサブフォルダとして置いた場合はそのパス（例: `wh40k11-terrain-pwa`）を指定する。
4. **Create Static Site** を押すと、`https://<サービス名>.onrender.com/` で公開される。

## スマホのホーム画面に追加する

### iPhone（Safari）

1. Safariで公開URLを開く。
2. 画面下（または上）の共有ボタン（四角に上矢印）をタップする。
3. 「ホーム画面に追加」を選ぶ。
4. 名前（「40k11地形判定」）を確認して「追加」をタップする。
5. ホーム画面のアイコンから開くと、全画面（standalone）で起動する。

※ iPhoneではChrome等の他ブラウザからホーム画面追加してもPWAとして起動しない場合があるため、Safariを使うこと。

### Android（Chrome）

1. Chromeで公開URLを開く。
2. インストールを促すバナーが出たら「インストール」をタップする。
3. バナーが出ない場合は、右上のメニュー（︙）から「アプリをインストール」または「ホーム画面に追加」を選ぶ。
4. ホーム画面のアイコンから開くと、全画面（standalone）で起動する。

一度開いておけば、service workerが本体とアイコンをキャッシュするので、電波の悪い場所やオフラインでも開けます。

## 更新するとき

1. `index.html` などを書き換える。
2. `sw.js` の `CACHE_NAME` のバージョンを上げる（例: `wh40k11-terrain-v1` → `wh40k11-terrain-v2`）。古いキャッシュは自動で削除されます。
3. 再デプロイ（push）する。ページ遷移はネットワーク優先なので、オンラインで開き直せば最新版が表示されます。

## 注意

- 非公式ツールです。Games WorkshopおよびWarhammer 40,000とは関係ありません。
- 判定に迷う場合は公式ルール（Core Rulesと最新のUpdate Log）が優先します。
- フォントはGoogle Fontsから読み込みます。オフライン時は端末のシステムフォントで表示されます（判定機能には影響しません）。
