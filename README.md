# TTJ

**Task–Ticket–Job 管理規格 · v2.0.0**

担当や実行環境が変わっても、作業・引き継ぎ・成果物・知見・気づきを安全に継続するための軽量な作業管理規格です。

## コンセプト

- **担当やツールに依存しない**：人間・自動化ツールなど Worker の種別で状態遷移や業務ロジックを分岐させず、特定ツールやオーケストレーターへ固定しません。
- **一度だけ書いて使い回す**：同じ情報を複数箇所に重複記載せず、過剰な分類や複雑な状態機械を増やしません。
- **進行と資産を分離する**：日々の作業進行（Task / Ticket / Job / Run）と、作業が終わっても残すべき長期資産（Knowledge / Artifact / Finding）、一時的な引き継ぎ（Handoff）を明確に分けます。
- **中断しても作り直さない**：会話や接続が切れても Ticket / Job を作り直さず、残された状態・再開位置・成果物から継続します。
- **1 ファイルにも分割ファイルにも使える**：同一の JSON スキーマのまま、全体を 1 ファイルで扱う運用と、Task 側・Ticket 側へ分割する運用の両方に対応します。

## 全体構造

```mermaid
flowchart LR
    Root["TTJ JSON Root（実線: 内包 / 破線: 参照）"]

    Project["Project（業務領域）"]
    Knowledge["Knowledge（確定知見）"]
    Task["Task（成果目標）"]
    Artifact["Artifact（成果物台帳）"]
    Finding["Finding（別件の課題・提案）"]

    Tickets["Ticket（担当固定の依頼単位）"]
    OtherTicket["他 Ticket（依存・関連）"]
    Handoff["Handoff（一時引き継ぎ）"]
    Jobs["Job（最小実行単位）"]
    Runs["Run（実行試行の記録）"]

    Worker["Worker（作業主体）"]

    Root --> Project
    Root --> Tickets
    Root --> Worker

    Project --> Knowledge
    Project --> Task
    Project --> Artifact
    Project --> Finding

    Tickets --> Handoff
    Tickets --> Jobs
    Jobs --> Runs

    Tickets -. "所属 Task" .-> Task
    Tickets -. "担当" .-> Worker
    Tickets -. "完了依存 / 情報共有" .-> OtherTicket
    Tickets -. "参照知見" .-> Knowledge
    Task -. "正式納品物" .-> Artifact
    Jobs -. "確認証拠" .-> Artifact
    Finding -. "関連 Ticket" .-> Tickets
```

## 主要な概念

### 作業の階層と主体
- **Project**：作業・知見・成果物・課題提案を束ねる長寿命の領域。リポジトリを伴わない業務にも使います。
- **Task**：達成条件（`criteria`）で完了を定義する長寿命の成果目標。修正や再試行で Ticket が増えても Task 自体は増殖させません。
- **Ticket**：単一の Worker に担当を固定し、一方向に進行する作業依頼の単位。実行依存と情報共有参照を明確に区別します。
- **Job**：Ticket 内で定義順に進める最小実行単位。進行状態（`status`）と業務結果（`result`）を分離して扱います。
- **Run**：Job に対する 1 回ごとの実行試行と外部待機を記録する正本。同一担当内での再試行は新しい Run として積み上げます。
- **Worker**：作業の責任主体。種別による特別扱いを行わず、統一した規則で扱います。

### 長期資産と一時引き継ぎ
- **Knowledge**：Project 配下に永続保管する確定済みの知見・手順。世代更新は旧版を置換済み（`replaced`）として系譜を保ちます。
- **Artifact**：成果物や確認証拠を登録する Project 配下の台帳。Task 整理後も残り、Task の正式納品物や Job の確認証拠から参照します。
- **Finding**：作業中に見つかった範囲外の不具合や改善提案を逃がす別件メモ箱。進行中の作業を脱線させず、重複を集約して後続判断へ回します。
- **Handoff**：引き継ぎを受け取る Ticket 側に置く揮発性メモ。次の担当者が受け取れば役目を終え、残すべき内容だけを Knowledge や Finding へ昇格します。

### 状態と停止の考え方
- **状態と結果の分離**：「作業が終わったか（`completed` / `canceled` 等）」と「合格したか・差し戻しか（`result`）」を分けます。
- **停止理由の分類**：進行できない `blocked` 状態では、仕様の曖昧さ・不具合や上限到達・前提未完了・外部要因の 4 分類で原因を明示します。

## ドキュメント（v2.0.0）

詳細な規則・全フィールド定義・JSON 構造・実例は以下を参照してください。

- **[オブジェクト図解ガイド（HTML / GitHub Pages）](https://northwest-systems.github.io/TTJ/2.0.0/objects-guide.html)**：10 オブジェクトの構造と 7 状態フローの図解ガイド（GitHub の Pages 設定で Source を GitHub Actions にすると [`.github/workflows/pages.yml`](.github/workflows/pages.yml) で自動公開されます）。
- **[オブジェクト図解ガイド（HTML / htmlpreview で今すぐ閲覧）](https://htmlpreview.github.io/?https://github.com/northwest-systems/TTJ/blob/main/docs/2.0.0/objects-guide.html)**：GitHub Pages 設定前でもそのままブラウザ閲覧可能（ソース：[docs/2.0.0/objects-guide.html](docs/2.0.0/objects-guide.html)）。
- **[規格本文](docs/2.0.0/specification.md)**：TTJ v2.0.0 作業規則の正本。
- **[JSON 参照形式](docs/2.0.0/json-format.md)**：10 オブジェクトのフィールド定義・JSON サンプル・ファイル分割形式。
- **[代表ユースケース一覧（UC-01〜UC-10）](docs/2.0.0/usecases/README.md)**：代表的な 10 場面の状態遷移と JSON パターン。
- **[TTJ Skill](skills/ttj/SKILL.md)**：AI エージェントが規格を適用するための簡潔な手順書（`skills/ttj` 全体を配置して利用。Skill 単体では永続化・排他を保証しません）。
- **移行ガイド**：[v2.0.0 変更点](docs/migrations/2.0.0.md) / [v1.2.0 変更点](docs/migrations/1.2.0.md) / [v1.1.0 変更点](docs/migrations/1.1.0.md)
- **ライセンス**：[Apache-2.0](LICENSE)
