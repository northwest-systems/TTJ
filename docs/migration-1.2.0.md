# TTJ 1.2.0 変更点（1.1.0 → 1.2.0）

## 文書形式と移行

| 項目 | 1.2.0 での扱い |
| --- | --- |
| 文書の版 | 新規の保存・交換文書はルートに `protocol: "TTJ/1.2.0"` を指定する。1.1.0 の既存文書は旧形式を読める実装で取り込む。 |
| Worker ID | 新規は `wkr-<固有の英数字9桁>`。末尾の連番は付けない。例は `wkr-01234abcd`。 |
| Session ID | 新規は `ssn-<Worker ID>-<Worker 内の連番>`。例は `ssn-wkr-01234abcd-10`。埋め込んだ Worker ID は `Session.worker_id` と一致させる。 |
| 既存の ID と参照 | Worker・Session の旧 ID と、それらを指す参照は維持する。旧 Session の所属は `worker_id` から解決する。 |
| 申し送りの保存 | `Task.handoffs[]` に複数件を保持する。旧 `Task.handoff` は1件として読み取る。 |

## 作業とレビュー

- Task・Job の `criteria` は1件以上とし、確認対象と合格になる状態を記載する。同じ証拠を見れば判定者によらず合否を判断できる形にする。目視、文書との照合、承認記録、測定値、コマンドの実行結果などを証拠に使える。
- 着手後の目的・完了条件・対象外を固定する。採用する範囲外の指摘は、別 Ticket に記録する。
- 1 Ticket・1 Session でレビュー依頼、結果受領、同じ完了条件内の修正・検証まで扱う。初回で承認されたら Ticket の処理を終了する。Task の成果達成は完了条件に照らして別に判定する。
- 差し戻しの受領時に限り、範囲内の修正 Job を Ticket の末尾へ1回まとめて追加できる。同じ受領の再送には元の結果を返し、別の2回目は拒否する。
- レビュー依頼を記録した Ticket は `review.job_id` を保持し、結果受領後に `review.outcome` を保持する。再レビューは同じ Task の別 Session に属する後続 Ticket で行い、`rereview_of` に修正元 Ticket を指定する。再レビュー依頼は後続 Ticket の最初の作業操作とする。
- コマンド実行時の Run 記録は任意で、Job 内の通算回数に一律の上限は設けない。担当 Session は Run がなくても Job の状態を変更できる。

## 申し送り

- 作業継続、担当交代、再試行、障害対応後の再開などで、受け手が決まったら同じ Task の Ticket ID を `target_ticket_id` に記録できる。
- Ticket や Job の作業文脈には、対象に結びつく申し送りと、その Ticket 宛ての申し送りを渡す。Job ID を指定した場合は Ticket 共通分と対象 Job の分を渡す。
- 個別の受領を `received_by_ticket_id` に記録できる。`target_ticket_id` が入っている場合は、両方の Ticket ID を一致させる。
- 再レビューに渡す申し送りには、PR、修正後のコミット、各指摘への対応と検証結果、次に確認する点を記録する。再レビュー依頼時は対応する1件にだけ受領を記録する。

## 作業に適用する Knowledge

- 同じ Project の適用先 Task ID・Ticket ID は `Knowledge.applies_to` に記録する。
- Task の作業にはその Task の `active` 項目を渡す。Ticket・Job の作業には対象 Ticket と親 Task に紐づく `active` 項目を渡す。
- 適用先が未指定の旧データは保管し、個別取得や管理一覧で確認できる。作業に使う既存項目には、適用先を明示する。

## スキルの参照方法

`SKILL.md` の共通ルールと依頼に対応する節を読む。詳細判断には規格本文の該当節、JSON の作業には対象レコードの形式、具体例が必要なときは該当する利用例を参照する。

## TTJCore を使った移行

TTJCore は 1.1.0 の文書と既存 DB を読み込める。新規エクスポートは 1.2.0 になり、1.1.0 の RPC 要求には同じ版で応答する。実装の検証結果と起動・プロファイル管理などの Core 側の変更は [TTJCore PR #8](https://github.com/northwest-systems/TTJCore/pull/8) を参照する。
