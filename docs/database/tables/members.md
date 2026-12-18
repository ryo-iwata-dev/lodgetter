# members テーブル定義書

[DB設計書トップ](../README.md) / [テーブル一覧](../table-list.md) / [DB設計方針](../design-policy.md) / [ER図](../er-diagram.md)

## 基本情報

| 項目 | 内容 |
| --- | --- |
| 分類 | マスタ |
| 物理名 | members |
| 論理名 | 会員 |
| スキーマ名 | lodgetter |
| 概要・用途 | 会員の認証情報と表示名を管理する |

## カラム定義

| No. | 物理名 | 論理名 | データ型（桁数・精度含む） | NOT NULL | デフォルト値 | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | member_id | 会員ID | bigint | Yes | ― | `GENERATED ALWAYS AS IDENTITY` による自動採番 |
| 2 | username | ユーザー名 | varchar(64) | Yes | ― | 認証時の識別子。英字は小文字に統一して保持 |
| 3 | password | パスワード | varchar(255) | Yes | ― | ハッシュ化後のエンコード済み文字列 |
| 4 | display_name | 表示名 | varchar(256) | Yes | ― | 表示名の上限32文字に対し、1文字あたり8コードポイントを目安としてカラム長を256に指定 |
| 5 | created_at | 作成日時 | timestamptz(3) | Yes | ― | ― |
| 6 | created_by | 作成者 | varchar(128) | Yes | ― | ― |
| 7 | updated_at | 更新日時 | timestamptz(3) | Yes | ― | ― |
| 8 | updated_by | 更新者 | varchar(128) | Yes | ― | ― |

## 制約定義

| 制約名 | 制約種別 | 対象カラム | 参照先・条件 | ON DELETE | ON UPDATE | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| pk_members | PRIMARY KEY | member_id | ― | ― | ― | ― |
| uq_members_username | UNIQUE | username | ― | ― | ― | ― |

## インデックス定義

| インデックス名 | 対象カラム（順序含む） | 一意性 | 種別 | 用途・設定理由 |
| --- | --- | --- | --- | --- |
| ― | ― | ― | ― | ― |

## 特記事項

| 項目 | 内容 |
| --- | --- |
| 共通設計方針からの例外 | ― |
| テーブル固有の設計意図 | 会員の認証情報と表示名を管理し、会員間でユーザー名の一意性を保証する |
| データ登録・更新・削除時の注意点 | 会員登録時は、作成者および更新者に `SYSTEM` を設定する |
| セキュリティ・機密情報の取り扱い | パスワードはソルトとペッパーを併用してハッシュ化する |
| その他 | ― |
