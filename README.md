# tasker-flows

Android で使う Tasker のプロジェクトとタスクを Git で管理します。

## 端末ごとの設定

Tasker の「変数」タブで次のグローバル変数を設定します。このリポジトリの単体タスクを再インポートすると、次回の実行時にその端末の値を読みます。

| 変数 | 用途 | 未設定時 |
| --- | --- | --- |
| `%InspectCaptureDir` | 画像照合で調べるフォルダ。内部ストレージを基準にしたパスを指定 | 標準の `Pictures/EssentialSpace` を使用 |
| `%InspectCaptureUrl` | 更新元のタスク XML の HTTPS Raw URL | 初回の実行で入力を求め、対象の XML を確認後に端末に保存 |

Git には単体タスクの XML を保存します。端末全体の Tasker バックアップには個別の設定が含まれる可能性があるので、個人用の保存先で管理してください。

## サンプル「Essential Space 画像照合」

[InspectCapture.tsk.xml](essential-space/InspectCapture.tsk.xml) を端末に保存し、Tasker の「タスク」タブを選択して再度タップし、「インポート」から XML を選びます。「Essential Space 画像照合」を開き、▶ で実行します。

設定したフォルダの直下を読み、`Screenshot_YYYYMMDD-HHMMSS.png` のファイル名に含まれる日時で最新の画像を選びます。結果には画像名と、同じ場所に拡張子だけを `.md` に変えた名前の候補があるかを表示します。ファイル一覧の取得でエラーが出た場合は、ギャラリーで画像の保存先を確認し、Tasker のファイルアクセス設定を確認してください。

「候補なし」は、この場所と命名規則での検索結果です。Essential Space 内のメモの有無や Markdown に書き出せるかは、対象の記録を実際に共有して確かめます。候補があった場合も、内容の一致は別途確認が必要です。

結果画面の「履歴」で、日時と照合結果を新しい順に20件まで確認できます。履歴は端末の `%InspectCaptureHistory` に保存され、Tasker の「変数」からも読めます。結果と履歴の画面は「閉じる」で終了し、操作がない場合は120秒で閉じます。

更新タスクの実行過程を追うには、Tasker の「Run Log（実行ログ）」で記録をオンにしてから更新を実行します。HTTP 取得やインポートが失敗した場合は、該当アクションの行を確認してください。[Tasker の実行ログの見方](https://tasker.joaoapps.com/userguide/en/activity_runlog.html)

### Git のリモートから画像照合タスクを更新する

1. [UpdateInspectCapture.tsk.xml](essential-space/UpdateInspectCapture.tsk.xml) を端末に保存し、Tasker の「タスク」タブを長押ししてインポートします。
2. 初回は更新タスクを開き、▶ を押して、自分のリポジトリの `essential-space/InspectCapture.tsk.xml` の Raw URL を入力します。GitHub の例は `https://raw.githubusercontent.com/OWNER/tasker-flows/main/essential-space/InspectCapture.tsk.xml` です。特定の版に固定する場合は `main` をコミット SHA に替えます。端末からログインなしで XML 本文を直接取得できる HTTPS URL を使います。
3. 対象名の単体タスクが HTTP 200 で返ると、取得先を端末に保存して「Import Data」で取り込みます。次回からは「Essential Space 画像照合を更新」を実行すると、保存済みの URL を使って同名タスクを更新します。取得先を変更する場合は、Tasker の「変数」タブで `%InspectCaptureUrl` を編集します。
4. タスク一覧の「Essential Space 画像照合」を開いて実行し、結果を確認します。

取得先を信頼できる自分のリポジトリに設定してください。タスク名の確認は取り違えを防ぐためのもので、処理内容は取得した XML に従います。通信エラーは Tasker の実行画面で確認できます。

## Essential Space の仕分け（実装予定）

Essential Space から共有した記録を受け取り、メモや OCR 用のレシートを仕分けます。

- `EssentialSpace.prj.xml` に、Android の共有を受け取るプロファイルと更新タスクをまとめます。
- `ClassifyCapture.tsk.xml` に仕分け処理をまとめ、端末の更新タスクから個別に取り込みます。

最初の実装では、メモ付き・メモなしの Markdown 書き出しを比較し、入力したメモの有無と元画像を識別できる項目を確認します。実際のレシートや個人のメモは端末で扱い、リポジトリにはフロー定義を保存します。
