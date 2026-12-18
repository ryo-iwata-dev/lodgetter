# rooms テーブル定義書

[DB設計書トップ](../README.md) / [テーブル一覧](../table-list.md) / [DB設計方針](../design-policy.md) / [ER図](../er-diagram.md)

## 基本情報

| 項目 | 内容 |
| --- | --- |
| 分類 | マスタ |
| 物理名 | rooms |
| 論理名 | 客室 |
| スキーマ名 | lodgetter |
| 概要・用途 | 施設に所属する客室の基本情報を管理する |

## カラム定義

| No. | 物理名 | 論理名 | データ型（桁数・精度含む） | NOT NULL | デフォルト値 | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | room_id | 客室ID | bigint | Yes | ― | `GENERATED ALWAYS AS IDENTITY` による自動採番 |
| 2 | room_number | 客室番号 | varchar(16) | Yes | ― | 先頭ゼロや英字を保持可能 |
| 3 | facility_id | 施設ID | bigint | Yes | ― | ― |
| 4 | room_type_id | 客室種別ID | bigint | Yes | ― | ― |
| 5 | created_at | 作成日時 | timestamptz(3) | Yes | ― | ― |
| 6 | created_by | 作成者 | varchar(128) | Yes | ― | ― |
| 7 | updated_at | 更新日時 | timestamptz(3) | Yes | ― | ― |
| 8 | updated_by | 更新者 | varchar(128) | Yes | ― | ― |

## 制約定義

| 制約名 | 制約種別 | 対象カラム | 参照先・条件 | ON DELETE | ON UPDATE | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| pk_rooms | PRIMARY KEY | room_id | ― | ― | ― | ― |
| fk_rooms_facility_id | FOREIGN KEY | facility_id | facilities(facility_id) | RESTRICT | RESTRICT | ― |
| fk_rooms_facility_id_room_type_id | FOREIGN KEY | facility_id, room_type_id | room_types(facility_id, room_type_id) | RESTRICT | RESTRICT | ― |
| uq_rooms_facility_id_room_number | UNIQUE | facility_id, room_number | ― | ― | ― | ― |

## インデックス定義

| インデックス名 | 対象カラム（順序含む） | 一意性 | 種別 | 用途・設定理由 |
| --- | --- | --- | --- | --- |
| idx_rooms_room_type_id | room_type_id | No | B-tree | 客室種別単位の検索・結合および客室種別削除時の参照元レコード検索の高速化 |

## 特記事項

| 項目 | 内容 |
| --- | --- |
| 共通設計方針からの例外 | [施設IDの非正規化](#施設idの非正規化)を参照 |
| テーブル固有の設計意図 | 施設IDによる検索には複合一意制約に伴うインデックスを利用する |
| データ登録・更新・削除時の注意点 | ― |
| セキュリティ・機密情報の取り扱い | 架空の客室情報を使用する |
| その他 | ― |

### 施設IDの非正規化

- 採用理由：施設内で客室番号の一意性を保証するため、施設IDを保持する。
- 登録時の整合性：施設IDと客室種別IDの複合外部キーにより、客室と客室種別の所属施設を一致させる。
