# facilities テーブル定義書

[DB設計書トップ](../README.md) / [テーブル一覧](../table-list.md) / [DB設計方針](../design-policy.md) / [ER図](../er-diagram.md)

## 基本情報

| 項目 | 内容 |
| --- | --- |
| 分類 | マスタ |
| 物理名 | facilities |
| 論理名 | 施設 |
| スキーマ名 | lodgetter |
| 概要・用途 | 施設基本情報、チェックイン・チェックアウト時刻および客室入れ替え時間を管理する |

## カラム定義

| No. | 物理名 | 論理名 | データ型（桁数・精度含む） | NOT NULL | デフォルト値 | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | facility_id | 施設ID | bigint | Yes | ― | `GENERATED ALWAYS AS IDENTITY` による自動採番 |
| 2 | facility_name | 施設名 | varchar(128) | Yes | ― | ― |
| 3 | facility_address | 施設住所 | varchar(255) | Yes | ― | 都道府県名を含む |
| 4 | facility_phone_number | 施設電話番号 | varchar(32) | Yes | ― | ハイフンを含む |
| 5 | check_in_time | チェックイン時刻 | time(0) | Yes | ― | 日本時間 |
| 6 | check_out_time | チェックアウト時刻 | time(0) | Yes | ― | 日本時間 |
| 7 | turnover_buffer_minutes | 客室入れ替え時間（分） | integer | Yes | ― | ― |
| 8 | created_at | 作成日時 | timestamptz(3) | Yes | ― | ― |
| 9 | created_by | 作成者 | varchar(128) | Yes | ― | ― |
| 10 | updated_at | 更新日時 | timestamptz(3) | Yes | ― | ― |
| 11 | updated_by | 更新者 | varchar(128) | Yes | ― | ― |

## 制約定義

| 制約名 | 制約種別 | 対象カラム | 参照先・条件 | ON DELETE | ON UPDATE | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| pk_facilities | PRIMARY KEY | facility_id | ― | ― | ― | ― |
| ck_facilities_turnover_buffer_minutes | CHECK | turnover_buffer_minutes | `turnover_buffer_minutes >= 120` | ― | ― | ― |

## インデックス定義

| インデックス名 | 対象カラム（順序含む） | 一意性 | 種別 | 用途・設定理由 |
| --- | --- | --- | --- | --- |
| idx_facilities_facility_name | facility_name | No | GIN(`gin_trgm_ops`) | 施設名の部分一致検索（`LIKE`、`ILIKE`）を効率化するため、`pg_trgm` 拡張機能を使用 |
| idx_facilities_facility_address | facility_address | No | GIN(`gin_trgm_ops`) | 施設住所の部分一致検索（`LIKE`、`ILIKE`）を効率化するため、`pg_trgm` 拡張機能を使用 |

## 特記事項

| 項目 | 内容 |
| --- | --- |
| 共通設計方針からの例外 | ― |
| テーブル固有の設計意図 | ― |
| データ登録・更新・削除時の注意点 | チェックイン時刻・チェックアウト時刻・客室入れ替え時間の変更は、新規予約にのみ適用し、既存予約には影響させない |
| セキュリティ・機密情報の取り扱い | 施設名、施設住所、施設電話番号には、実在する施設を特定できない架空の値を使用する |
| その他 | ― |
