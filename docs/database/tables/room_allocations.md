# room_allocations テーブル定義書

[DB設計書トップ](../README.md) / [テーブル一覧](../table-list.md) / [DB設計方針](../design-policy.md) / [ER図](../er-diagram.md)

## 基本情報

| 項目 | 内容 |
| --- | --- |
| 分類 | トランザクション |
| 物理名 | room_allocations |
| 論理名 | 客室確保 |
| スキーマ名 | lodgetter |
| 概要・用途 | 1客室・連続した確保期間単位で客室確保情報を管理する |

## カラム定義

| No. | 物理名 | 論理名 | データ型（桁数・精度含む） | NOT NULL | デフォルト値 | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | room_allocation_id | 客室確保ID | bigint | Yes | ― | `GENERATED ALWAYS AS IDENTITY` による自動採番 |
| 2 | room_id | 客室ID | bigint | Yes | ― | ― |
| 3 | reservation_id | 予約ID | bigint | Yes | ― | ― |
| 4 | allocation_start_at | 確保開始日時 | timestamptz(0) | Yes | ― | チェックイン日時 |
| 5 | allocation_end_at | 確保終了日時 | timestamptz(0) | Yes | ― | チェックアウト日時に客室入れ替え時間を加えた日時 |
| 6 | created_at | 作成日時 | timestamptz(3) | Yes | ― | ― |
| 7 | created_by | 作成者 | varchar(128) | Yes | ― | ― |

## 制約定義

| 制約名 | 制約種別 | 対象カラム | 参照先・条件 | ON DELETE | ON UPDATE | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| pk_room_allocations | PRIMARY KEY | room_allocation_id | ― | ― | ― | ― |
| fk_room_allocations_room_id | FOREIGN KEY | room_id | rooms(room_id) | RESTRICT | RESTRICT | ― |
| fk_room_allocations_reservation_id | FOREIGN KEY | reservation_id | reservations(reservation_id) | RESTRICT | RESTRICT | ― |
| uq_room_allocations_reservation_id | UNIQUE | reservation_id | ― | ― | ― | ― |
| ck_room_allocations_allocation_period | CHECK | allocation_start_at, allocation_end_at | `allocation_start_at < allocation_end_at` | ― | ― | ― |
| ex_room_allocations_room_period | EXCLUDE | room_id, allocation_start_at, allocation_end_at | `USING gist (room_id WITH =, tstzrange(allocation_start_at, allocation_end_at, '[)') WITH &&)` | ― | ― | `btree_gist` 拡張機能を使用し、同一客室の確保期間の重複を禁止する |

## インデックス定義

| インデックス名 | 対象カラム（順序含む） | 一意性 | 種別 | 用途・設定理由 |
| --- | --- | --- | --- | --- |
| idx_room_allocations_room_id | room_id | No | B-tree | 客室単位の検索・結合および客室削除時の参照元レコード検索の高速化 |

## 特記事項

| 項目 | 内容 |
| --- | --- |
| 共通設計方針からの例外 | [客室確保期間の非正規化](#客室確保期間の非正規化)を参照 |
| テーブル固有の設計意図 | 客室確保期間を半開区間 `[)` とし、確保終了日時と次の確保開始日時の一致を許容する |
| データ登録・更新・削除時の注意点 | 登録後は更新しない。確保期間終了後も履歴として保持し、定期削除は行わない。キャンセル時に物理削除する。テーブル間の整合性は[予約テーブル](reservations.md#テーブル間の整合性)を参照 |
| セキュリティ・機密情報の取り扱い | 予約情報と同様に認可された操作主体に参照・操作を限定する |
| その他 | ― |

### 客室確保期間の非正規化

- 採用理由：排他制約による二重予約防止を目的として、予約テーブルの客室ID、チェックイン日時（確保開始日時）を客室確保テーブルにも保持する。
- 影響範囲：客室IDと確保開始日時は、予約テーブルの客室IDとチェックイン日時にそれぞれ一致する。
- 登録時の整合性：バックエンド側で、予約と同じ客室ID・チェックイン日時を設定し、チェックアウト日時に予約成立時点の客室入れ替え時間を加えて確保終了日時を算出する。予約と客室確保は同一トランザクションで登録する。

### 二重予約の防止

- 空室検索後の予約競合に備え、排他制約により同一客室の確保期間の重複を禁止する。
- [施設テーブル](facilities.md)のチェックイン時刻・チェックアウト時刻・客室入れ替え時間の変更は新規予約から適用し、既存の確保期間は維持する。
