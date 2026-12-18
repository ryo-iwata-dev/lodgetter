# room_types テーブル定義書

[DB設計書トップ](../README.md) / [テーブル一覧](../table-list.md) / [DB設計方針](../design-policy.md) / [ER図](../er-diagram.md)

## 基本情報

| 項目 | 内容 |
| --- | --- |
| 分類 | マスタ |
| 物理名 | room_types |
| 論理名 | 客室種別 |
| スキーマ名 | lodgetter |
| 概要・用途 | 施設ごとの客室種別名、最大宿泊人数および基本宿泊料を管理する |

## カラム定義

| No. | 物理名 | 論理名 | データ型（桁数・精度含む） | NOT NULL | デフォルト値 | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | room_type_id | 客室種別ID | bigint | Yes | ― | `GENERATED ALWAYS AS IDENTITY` による自動採番 |
| 2 | facility_id | 施設ID | bigint | Yes | ― | ― |
| 3 | room_type_name | 客室種別名 | varchar(64) | Yes | ― | ― |
| 4 | max_guest_count | 最大宿泊人数 | integer | Yes | ― | ― |
| 5 | base_room_rate | 基本宿泊料 | integer | Yes | ― | 1室1泊あたりの基本額（円） |
| 6 | created_at | 作成日時 | timestamptz(3) | Yes | ― | ― |
| 7 | created_by | 作成者 | varchar(128) | Yes | ― | ― |
| 8 | updated_at | 更新日時 | timestamptz(3) | Yes | ― | ― |
| 9 | updated_by | 更新者 | varchar(128) | Yes | ― | ― |

## 制約定義

| 制約名 | 制約種別 | 対象カラム | 参照先・条件 | ON DELETE | ON UPDATE | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| pk_room_types | PRIMARY KEY | room_type_id | ― | ― | ― | ― |
| fk_room_types_facility_id | FOREIGN KEY | facility_id | facilities(facility_id) | RESTRICT | RESTRICT | ― |
| uq_room_types_facility_id_room_type_name | UNIQUE | facility_id, room_type_name | ― | ― | ― | ― |
| uq_room_types_facility_id_room_type_id | UNIQUE | facility_id, room_type_id | ― | ― | ― | ― |
| ck_room_types_base_room_rate | CHECK | base_room_rate | `base_room_rate BETWEEN 1000 AND 1000000` | ― | ― | ― |
| ck_room_types_max_guest_count | CHECK | max_guest_count | `max_guest_count BETWEEN 1 AND 100` | ― | ― | ― |

## インデックス定義

| インデックス名 | 対象カラム（順序含む） | 一意性 | 種別 | 用途・設定理由 |
| --- | --- | --- | --- | --- |
| ― | ― | ― | ― | ― |

## 特記事項

| 項目 | 内容 |
| --- | --- |
| 共通設計方針からの例外 | ― |
| テーブル固有の設計意図 | 施設ごとに客室種別名、最大宿泊人数、基本宿泊料を設定し、同じ施設の同一種別の客室で共有する |
| データ登録・更新・削除時の注意点 | 最大宿泊人数および基本宿泊料の変更は新規予約にのみ適用する |
| セキュリティ・機密情報の取り扱い | ― |
| その他 | ― |
