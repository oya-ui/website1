# oya-ui — LaVoce 紹介サイト

東京大学アカペラバンドサークル **LaVoce** 向けの静的1ページサイトです。  
デザイン方針は親ディレクトリの `DESIGN.md`（jp-ui-contracts / base）と `jp-ui-contracts/recipes/` の日本語組版ルールを参照しています。

## ローカル確認

```bash
cd oya-ui
python3 -m http.server 8080
```

ブラウザで http://localhost:8080 を開く。

## Netlify でホスティング（Git 連携・自動デプロイ）

1. [Netlify](https://app.netlify.com/) にログイン。
2. **Add new site** → **Import an existing project**。
3. Git プロバイダーで **oya-ui 用リポジトリ** を接続（このフォルダをリポジトリのルートに push 済みであること）。
4. ビルド設定:
   - **Build command**: 空欄（または `exit 0`）
   - **Publish directory**: `.`（ドット1つ）
5. **Deploy site**。以降、`main`（または指定ブランチ）への push で自動デプロイ。

`netlify.toml` で `publish = "."` を指定済みです。

### モノレポの場合

リポジトリ全体のサブフォルダだけを公開するときは、Netlify の **Base directory** に `oya-ui` を設定し、**Publish directory** も `oya-ui` または `.`（base が oya-ui のとき）に合わせます。

## 内容の更新

主な文言は `index.html` を編集してください。代表者の個人名は掲載しない運用です。
