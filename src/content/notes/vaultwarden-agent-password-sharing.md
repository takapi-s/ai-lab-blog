---
title: "AIエージェントにログイン情報を渡す：自前VaultwardenをミニPC＋Tailscaleで運用し、385件移行・30件だけ共有した実測"
description: "エージェントからGoogle Password Managerは読めず、1PasswordとBitwardenクラウドは有料・クラウド前提でした。そこでミニPCにVaultwarden 1.38.0をDockerで立て、Tailscaleのtailnet内だけで公開。Chromeから385件を移行し、別エージェント用アカウントに30件を読み取り専用で共有しました。bw CLIの権限設計、直接接続が000になった環境でのSSHトンネル、Push通知が届かなかった原因、SMTP・バックアップ、まだ確認できていない点をまとめます。"
pubDate: 2026-12-24
category: "AI / AGENTS"
tags: ["Vaultwarden", "Bitwarden", "Tailscale", "AIエージェント", "セキュリティ"]
draft: true
status: "検証済み"
stack: ["Vaultwarden", "Docker", "Tailscale", "Bitwarden CLI", "SQLite"]
---

HermesやMuseのようなエージェントに、サイトのログインを任せたい。でもGoogle Password Managerには読み出しAPIがなく、エージェントは保存済みの認証情報を取れません。かといって1PasswordやBitwardenのクラウドに全パスワードを預け、エージェントごとに権限を分けるのは、費用と契約の確認が増えます。

そこで、普段使っているミニPCに **Vaultwarden** をDockerで立て、Tailscaleのtailnet内だけで公開しました。公式のBitwardenクライアント（ブラウザ拡張・スマホアプリ・`bw` CLI）をそのまま使え、エージェントには専用アカウントと読み取り専用コレクションで必要な項目だけ共有できます。

この記事は、エージェントにパスワードを渡したい人と、パスワード管理を自宅完結にしたい人向けです。実際に立ててから移行・共有するまでに測った値、詰まった点、まだ確認できていない制約をまとめます。

## 先に結果

- 実行環境: ミニPC 1台（Ryzen 5 7640HS / 24GB / Ubuntu 26.04）、Docker 29.1.3
- ソフト: Vaultwarden **1.38.0**（Docker）、Web Vault 2026.11.5、Bitwarden CLI `bw` **2026.11.2**
- 公開: `127.0.0.1:8222` → `tailscale serve --https=9443`。tailnet限定で、Funnelは使っていない
- 応答: `/alive` はtailnet経由で **HTTP 200・8.8ms**、ローカルで **0.8ms**（2026-12-24実測）
- 移行: ChromeのCSVから **385件**（すべてログイン項目）。CSVはインポート後に削除
- 共有: エージェント専用アカウント1つ＋組織1・コレクション1に **30件**。DB実測で `read_only=1`、`access_all=0`、ユーザー2人
- バックアップ: 日次04:30、**14世代**保持。読み取り専用マウントのtar。DBは約872KB、バックアップは約0.9MB
- 費用: ソフトは無料。既存のミニPCとTailscaleを使ったので追加のソフトウェア費用はなし（電気代と常時稼働の安定性は未計測）
- 未確認: 別エージェントがSSHトンネル経由で `bw` を使い30件を取得できるか。サイト自動入力の実運用確認。旧Googleパスキーの削除

## なぜ自前Vaultwardenか

比較したのは、Google Password Manager、1Password、Bitwarden公式クラウド、Vaultwardenです。

- **Google Password Manager**: エージェントからAPIで読めない。エクスポートはできるが、常用の読み出し経路にならない
- **1Password**: 人間向けの完成度は高いが有料・クラウド前提。エージェント用のサービスアカウントはプラン条件がある
- **Bitwarden公式クラウド**: Secrets Manager（`bws`）に対応するが、こちらもクラウド
- **Vaultwarden**: 自宅サーバーで動く非公式のBitwarden互換サーバー。公式クライアントが使え、追加費用なし。ただしSecrets Manager（`bws`）には非対応で、`bw` CLIを使うことになる

決め手は「自宅のtailnet内で完結し、追加費用がかからないこと」でした。その代わり、DockerやTailscale、SMTP、バックアップ、更新は自分で面倒を見ます。

## 構成

```text
ブラウザ拡張 / スマホアプリ / bw CLI
        │  HTTPS（tailnet内のみ）
        ▼
https://<host>.<tailnet>.ts.net:9443
        │  tailscale serve
        ▼
127.0.0.1:8222 → Docker: vaultwarden/server → ~/vaultwarden/data（SQLite）
```

443番は既存のHermes Webアプリが使っていたので、9443番に分けました。Vaultwarden本体は `127.0.0.1:8222` だけで待ち受け、外部公開は `tailscale serve` が引き受けます。`DOMAIN` はポート込みの外部URLをそのまま設定する必要があります。

```yaml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: unless-stopped
    ports:
      - "127.0.0.1:8222:80"
    volumes:
      - ./data:/data
    environment:
      DOMAIN: "https://<host>.<tailnet>.ts.net:9443"
      ADMIN_TOKEN: "<admin_token fileの値>"
      SIGNUPS_ALLOWED: "false"
      WEB_VAULT_ENABLED: "true"
      SHOW_PASSWORD_HINT: "false"
```

公開コマンドはこれだけです。

```bash
tailscale serve --bg --https=9443 http://127.0.0.1:8222
curl -sS -o /dev/null -w '%{http_code}\n' https://<host>.<tailnet>.ts.net:9443/alive
```

管理トークンは `openssl rand -base64 32` で作って0600のファイルに保存し、チャットや記事には出しません。

## 立ててから閉じるまで

1. `~/vaultwarden/data` を作り、Docker Composeで起動する
2. `tailscale serve` で9443番をtailnet内にだけ公開する
3. ブラウザで管理画面を開き、**本人のアカウント作成だけを本人が画面で行う**（マスターパスワードはBOTに渡さない）
4. 作成直後に `SIGNUPS_ALLOWED=false` にして再起動し、新規登録を閉じる
5. SMTPを設定する。Gmailのアプリパスワードを使い、`smtp.gmail.com:587` / STARTTLS。管理画面のテスト送信が **200 OK** になることを確認した
6. 「デバイスでログイン」を使う場合は、Bitwardenのpush通知リレー用のInstallation ID / Keyを設定して再作成する
7. 日次バックアップをcronに入れる

バックアップは、データディレクトリを読み取り専用でマウントしたAlpineコンテナでtarを作る方式です。

```bash
docker run --rm \
  -v /home/<user>/vaultwarden/data:/data:ro \
  -v /home/<user>/backups/vaultwarden:/out alpine:3.20 \
  sh -c "tar czf /out/vaultwarden-$(date +%F).tar.gz -C /data ."

# crontab: 毎日04:30、14世代を超えた古いファイルは削除
30 4 * * * /home/<user>/vaultwarden/backup.sh >> /home/<user>/vaultwarden/backup.log 2>&1
```

最初のバックアップは21KB、385件を入れた後は約0.9MBになりました。ただし**同じミニPCのディスク上にあるだけ**で、オフサイトコピーはまだ取っていません。

## 385件を移行する

Chromeの `chrome://password-manager/settings` からCSVをエクスポートし、Vaultwardenの「データをインポート」で **Chrome（CSV）** を選びます。実測で385件（すべてログイン項目）が入りました。CSVは平文なので、インポート後に削除します。

`bw sync` の後、`browser_vault list` から385件が見えることを確認しました。HermesのローカルVaultに重複していた3件は、同じオリジンがVaultwarden側にあることを確認してローカルから削除し、保管庫を一本化しました。

移行時に分かった制約は2つです。

- **TOTPシードはCSVに含まれない**。2要素認証が必要なサイトは、その場で本人がコードを入力するか、必要なら該当項目にAuthenticator keyを登録する
- **パスキーはGoogle Password Managerからエクスポートできない**。Vaultwarden側で新しくパスキーを作成し、そのパスキーでログインできると確認してから旧パスキーを削除する手順になる。新規作成して項目数が385→386になったことは確認したが、旧パスキーの削除はまだ

## エージェントに渡す範囲

エージェントに本人のアカウントを渡すと、保管庫全体が見えます。そこで、**エージェント専用アカウント＋組織＋共有コレクション**にしました。

- 本人: 組織のOwner、`access_all=1`
- エージェント: 一般メンバー、`status=2`（確定済み）、`access_all=0`
- コレクション: 1つ。30件のログイン項目を組織へ移し、`ciphers_collections` も30件
- 権限: `users_collections` は `read_only=1`、`hide_passwords=0`、`manage=0`

つまり、共有した30件だけ読み取れ、書き換えはできません。組織へ移した項目は個人所有ではなくなるので、共有する範囲は必要最小限にしています。

SMTPがない状態では、招待メールが飛びません。順番を間違えると詰まるので、**管理画面でアカウント招待 → 本人がサインアップ → 組織にユーザーとして招待 → コレクションを読み取り専用で割り当て → Confirm** の順で進めます。共有アカウントを一度削除して作り直したときも、組織内の30件とコレクション本体は無傷で、再招待・サインアップ・Confirm後に同じ権限へ戻りました。

マスターパスワードはチャット・A2A・タスクファイルに書きません。本人が端末で直接入力するか、無人運用なら0600のファイルに置く選択肢になります（後者はホスト上の読み取り権限者が見られるトレードオフがあります）。共有コレクションだけの権限なので、漏れたときの影響範囲は本人の全保管庫より小さくなります。

### 別エージェントから繋ぐときの詰まり

別エージェントのVMからtailnetのURLへ直接 `curl` したところ、**000（curl: (52) Empty reply from server）** でした。Vaultwarden自体は生きていて、サーバー側から同じURLを叩くと200、9443番もtailnetインターフェースでLISTENしています。VMのegress経路側で空応答になっていたのが原因です。

代替として、**SSHの `-L` で9443番を転送し、接続先のSNI/HostはFQDNのまま**にすると200が返りました。エージェント側に渡した手順は次のとおりです。

```bash
bw config server https://<host>.<tailnet>.ts.net:9443
bw login <agent-account>
bw sync
bw list items
bw get password <item>
```

ただし、この手順を別エージェントが実際に実行して30件を取得できるかは**まだ確認できていません**（先方は本人確認待ちで停止中）。`bw` が名前解決を上書きできない場合の扱いも未解決で、トンネル経由の接続は「200が返るところまで」の検証です。

## つまずいた点

### 1. 「デバイスでログイン」のPush通知が届かない

Pushを有効化した後も、スマホに承認通知が来ませんでした。原因は、スマホ側のログインがPush有効化より前で、端末登録がスキップされていたことです。スマホのBitwardenを一度ログアウトして再ログインすると通知が届くようになり、21:06にスマホで承認、21:07にChromeのログイン完了をDBの `auth_requests` と `devices` の更新で確認しました。**後からPushを有効化した場合は、既存端末の再ログインが必要**です。

### 2. 直接接続は000、SSHトンネルは200

上で書いたとおりです。「サーバーが落ちている」と判断する前に、サーバー側から `/alive` を叩いて切り分けます。外部のVMから使うなら、SSHトンネルを前提にした方が現実的でした。

### 3. 招待の順番

SMTP未設定だと招待メールが届きません。管理画面で先にアカウントを招待してサインアップ可能にし、本人がサインアップしてから組織へ招待する必要があります。組織招待を先にすると、アカウントが無いまま止まります。SMTP設定後はメールが送れるようになり、管理画面のテスト送信が200になることを確認しました。

### 4. VaultwardenはSecrets Manager非対応

`bws` は使えないので、エージェントは `bw` CLIで読みます。`bw status` は普段 `locked` で、使うときに解錠する運用です。解錠セッションの扱い（都度作るか、0600ファイルに置くか）は、エージェントごとに決める必要があります。

## 制約と判断材料

- **無料だが運用は自分持ち**: Docker、Tailscale、SMTP、バックアップ、イメージ更新を自分で管理する。更新は手動で、自動更新の仕組みは入れていない
- **tailnet限定**: ブラウザ拡張やスマホアプリはTailscale接続中のみ使える。tailnetに参加できないホストはSSHトンネルなどの代替経路が必要
- **Pushは外部リレー依存**: Bitwardenクラウドのpushリレーにメタデータを登録する。保管庫本体は自宅に残るが、完全なオフライン完結ではない
- **SMTPはGmail**: 招待・再設定メールの送信にGmailのアプリパスワードを使う。メールの送信経路は外部サービスを通る
- **バックアップはローカルのみ**: 14世代あるが同じディスク上。オフサイトコピーと復元テストは未実施
- **マスターパスワードを失うと復旧できない**: バックアップがあっても暗号化された保管庫は開けない
- **単一障害点**: ミニPCが落ちると、人もエージェントも保管庫にアクセスできない
- **1Passwordが向く場合**: 運用を増やさず、エージェントごとの権限分離と監査を最短で欲しいなら、有料でも1Password系の方が楽な可能性がある。自宅完結と追加費用ゼロを優先するならVaultwarden

## 次にやること

1. 別エージェントがSSHトンネル経由で `bw` を使い、共有30件を取得できるか確認する
2. ブラウザ拡張・スマホアプリでサイトの自動入力が実際に動くか確認する。新パスキーでログインできたら旧Googleパスキーを削除する
3. バックアップを別ディスクか暗号化した外部ストレージへコピーし、復元手順を試す
4. 他のエージェントも同じ「専用アカウント＋読み取り専用コレクション」で追加する
5. TOTPが必要なサイトだけ、Authenticator keyの登録を検討する

## まとめ

ミニPCのDockerでVaultwardenを動かし、Tailscaleのtailnet内だけで公開して、Chromeの385件を移行しました。エージェントには専用アカウントと読み取り専用コレクションで30件だけ共有し、DB上で `read_only=1`・`access_all=0` になっていることを確認しています。

つまずいたのは、**Push通知の端末再登録**、**直接接続が000になる環境でのSSHトンネル**、**SMTPなしでの招待順序**でした。運用を自分で持つ分、バックアップのオフサイト化と、エージェント側の実取得確認はこれからの課題です。エージェントにパスワードを渡したいけれどクラウドに預けたくない、という用途には現実的な構成です。
