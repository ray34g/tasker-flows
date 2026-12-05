# tasker-flows

Nothing Phone (3) で使う Tasker のプロジェクトとタスクを Git で管理します。

## サンプル「Essential Space 画像照合」

[InspectCapture.tsk.xml](essential-space/InspectCapture.tsk.xml) を端末に保存し、Tasker の「タスク」タブを選択して再度タップし、「インポート」から XML を選びます。「Essential Space 画像照合」を開き、▶ で実行します。

端末の `Pictures/EssentialSpace` 直下を読み、`Screenshot_YYYYMMDD-HHMMSS.png` のファイル名に含まれる日時で最新の画像を選びます。結果には画像名と、同じ場所に拡張子だけを `.md` に変えた名前の候補があるかを表示します。最初のアクションで読み取りエラーが出た場合は、ギャラリーで画像の保存先を確認し、Tasker のファイルアクセス設定を確認してください。

「候補なし」は、この場所と命名規則での検索結果です。Essential Space 内のメモの有無や Markdown に書き出せるかは、対象の記録を実際に共有して確かめます。候補があった場合も、内容の一致は別途確認が必要です。

### Git のリモートから画像照合タスクを更新する

1. [UpdateInspectCapture.tsk.xml](essential-space/UpdateInspectCapture.tsk.xml) を端末に保存し、Tasker の「タスク」タブを長押ししてインポートします。
2. Tasker の「変数」タブでグローバル変数 `%InspectCaptureUrl` に、自分のリポジトリの `essential-space/InspectCapture.tsk.xml` の Raw URL を設定します。GitHub の例は `https://raw.githubusercontent.com/OWNER/tasker-flows/main/essential-space/InspectCapture.tsk.xml` です。特定の版に固定する場合は `main` をコミット SHA に替えます。端末からログインなしで XML 本文を直接取得できる HTTPS URL を使います。
3. 「Essential Space 画像照合を更新」を実行します。HTTP 200 の応答から対象名の単体タスクを確認し、「Import Data」で取り込みます。すでに同名のタスクがあれば、その定義を更新します。
4. タスク一覧の「Essential Space 画像照合」を開いて実行し、結果を確認します。

取得先を信頼できる自分のリポジトリに設定してください。タスク名の確認は取り違えを防ぐためのもので、処理内容は取得した XML に従います。通信エラーは Tasker の実行画面で確認できます。

## Essential Space の仕分け（実装予定）

Essential Space から共有した記録を受け取り、メモや OCR 用のレシートを仕分けます。

- `EssentialSpace.prj.xml` に、Android の共有を受け取るプロファイルと更新タスクをまとめます。
- `ClassifyCapture.tsk.xml` に仕分け処理をまとめ、端末の更新タスクから個別に取り込みます。

最初の実装では、メモ付き・メモなしの Markdown 書き出しを比較し、入力したメモの有無と元画像を識別できる項目を確認します。実際のレシートや個人のメモは端末で扱い、リポジトリにはフロー定義を保存します。
