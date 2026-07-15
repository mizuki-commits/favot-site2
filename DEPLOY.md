# Vercel デプロイ手順（GitHub連携）

このフォルダは **ビルド不要の静的サイト** です。以下の手順で公開できます（約5分）。

## 1. GitHubにリポジトリを作る
1. https://github.com/new を開く
2. Repository name：例 `favot-site`（Public / Private どちらでも可）
3. 「Create repository」

## 2. このフォルダをアップロード
### 方法A：ブラウザだけで完結（Gitコマンド不要）
1. 作成したリポジトリ画面の「uploading an existing file」をクリック
2. この `favot-site` フォルダの**中身すべて**（index.html や assets フォルダなど）をドラッグ&ドロップ
3. 下の「Commit changes」

### 方法B：Gitコマンドを使う場合
```bash
cd favot-site
git init
git add .
git commit -m "FAVOT site"
git branch -M main
git remote add origin https://github.com/<あなたのユーザー名>/favot-site.git
git push -u origin main
```

## 3. Vercelと連携
1. https://vercel.com/new を開く（GitHubアカウントでログイン）
2. 「Import Git Repository」で今作った `favot-site` を選ぶ
3. 設定は**そのままでOK**（Framework Preset: Other / Build Command: 空 / Output: 空）
   - vercel.json を同梱済みなので自動で静的サイトとして配信されます
4. 「Deploy」

数十秒で `https://favot-site-xxxx.vercel.app` のようなURLが発行されます。
以後、GitHubにpush（またはブラウザでファイル編集）するたびに自動で再デプロイされます。

## 4. 公開後の確認・調整
- 問い合わせフォームは送信すると `regionalcommons@gmail.com` 宛のメール作成画面が開きます（反映済み）
- `privacy.html` は下書きです。公開前に内容を確定し、`<meta name="robots" content="noindex">` を外してください
- canonical URL は現在 `https://tekne.jp/favot/...` の仮値です。独自ドメインを設定したら、各HTMLの `<link rel="canonical">` を実URLに置換してください（Vercelの自動ドメインで運用する場合は必須ではありません）

## 独自ドメインを後で足す場合
Vercelのプロジェクト → Settings → Domains から追加できます。
