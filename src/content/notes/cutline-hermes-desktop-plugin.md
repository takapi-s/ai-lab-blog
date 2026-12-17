---
title: "字幕とタイムラインをHermes Desktopの右パネルで編集：プラグイン「Cutline」をOSS公開、1コマンド導入とリモートPCで詰まった点"
description: "YouTube長尺の字幕編集ツールを、Hermes Desktopの右パネルで動くMITライセンスのプラグイン「Cutline」として公開しました。新規cloneでのテスト80件・プラグイン検証・インストールコマンドの実測と、リモートPCで動画が再生されなかった原因、+メニューに出ない制限、人とAIの同時保存で起きた更新消失の修正をまとめます。"
pubDate: 2026-12-17
category: "AI / AGENTS"
tags: ["Hermes", "動画編集", "字幕", "プラグイン", "OSS"]
draft: true
status: "検証済み"
stack: ["Hermes Desktop", "FastAPI", "ffmpeg", "Python"]
---

動画の字幕を、タイムライン上でドラッグして位置を直したい。でも、Premiere ProやDaVinci Resolveを新しく覚えるほどではない。そんな用途向けに、字幕・タイムライン編集ツールをHermes Desktopのプラグイン **Cutline** として公開しました。

- リポジトリ: https://github.com/takapi-s/cutline
- ライセンス: MIT
- プラグイン版: 0.1.0
- この記事で検証したコミット: `8340887`（2026-12-16 23:05時点の公開版）

自分は、225.6秒のゲームハイライトに28行の実況を付ける作業でこのエディタを使っています。元動画を置いたミニPC側でエディタを動かし、別のPCのHermes Desktopから右パネルで開いて、字幕の開始時刻や位置を直しています。

この記事は、動画に字幕や音声を入れる作業を手元で完結させたい人と、Hermesのプラグインを作って配りたい人向けです。新しくcloneした公開版で実際に通ったコマンドと、運用中に詰まった点をまとめます。

## 先に結果

- 導入コマンド: `hermes plugins install takapi-s/cutline --enable` が成功し、プラグインが配置・有効化された
- 検証: 新規cloneで `pytest tests -q` が **80 passed**（26〜27秒）。`hermes plugins validate .` は passed、`hermes plugins doctor .` は **7 tools** を認識
- 画面: Hermes Desktop起動時、右カラムにCutlineタブが自動で開く。`⌘K` とステータスバーからも開ける
- できること: 字幕のタイムライン編集、字幕位置のドラッグ、音量・ダッキング・BGMミックスの設定、ffmpegでの再レンダー、エージェントからの7ツール操作
- 前提: `ffmpeg` / `ffprobe`。TTS音声を使う場合は別途TTS環境を用意する
- 制限: 標準のHermes Agent v1.0.4では `+` メニューにCutline行が出ない。認証はなく単一利用者のローカル信頼が前提。カット・トリム・速度変更・テロップは未対応

## Cutlineでできること

台本はJSONで、1行ごとに「喋り出しの秒」と「本文」を持ちます。

```json
{
  "meta": {
    "source_video": "/path/to/video.mp4",
    "project_dir": "/path/to/projects/demo-render"
  },
  "revision": 0,
  "lines": [
    { "id": "L0001", "at": 14.0, "text": "11分28秒で、キル2、デス2、アシスト1、CSは82。" }
  ]
}
```

画面は、上段が「動画プレビュー＋インスペクタ」、下段が「タイムライン」です。字幕クリップを横にドラッグすると開始時刻が0.05秒単位で動き、プレビュー上の字幕はドラッグで位置を変えられます。インスペクタでは本文・開始秒・サイズ・色・X/Y・長さを編集できます。

音声タブでは、ナレーション音量・ゲーム音量・ダッキングの有無に加えて、BGMを1曲選んで音量・ループ・フェードイン/アウトを設定できます。保存して再レンダーすると、ffmpegのフィルタに反映されます。`mix-only` を使うと、映像を再エンコードせず音声だけ差し替えます。

エージェント側には、`cutline_open_project` / `cutline_list_lines` / `cutline_update_line` / `cutline_move_line` / `cutline_save_project` / `cutline_render` / `cutline_job_status` の7ツールを登録します。同梱スキル `cutline:script-generation` もプラグイン有効時だけ見えます。

実際の作業では、28行・618文字の台本を付けた225.6秒のハイライトを、このミニPCで全体レンダーして **210秒・出力151.8MiB** でした（2026-12-15の実測。ffmpegの再エンコードを含む）。

## 仕組み: プラグインにサーバーを同梱する

最初は別リポジトリにFastAPIのWebエディタとsystemdサービスを置いていましたが、配るには別の手順が必要でした。Cutlineでは、リポジトリのルートをそのままHermesのプラグインパッケージにしています。

- `desktop/plugin.js`: Hermes Desktop用の画面。右パネル、フルページ、`⌘K`、ステータスバー
- `dashboard/plugin_api.py`: ゲートウェイ内で動き、エディタサーバーへHTTPの中継をする
- `server/`: エディタ本体（FastAPI）と `make_longform.py`（ffmpegレンダー）
- `skills/`: 台本生成の同梱スキル

エディタサーバーは `plugin_api.py` がリクエスト時に `/api/health` を確認し、未起動なら同梱の `server/app.py` を自動で起動します。既にsystemdなどで動いていればそれを使います。データの置き場は既定で `~/.hermes/cutline` です。

## 入れ方

### 1. 前提を確認する

```bash
ffmpeg -version
ffprobe -version
```

エディタとレンダーは、ゲートウェイと同じPythonで動きます。FastAPIはプラグインAPI自体が動いている環境にあるものを使います。別のPythonにしたい場合は `CUTLINE_EDITOR_PYTHON` / `CUTLINE_RENDER_PYTHON` で指定します。

### 2. プラグインを入れる

```bash
hermes plugins install takapi-s/cutline --enable
```

カスタムソースのため「unreviewed」の警告が出ます。インストール後はゲートウェイを再起動してください。自分の隔離した `HERMES_HOME` で試したときも、インストール直後に「backend activation failed: HTTP 400」と表示され、再起動が必要と案内されました。

### 3. 動画の場所を環境変数で教える

すべて任意ですが、動画や台本をデータ根の外に置く場合は指定します。プロファイルの `.env` か、ゲートウェイのsystemd unitの `Environment=` に書きます。

```dotenv
CUTLINE_DATA_DIR=~/.hermes/cutline
CUTLINE_MEDIA_ROOTS=/path/to/videos
CUTLINE_PROJECTS_DIR=/path/to/projects
CUTLINE_PROJECT_ROOTS=/path/to/scripts:/path/to/projects
```

別のPCのHermes Desktopから使う場合は、後述の `CUTLINE_MEDIA_BASE` も設定します。

### 4. Hermes Desktopで開く

Hermes Desktopを開くと、右カラムに **Cutline** タブが自動で開きます。閉じた後は `⌘K` の「Cutline を右パネルで開く」か、ステータスバーの「Cutline」で開き直せます。

台本は台本プルダウンから選びます。台本の `meta.source_video` と `meta.project_dir` があると、台本を選んだときに元動画と作業ディレクトリも追随します。

## 詰まり1: 別のPCから動画が再生されない

ミニPC上のゲートウェイが `127.0.0.1` だけで待ち受けている構成では、Hermes Desktop側に返る動画URLも `http://127.0.0.1:8770/...` になります。別のPCから見ると、その `127.0.0.1` は手元のPC自身を指すため、動画が再生されません。

既定の `media_base` は `CUTLINE_EDITOR_BASE`（通常 `http://127.0.0.1:8770`）です。デスクトップから届くURLに変える必要があります。

- ゲートウェイのplugins APIを中継に使う: `CUTLINE_MEDIA_BASE=http://<gateway-host>:<port>/api/plugins/cutline`
- エディタへ直接届く場合: `CUTLINE_MEDIA_BASE=http://<editor-host>:8770`（この環境ではTailscaleのtailnet IPを指定）

Tailscaleなどでトンネルを張っている場合も、`127.0.0.1` を書くと手元を指すので、tailnet側のIPかホスト名を書きます。変更後はクライアント側を再読み込みしてください。

## 詰まり2: 「+」メニューにCutlineが出ない

Hermes Desktopの右パネルには「+ → Open in this panel」のメニューがありますが、標準のHermes Agent v1.0.4では、プラグインが提供するペインをこの一覧に出す仕組みがまだ入っていません。

Cutlineは `host.openWorkspace('cutline', { surface: 'tool-panel', ... })` で右パネルにペインを作ります。起動時は自動で右カラムにCutlineタブが用意され、`⌘K`・ステータスバー・ペインの✕からの再表示は動きます。一方、`+` メニューに行を出すには hermes-agent 側のパッチ（`feat/desktop-panel-menu-plugin-panes`、`477874ff84` + `34ed588cbf`）が必要です。

このパッチは上流にはまだ入っていません。Microsoft Store版のHermes Agentは `WindowsApps` 配下が書き込み禁止で、ローカルで差し替えることもできません。ストア版を使う場合は、`+` メニューには出ないものの、右パネルの自動オープン・`⌘K`・ステータスバーで実用上は困らない、という状態です。

配布側の注意として、`+` メニュー対応を前提にした説明を書くと、標準ビルドの利用者と食い違います。READMEでも「パッチ適用時のみ」と明記しています。

## 詰まり3: 人とAIが同時に保存すると編集が消える

このエディタは、人がUIで字幕を直している間に、エージェントが `cutline_*` ツールで同じ台本を編集することを想定しています。そこで台本JSONに `revision` を持たせ、保存は `base_revision` 付きで送る楽観ロックにしました。不一致なら `409 revision_conflict` を返します。

しかし最初の実装は、`/api/save` の「読み込む → 変更を適用 → 書き込む」が原子的ではありませんでした。独立レビューで、同じ `base_revision=0` の保存を同時に2つ送ると、両方が成功して後の書き込みが前の変更を消す **lost update** が再現されました。

直したのは2点です。

- 同じ台本への保存を、プロセス内の `threading.Lock` と `<script>.save.lock` の `fcntl.flock` で直列化する
- 一時ファイルに書いて `os.replace` で置き換える原子的書き込みにする

これで、同じ `base_revision` の同時2保存は必ず一方が200、他方が409 `revision_conflict` になります。並行2プロセスでの排他も確認しました。

あわせて、行ごとの `id` と `locked`、保存履歴（`<stem>.history.jsonl`）、UIの1.5秒ごとの外部変更チェックとバナー、3-wayマージ（ローカルで触った行はローカル優先、衝突は `conflicts` に記録）を入れています。

ただし、`by`（human / tool）は履歴と監査のための自己申告で、認証境界ではありません。単一利用者のローカル信頼が前提です。

## 今の制約

- **認証なし**: エディタにログイン機能はありません。アプリの既定は `127.0.0.1:8770` ですが、実際の環境ではsystemd unitを `EDITOR_HOST=0.0.0.0` にしていたため、同じLANからも届く状態でした。公開するなら `127.0.0.1` かtailnet IPに絞り、インターネットには出さない前提です
- **動画編集の範囲**: 字幕・音声・単一BGMのミックスが対象で、カット・トリム・速度変更・テロップ・エフェクトは未対応です
- **BGMは1曲**: 音量・ループ・フェードは設定できますが、複数トラックをタイムラインに置く機能はまだありません
- **TTSは同梱していない**: 音声は別途用意します。ローカルのTTSで作った音声を使う構成ですが、TTSの導入やモデルのライセンス確認はCutlineの範囲外です
- **Windowsストア版の制限**: 前述のとおり `+` メニューには出ません

## 試すときのチェックリスト

1. `ffmpeg -version` と `ffprobe -version` が通るか
2. `hermes plugins install takapi-s/cutline --enable` の後、ゲートウェイを再起動したか
3. `CUTLINE_MEDIA_ROOTS` に動画のディレクトリ、`CUTLINE_PROJECT_ROOTS` に台本とプロジェクトのディレクトリを入れたか
4. 別PCから使う場合、`CUTLINE_MEDIA_BASE` が手元の `127.0.0.1` を指していないか
5. 保存後に `revision` が増え、履歴タブに1件残るか
6. 再レンダー後、`render.mp4` の尺と台本の時刻が一致しているか

## まとめ

動画編集ソフトを新しく覚えなくても、字幕の位置とタイミングをGUIで直してffmpegで焼き直す用途なら、Hermes Desktopの右パネルで完結できました。配る側で詰まったのは、機能そのものより **リモートPCから動画を取るURL**、**Hermes本体の `+` メニューパッチ**、**人とAIの同時保存の排他** でした。

公開版はまだ認証なし・単一利用者前提です。まずは自分の動画と台本で試し、共有する相手がいる場合はバインド先と認証を分けてから使うのが安全です。
