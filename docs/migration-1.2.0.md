# TTJ 1.2.0 変更点（1.1.0 → 1.2.0）

新規文書のルートには `protocol: "TTJ/1.2.0"` を指定する。記入形式は [JSON 参照形式](../skills/ttj/references/json-format.md) を参照する。

- 1 Ticket・1 Session のレビュー境界を定義した。範囲内の修正 Job は、差し戻し受領時に1回だけ末尾へまとめて追加できる。再レビューは同じ Task の別 Session に属する後続 Ticket で行う。
- 申し送りは `Task.handoffs[]` に複数件を保持する。作業対象に結びつく申し送りを渡し、再レビューの受領は対応する1件に記録する。
- 新規 Worker は連番なしの固有 ID、新規 Session は Worker ID に Worker 内の連番を付ける。既存 ID と参照は維持する。
- `criteria` は同じ証拠から判定者によらず合否を判断できる条件とする。コマンド実行の Run 記録は任意で、状態変更は Run がなくても行える。

移行時は旧文書を読み込める実装を使う。旧 `Task.handoff` は1件の申し送りとして読み取る。
