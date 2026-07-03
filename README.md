# jp-guide — 日記 → LINE 自動通知

`diary/` フォルダに日記（Markdown）が追加・更新されると、GitHub Actions がその内容を LINE に自動送信します。

## 仕組み

```
diary/YYYY-MM-DD.md を push
        │
        ▼
GitHub Actions (.github/workflows/diary-to-line.yml)
        │
        ▼
LINE Messaging API (push message)
        │
        ▼
あなたのLINEに日記の内容が届く 📖
```

※ 旧 LINE Notify は 2025年3月にサービス終了したため、LINE Messaging API を使用しています。

## セットアップ（初回のみ）

### 1. LINE公式アカウント（Messaging APIチャネル）を作成

1. [LINE Developers コンソール](https://developers.line.biz/console/) にLINEアカウントでログイン
2. プロバイダーを作成（名前は任意、例: `diary`）
3. 「Messaging API」チャネルを新規作成
4. 作成したチャネルの **Messaging API設定** タブで:
   - QRコードから、そのボットを自分のLINEに **友だち追加** する
   - 一番下の **チャネルアクセストークン（長期）** を「発行」してコピー
5. **チャネル基本設定** タブの一番下にある **あなたのユーザーID**（`U` で始まる文字列）をコピー

### 2. GitHubリポジトリにSecretsを登録

このリポジトリの **Settings → Secrets and variables → Actions → New repository secret** から、以下の2つを登録します。

| Secret名 | 値 |
|---|---|
| `LINE_CHANNEL_ACCESS_TOKEN` | 手順1-4でコピーしたチャネルアクセストークン |
| `LINE_USER_ID` | 手順1-5でコピーしたあなたのユーザーID（`U`で始まる） |

### 3. 動作テスト

**Actions** タブ → **Diary to LINE** → **Run workflow** を実行すると、`diary/` 内の最新の日記がLINEに送信されます。届けば設定完了です。

## 使い方

`diary/` フォルダに `YYYY-MM-DD.md` の形式でファイルを追加してpushするだけです。

```
diary/
  2026-07-03.md
  2026-07-04.md
```

pushすると、追加・更新された日記の内容が自動でLINEに届きます。

## 届かないときのチェックリスト

1. **Actionsタブでワークフローが実行されているか** — 実行されていない場合、日記が `diary/` 以外の場所にあるか、拡張子が `.md` でない可能性があります
2. **実行が赤く失敗していないか** — ログを開くとエラー理由が日本語で表示されます
   - `Secrets が未設定です` → 上記手順2を実施
   - `HTTP 401` → チャネルアクセストークンが間違っているか失効
   - `HTTP 400` → `LINE_USER_ID` が間違っている（`U`で始まる自分のIDか確認）
3. **ボットを友だち追加しているか / ブロックしていないか** — ブロック中はメッセージが届きません
