# Postiz セットアップ手順書（Instagram / Facebook / Threads / TikTok）

作成日: 2026-12-07 ／ 対象: Postiz v1.47.0（あなたのフォーク `riboncauan-star/postiz-app` の main）

> 凡例: 【事実】= Postizのコードや公式ドキュメントで確認済み ／ 【推測】= 一般的な知見による見込み。必ず実画面で確認してください。

---

## 0. 結論：進める順番

| 順番 | SNS | 必要な開発者アプリ | 自分のアカウントだけで使う場合 | 難易度 |
|---|---|---|---|---|
| 1 | **Facebook ページ** | Metaアプリ（A） | 審査なしで試せる見込み【推測】 | ★★ |
| 2 | **Instagram** | 同じMetaアプリ（A）を使い回す【事実】 | 同上 | ★★ |
| 3 | **Threads** | 別のThreads用アプリ（B）【事実：設定欄が別】 | 同上 | ★★ |
| 4 | **TikTok** | TikTokアプリ（C） | **審査前は「非公開投稿」しかできない**【事実】 | ★★★★ |

**Metaの3つ（Facebook / Instagram / Threads）を先に終わらせ、TikTokは最後にしてください。**

---

## 1. 事前に準備するもの

| もの | 内容 | 目安 |
|---|---|---|
| サーバー（VPS） | Docker が動く Linux サーバー。メモリ **4GB以上** を推奨【推測：Postiz本体＋DB＋Temporal＋Elasticsearchが同時に動くため】 | 月1,000〜2,000円前後【推測・要確認】 |
| 独自ドメイン | 例: `post.kazasu.jp`。**HTTPS 必須** | 年1,000〜3,000円前後【推測】 |
| Instagram | **プロアカウント（ビジネス or クリエイター）** にして、Facebookページと連携しておく | 無料 |
| Facebook | 投稿先の **Facebookページ** と、Meta開発者アカウント（developers.facebook.com） | 無料 |
| TikTok | TikTok開発者アカウント（developers.tiktok.com） | 無料 |

### なぜ HTTPS が必須か
- Postizの仕様では、URLが `https` でない場合、Instagram（単体版）などの認証を **外部の中継サイト（redirectmeto.com）経由** で行います【事実：コードで確認】。
- 外部サイトを経由するのはセキュリティ上おすすめしません。**最初から HTTPS のドメインで構築してください。**

---

## 2. Postiz の起動

### 2-1. 設定ファイルの書き換え
`docker-compose.yaml` の以下を変更します。`post.kazasu.jp` はあなたのドメインに置き換えてください。

```yaml
MAIN_URL: 'https://post.kazasu.jp'
FRONTEND_URL: 'https://post.kazasu.jp'
NEXT_PUBLIC_BACKEND_URL: 'https://post.kazasu.jp/api'
JWT_SECRET: '（ランダムな長い文字列。下のコマンドで作る）'
DISABLE_REGISTRATION: 'false'   # 最初のアカウント作成後に 'true' へ変更
```

ランダム文字列の作り方（サーバー上で実行）:

```bash
openssl rand -hex 32
```

**DBのパスワード** も初期値（`postiz-password`）から変更してください。変更箇所は2つで、`DATABASE_URL` の中と `POSTGRES_PASSWORD` です。両方を同じ値にします。

### 2-2. HTTPS の設定
- Caddy（自動でHTTPS証明書を取ってくれるソフト）を使い、`https://post.kazasu.jp` → `localhost:4007` へ転送するのが簡単です【推測：一般的な構成】。

### 2-3. 起動

```bash
docker compose up -d
```

`https://post.kazasu.jp` を開き、管理者アカウントを作成します。作成後、`DISABLE_REGISTRATION: 'true'` にして再起動します（他人が勝手に登録できないようにするため）。

### 2-4. セキュリティ（重要）
docker-compose はそのままだと、以下のポートも外部に公開されます。**サーバーのファイアウォールで外部からのアクセスを閉じてください。**

| ポート | 中身 | 対応 |
|---|---|---|
| 7233 | Temporal（裏側のジョブ管理） | 外部から遮断 |
| 8080 | Temporal 管理画面 | 外部から遮断 |
| 8969 | Spotlight（デバッグ用） | 外部から遮断。不要なら削除 |
| 4007 | Postiz 本体 | Caddy経由（443番）のみ許可 |

---

## 3. Meta アプリ（A）：Facebook ＋ Instagram

Postiz の Instagram は **Facebookアプリの ID/Secret を使い回す** 仕様です【事実：`instagram.provider.ts` が `FACEBOOK_APP_ID` を参照】。アプリは1つで済みます。

### 手順
1. developers.facebook.com で **アプリを作成** します（種類は「ビジネス」系）。
2. 「Facebookログイン for Business」を追加します。
3. **有効なOAuthリダイレクトURI** に次の2つを登録します【事実：コードで確認】。
   ```
   https://post.kazasu.jp/integrations/social/facebook
   https://post.kazasu.jp/integrations/social/instagram
   ```
4. 次の権限（スコープ）を追加します【事実：Postizが要求する一覧】。
   - Facebook: `pages_show_list` `business_management` `pages_manage_posts` `pages_manage_engagement` `pages_read_engagement` `read_insights`
   - Instagram: `instagram_basic` `instagram_content_publish` `instagram_manage_comments` `instagram_manage_insights`（＋上の pages 系）
5. アプリの「App ID」と「App Secret」を docker-compose に設定します。
   ```yaml
   FACEBOOK_APP_ID: 'xxxxxxxx'
   FACEBOOK_APP_SECRET: 'xxxxxxxx'
   ```

### 審査について
- **自分のアカウントだけで使う場合:** アプリを「開発モード」のままにして、自分をアプリの管理者に登録すれば、審査なしで使える見込みです【推測：Metaの一般的な仕様。実際に試して確認】。
- **お客さんのアカウントも扱う場合（運用代行）:** アプリレビュー（権限ごとの審査）と **ビジネス認証** が必要です。審査では操作画面の録画動画も提出します【事実：Postiz公式ドキュメントで言及】。

---

## 4. Threads アプリ（B）

Postiz では Threads 用の設定欄が別（`THREADS_APP_ID`）です【事実】。Meta 上で **「Threads API にアクセス」ユースケースのアプリを別に作る** のが確実です【推測寄り：Metaの画面で確認】。

### 手順
1. developers.facebook.com で新しいアプリを作り、ユースケース「Threads APIにアクセス」を選びます。
2. **リダイレクトURI** を登録します【事実】。
   ```
   https://post.kazasu.jp/integrations/social/threads
   ```
   アンインストール・削除用のコールバックURL欄が必須の場合は、同じURLで構いません【推測】。
3. 権限: `threads_basic` `threads_content_publish` `threads_manage_replies` `threads_manage_insights`【事実】
4. 自分のThreadsアカウントを「テスター」に追加し、Threads側で招待を承認します【推測：Metaの一般的な手順】。
5. docker-compose に設定します。
   ```yaml
   THREADS_APP_ID: 'xxxxxxxx'
   THREADS_APP_SECRET: 'xxxxxxxx'
   ```

---

## 5. TikTok アプリ（C）：最後に

### 必ず知っておくこと【事実：TikTok公式ドキュメント】
- 審査（監査）前のアプリでは、投稿は **「自分だけ見える（非公開）」に制限** されます。
- 審査前は **24時間あたり5ユーザーまで**、しかも投稿するアカウント自体を非公開に設定する必要があります。
- 一般公開の投稿を自動化するには、**TikTok の監査に通る必要があります**。

### 手順
1. developers.tiktok.com でアプリを作成し、**Login Kit** と **Content Posting API** を追加します。
2. **リダイレクトURI** を登録します【事実】。
   ```
   https://post.kazasu.jp/integrations/social/tiktok
   ```
3. 権限: `user.info.basic` `user.info.profile` `user.info.stats` `video.list` `video.upload` `video.publish`【事実】
4. docker-compose に設定します。
   ```yaml
   TIKTOK_CLIENT_ID: 'xxxxxxxx'
   TIKTOK_CLIENT_SECRET: 'xxxxxxxx'
   ```
5. 非公開投稿で動作を確認してから、監査を申請します。

### 補足【事実：コードのコメント】
- 「UPLOAD（下書き送信）」方式では、動画のキャプションが反映されず、TikTokアプリで手入力が必要です。完全自動にするには「DIRECT_POST（直接投稿）」方式＝監査済みアプリが必要です。

---

## 6. Postiz で各SNSを接続

1. docker-compose を保存し、`docker compose up -d` で再起動します。
2. Postiz の画面で「チャンネル追加」→ 各SNSを選び、ログインして許可します。
3. まず **テキスト1件＋画像1件** を予約投稿して、時間通りに出るか確認します。

---

## 7. チェックリスト

- [ ] VPS とドメインを用意し、HTTPS で Postiz が開ける
- [ ] JWT_SECRET と DB パスワードを変更した
- [ ] 管理者アカウントの作成後、新規登録を停止した
- [ ] 7233 / 8080 / 8969 番ポートを外部から遮断した
- [ ] Facebook ページへの予約投稿が成功した
- [ ] Instagram への予約投稿が成功した
- [ ] Threads への予約投稿が成功した
- [ ] TikTok で非公開投稿が成功した → 監査を申請した

---

## 参考
- Postiz 公式ドキュメント: https://docs.postiz.com （Facebook / Instagram / Threads / TikTok の各プロバイダーページ）
- TikTok Content Posting API（Direct Post）: https://developers.tiktok.com/doc/content-posting-api-reference-direct-post
- TikTok Content Sharing Guidelines: https://developers.tiktok.com/doc/content-sharing-guidelines
- Meta Threads ユースケース: https://developers.facebook.com/docs/development/create-an-app/threads-use-case
