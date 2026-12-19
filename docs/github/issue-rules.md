# Issue作成ルール

## Issue作成

- 原則として作業着手前にIssueを作成する。
- タイトルは日本語で作業内容を簡潔に記載する。
- 作業区分はラベルで管理し、タイトルへの接頭辞は原則として付けない。

### 詳細の記載順

1. 目的
2. 対応内容
3. 完了条件
4. 関連要件
5. 関連資料

- 関連要件には該当する要件IDを記載する。初期の設計文書作成など、対象範囲が広い場合は省略できる。
- 関連資料には要件定義書や設計書へのリンクを記載する。要件IDから参照先を特定できる場合は省略できる。
- 関連要件・関連資料がない場合は該当する見出しを省略する。
- 軽微な作業では必要に応じて対応内容と完了条件を統合する。
- GitHubのIssueに資料を記載する際は、対象ファイルのGitHub上の完全URLを使用する。

### 記載例

タイトルは「バックエンド設計書を作成」とする。

```md
## 目的

バックエンドの実装方針と処理構成を明確にする。

## 対応内容

- [ ] 業務処理の設計
- [ ] トランザクション境界の設計
- [ ] 排他制御の設計
- [ ] 例外処理の設計

## 完了条件

- [ ] 対象となる設計内容を文書化している。
- [ ] 要件定義書・DB設計書との整合性を確認している。

## 関連資料

- [機能要件](https://github.com/ryo-iwata-dev/lodgetter/blob/main/docs/requirements/functional-requirements.md)
- [非機能要件](https://github.com/ryo-iwata-dev/lodgetter/blob/main/docs/requirements/non-functional-requirements.md)
- [DB設計書](https://github.com/ryo-iwata-dev/lodgetter/blob/main/docs/database/README.md)
```

## Issueラベルの付与

- ラベルは作業区分と領域区分に分類する。
- 作業区分は原則として1つ付与する。
- 領域区分は原則として1つ以上付与し、複数領域にまたがる場合は複数付与する。
- 領域を特定できない場合は、作業区分のみとする。
- 既存ラベルで分類できない場合に限り、新規追加を検討する。

### 作業区分

| ラベル | 対象 |
| --- | --- |
| `feature` | 機能追加・拡張 |
| `bug` | 不具合修正 |
| `documentation` | ドキュメント作成・更新 |
| `refactor` | 外部仕様を変えない内部構造の改善 |

### 領域区分

| ラベル | 対象 |
| --- | --- |
| `backend` | API・業務ロジック等 |
| `frontend` | 画面・フロントエンド処理等 |
| `db` | テーブル・SQL・Flyway等 |
| `infra` | Docker・AWS・CI/CD等 |

## Pull Requestとの関連付け

- Issueを完了するPull Requestの本文に `Closes #番号` を記載する。
- 途中のPull Requestでは `Refs #番号` を使用し、Issueを自動クローズしない。
