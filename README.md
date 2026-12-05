# tasker-flows

Nothing Phone (3) で使う Tasker のプロジェクトとタスクを Git で管理します。

## Essential Space の仕分け（実装予定）

Essential Space から共有した記録を受け取り、メモや OCR 用のレシートを仕分けます。

- `EssentialSpace.prj.xml` に、Android の共有を受け取るプロファイルと更新タスクをまとめます。
- `ClassifyCapture.tsk.xml` に仕分け処理をまとめ、端末の更新タスクから個別に取り込みます。

最初の実装では、メモ付き・メモなしの Markdown 書き出しを比較し、入力したメモの有無と元画像を識別できる項目を確認します。実際のレシートや個人のメモは端末で扱い、リポジトリにはフロー定義を保存します。
