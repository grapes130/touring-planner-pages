# Touring Planner Phase 11

このリポジトリの Actions は、\`phase11-source.zip\` を展開して下記のプログラムを実行します。


スマホから候補を選び、GitHub Actionsへ依頼を渡す段階です。GitHub Free向けに、スマホ画面の配信と個人のルート計算を別リポジトリに配置できます。

| リポジトリ | 公開範囲 | 役割 |
| --- | --- | --- |
| `touring-planner-pages`（例） | Public | 奥多摩・山梨の共通候補を配信。固定の基準地点と予定時間で1日1回の予報更新 |
| `touring-planner-private`（例） | Private | 個人の出発地、選択順、希望条件を受け取り、予報またはBeelineの結果を7日間の成果物に保存 |

GitHub FreeのPagesは公開リポジトリで利用できます。Actionsの成果物はリポジトリを読めるサインイン済みのユーザーが取得できます。個人の依頼は非公開リポジトリのActionsで処理します。GitHubのプランや実行量に応じた利用枠はアカウント設定から確認できます。[GitHub Pagesの利用条件](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)／[Actionsの成果物の取得](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts)

## 最初の配備

1. WindowsにPython 3.11以上を用意し、ZIPを展開します。必要ならターミナルで `$env:PYTHONUTF8 = '1'` を実行します。
2. このREADMEのフォルダーで展開先を2つ作ります。

```powershell
py -3 -m phase11 export private --output .\touring-planner-private
py -3 -m phase11 export public --output .\touring-planner-pages
```

3. GitHubで同名の空リポジトリを1つずつ作り、非公開用は **Private**、配信用は **Public** を選びます。初期ファイルの作成は省略し、対応するフォルダーをそれぞれアップロードします。`.github/workflows` も必ず含めます。GitHub DesktopやGit CLIを使えます。Git CLIの場合は各フォルダーで以下を実行し、URLを対応するリポジトリに置き換えます。

```powershell
git init -b main
git add .
git commit -m "Add Touring Planner Phase 11"
git remote add origin https://github.com/OWNER/REPOSITORY.git
git push -u origin main
```

4. 配信用リポジトリの **Settings → Pages → Build and deployment → Source** で **GitHub Actions** を選びます。同リポジトリの **Settings → Secrets and variables → Actions → Variables** で `ENABLE_PUBLIC_PAGES` を `true` に設定します。
5. **Actions → Deploy touring planner and refresh public forecast → Run workflow** を実行します。成功時に公開URLが表示されます。以降、通常は毎朝06:17（日本時間）に起動し、次に来る午前8時を出発時刻とする奥多摩の予報でページを更新します。GitHubのスケジュール実行には遅延があり得ます。予報を1区間も取得できない場合は、公開中のページを維持します。[ActionsによるPages配備](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)／[スケジュール実行の仕様](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)

公開用の書き出しには非公開実行のワークフローや、保存済みBeelineのGPX・ルート結果を含めていません。`data/` の2つのZIPは奥多摩・山梨のOSM公開データから作ったPhase 2・4の成果物です。

## 配備が済んだらスマホで実行

1. 公開ページで「条件」と「候補を選ぶ」を設定します。「ルート確認 → スマホからGitHub Actionsを実行」で非公開リポジトリの `owner/repository` を入力し、「連携用JSONをコピー」を押します。
2. 「実行画面を開く」からGitHubへ移り、**Run workflow** の `request_json` に貼り付けます。Safariで「Run workflow」が見つからない場合はデスクトップ用Webサイトを表示します。対象は既定ブランチです。初回は `check`、次に `forecast` を使います。[ワークフローを手動で実行する手順](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)
3. 実行詳細の **Artifacts → touring-result** をダウンロードし、iPhoneの「ファイル」でZIPを展開します。 `weather_evaluation.json` を候補画面で読み込むと、対象日時の予報が反映されます。 `mobile_result.json` がある場合はルート確認画面で読み込みます。外部サイトへのログイン情報やトークンの入力欄はありません。

| モード | 実行内容 |
| --- | --- |
| `check` | 出発・目的地・選択順と連携JSONの検証。外部サービスへの接続なし |
| `forecast` | 個別の日時・方面・選択済み道路への予報。Open-Meteoへ天気の取得に必要な座標を送信 |
| `live` | 個別の予報に続けて、Phase 6のPlaywrightでBeelineの公開画面を1回操作。Beelineに地点情報を送信し、距離・時間・GPXを取得して給油計画を計算 |

Liveモードは既定で無効です。[Beeline公開プランナー](https://maps.beeline.co/)の利用条件について、GitHubのホストされた環境からの自動操作が許容されることを確認できた場合に、非公開リポジトリの Actions Variables で `BEELINE_LIVE_ENABLED` を `true` に設定します。利用可否はBeeline公式窓口で確認してください。入力候補が一意に決まらない場合や、クラウド接続先の画面で制限がある場合は中断します。この場合は実行結果の診断を確認し、必要に応じて既存のWindows版の対話操作を使います。地点照合が要確認の場合は、その状態と診断を残します。

## 手元で確認する

```powershell
py -3 -m unittest discover -s tests -v
py -3 -m phase11 pages --recorded --output .\site
py -3 -m phase11 trip check --request .\touring_request.json --output .\trip-output
```

`site/index.html` が公開用ページです。記録済みモードは2026年12月17日の保存済み予報を使います。Phase 10の画面生成・Phase 6のWindows版は従来のコマンドで使えます。ローカル確認の生成物や個人の依頼・結果はGit管理から除いています。

道路情報 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)（ODbL）。予報は[Open-Meteo](https://open-meteo.com/en/docs)（CC BY 4.0）のデータを予定時間帯ごとに集計しています。
