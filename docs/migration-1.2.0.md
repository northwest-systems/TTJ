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
- Run 記録は任意で、Core はコマンドかどうかを判別しない。担当 Session は Run の有無にかかわらず Ticket・Job の状態を更新できる。Task の最終確定は単一 Owner が行う。
- 最小作業単位は Job とする。進捗率・進捗メッセージ・現在作業の別入力と `run.progress` は廃止し、表示・通知には Job の状態と作業定義を使う。旧進捗データは保管し、現行表示には使わない。

## 申し送り

- 作業継続、担当交代、再試行、障害対応後の再開などで、受け手が決まったら同じ Task の Ticket ID を `target_ticket_id` に記録できる。
- Ticket や Job の作業文脈には、対象に結びつく申し送りと、その Ticket 宛ての申し送りを渡す。Job ID を指定した場合は Ticket 共通分と対象 Job の分を渡す。
- 個別の受領を `received_by_ticket_id` に記録できる。`target_ticket_id` が入っている場合は、両方の Ticket ID を一致させる。
- 再レビューに渡す申し送りには、PR、修正後のコミット、各指摘への対応と検証結果、次に確認する点を記録する。再レビュー依頼時は対応する1件にだけ受領を記録する。

## 作業に適用する Knowledge

- Knowledge 本体は `Project.knowledges[]` に保管する。Ticket は `knowledges[]` に同じ Project の Knowledge ID 参照を持ち、Knowledge 自身は適用先参照を持たない。
- セッション開始、作業継続、担当交代では、指定 Ticket の `knowledges[]` が参照する `active` の Knowledge と、その Ticket に紐づくか宛てられた Handoff だけを一度に渡す。
- 既存の Task 紐づけは保存するが、配下の全 Ticket に自動展開しない。Task の `knowledges[]` は保管・管理用に残す。
- 適用先が未指定の旧データは保管し、個別取得や管理一覧で確認できる。作業に使う既存項目には、適用先を明示する。

## スキルの参照方法

`skills/ttj/SKILL.md` は短い入口とし、依頼に対応する用途別の `references/*.md` だけを読む。規格本文・JSON 参照形式・利用例の全文は `docs/` に分離し、スキルには同梱しない。規格の監査・改訂などで全文が必要なときだけ docs の該当範囲を確認する。

## TTJCore を使った移行

TTJCore の新規エクスポートは 1.2.0 になる。RPC の版交渉とレコード形式の変換は別で、旧フィールドを持つ文書・DB の自動移行は行わない。実装の検証結果と起動・プロファイル管理などの Core 側の変更は [TTJCore PR #8](https://github.com/northwest-systems/TTJCore/pull/8) を参照する。

## Task と Knowledge の旧フィールド

- Task の `objective` は廃止し、空でない `title` を必須にする。成果の合否は、証拠から一意に判定できる `criteria` で評価する。旧データを移行する際は `objective` の全文を `title` に引き継ぐ。両方が存在して異なる場合は利用者が確認し、情報を失わない形で題名を確定する。
- Knowledge の `basis` は廃止する。理由・根拠・出典は `content` に記載する。旧データを移行する際は `basis` の全文を本文へ移し、元の本文も保持する。
- 誤字など意味を変えない訂正は現行の `active` 版を update する。内容の世代更新は原則 supersede とし、旧版を残す。置換済みの `supersed` 版は本文・適用先・表示・状態を更新できない。
- 現行の Core 入出力は `title`・`content`・Ticket の `knowledges[]` を使う。旧 `objective`・`basis`・`applies_to` の自動変換は提供しない。移行時は既存 ID・参照を保ち、旧 `applies_to` の Ticket 参照を各 Ticket の `knowledges[]` へ、Task 参照を各 Task の `knowledges[]` へ移す。Task 参照を配下 Ticket へ展開しない。
- 移行前に既存 DB と JSON のコピーを保存し、変換した文書を一時プロファイルへ import する。Task の題名・Knowledge の理由の保持と、各 Ticket の snapshot に他 Ticket の Knowledge・Handoff が混ざらないことを確認する。
