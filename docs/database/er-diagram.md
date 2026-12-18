# ER図

[DB設計書トップ](README.md) / [テーブル一覧](table-list.md)

```mermaid
erDiagram
    施設（facilities） ||..o{ 客室種別（room_types） : ""
    施設（facilities） ||..o{ 客室（rooms） : ""
    客室（rooms） ||..o{ 予約（reservations） : ""
    客室（rooms） ||..o{ 客室確保（room_allocations） : ""
    客室種別（room_types） ||..o{ 客室（rooms） : ""
    会員（members） ||..o{ 予約（reservations） : ""
    予約（reservations） ||..|{ 予約明細（reservation_details） : ""
    予約（reservations） ||..o| 客室確保（room_allocations） : ""

    施設（facilities） {
        bigint facility_id "PK"
        varchar facility_name
        varchar facility_address
        varchar facility_phone_number
        time check_in_time
        time check_out_time
        integer turnover_buffer_minutes
    }

    客室（rooms） {
        bigint room_id "PK"
        varchar room_number "UK1"
        bigint facility_id "FK, UK1"
        bigint room_type_id "FK"
    }

    客室種別（room_types） {
        bigint room_type_id "PK, UK2"
        bigint facility_id "FK, UK1, UK2"
        varchar room_type_name "UK1"
        integer max_guest_count
        integer base_room_rate
    }

    会員（members） {
        bigint member_id "PK"
        varchar username "UK"
        varchar password
        varchar display_name
    }

    予約（reservations） {
        bigint reservation_id "PK"
        varchar reservation_status
        timestamptz reserved_at
        bigint member_id "FK"
        bigint room_id "FK"
        integer guest_count
        timestamptz check_in_at
        timestamptz check_out_at
    }

    予約明細（reservation_details） {
        bigint reservation_detail_id "PK"
        bigint reservation_id "FK, UK1"
        date stay_date "UK1"
        integer room_rate
    }

    客室確保（room_allocations） {
        bigint room_allocation_id "PK"
        bigint room_id "FK"
        bigint reservation_id "FK, UK"
        timestamptz allocation_start_at
        timestamptz allocation_end_at
    }
```

## ER図の表記ルール

- テーブル名、カラムの物理名とデータ型、テーブル間の関連、多重度および任意性を示す。
- `PK` は主キー、`FK` は外部キー、`UK` は一意キーを示す。
- 同一テーブル内で `UK1` など同じ番号を付けたカラムは、組み合わせて一意となる。
- 実線は識別関係（外部キーが子テーブルの主キーを構成する関係）を示す。
- 破線は非識別関係（外部キーが子テーブルの主キーを構成しない関係）を示す。
- 外部キーの任意性はNULL許容と整合させる。
- 共通監査カラム、サイズ、精度、インデックス、排他制約などの詳細は原則として省略し、[個別テーブル定義書](table-list.md)で管理する。

## リレーション一覧

| 親テーブル | 子テーブル | 外部キー | 関連 |
| --- | --- | --- | --- |
| 施設（facilities） | 客室種別（room_types） | facility_id | 1対0以上 |
| 施設（facilities） | 客室（rooms） | facility_id | 1対0以上 |
| 客室（rooms） | 予約（reservations） | room_id | 1対0以上 |
| 客室（rooms） | 客室確保（room_allocations） | room_id | 1対0以上 |
| 客室種別（room_types） | 客室（rooms） | facility_id, room_type_id | 1対0以上 |
| 会員（members） | 予約（reservations） | member_id | 1対0以上 |
| 予約（reservations） | 予約明細（reservation_details） | reservation_id | 1対1以上 |
| 予約（reservations） | 客室確保（room_allocations） | reservation_id | 1対0または1 |

- [客室テーブル](tables/rooms.md)から[客室種別テーブル](tables/room_types.md)への複合外部キーにより、両者の所属施設を一致させる。
- 予約成立時には、[予約テーブル](tables/reservations.md)の1件に対して[予約明細テーブル](tables/reservation_details.md)に宿泊日ごとに1件、[客室確保テーブル](tables/room_allocations.md)に1件登録する。
- 予約キャンセル時には、[予約テーブル](tables/reservations.md)と[予約明細テーブル](tables/reservation_details.md)の対象レコードを保持し、[客室確保テーブル](tables/room_allocations.md)の対象レコードを削除する。
