# テーブル一覧

[DB設計書トップ](README.md) / [ER図](er-diagram.md)

## テーブル一覧

| No. | 物理名 | 論理名 | 分類 | 概要・用途 | 定義書 |
| --- | --- | --- | --- | --- | --- |
| 1 | `facilities` | 施設 | マスタ | 施設基本情報、チェックイン・チェックアウト時刻および客室入れ替え時間を管理する | [facilities.md](tables/facilities.md) |
| 2 | `rooms` | 客室 | マスタ | 施設に所属する客室の基本情報を管理する | [rooms.md](tables/rooms.md) |
| 3 | `room_types` | 客室種別 | マスタ | 施設ごとの客室種別名、最大宿泊人数および基本宿泊料を管理する | [room_types.md](tables/room_types.md) |
| 4 | `members` | 会員 | マスタ | 会員の認証情報と表示名を管理する | [members.md](tables/members.md) |
| 5 | `reservations` | 予約 | トランザクション | 1予約につき1件登録し、1室分の宿泊期間、宿泊人数および予約状態を管理する | [reservations.md](tables/reservations.md) |
| 6 | `reservation_details` | 予約明細 | トランザクション | 1予約につき宿泊日ごとに1件（泊数分）登録し、予約成立時に確定した宿泊料を管理する | [reservation_details.md](tables/reservation_details.md) |
| 7 | `room_allocations` | 客室確保 | トランザクション | 1客室・連続した確保期間単位で客室確保情報を管理する | [room_allocations.md](tables/room_allocations.md) |
