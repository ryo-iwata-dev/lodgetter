# reservations テーブル定義書

[DB設計書トップ](../README.md) / [テーブル一覧](../table-list.md) / [DB設計方針](../design-policy.md) / [ER図](../er-diagram.md)

## 基本情報

| 項目 | 内容 |
| --- | --- |
| 分類 | トランザクション |
| 物理名 | reservations |
| 論理名 | 予約 |
| スキーマ名 | lodgetter |
| 概要・用途 | 1予約につき1件登録し、1室分の宿泊期間、宿泊人数および予約状態を管理する |

## カラム定義

| No. | 物理名 | 論理名 | データ型（桁数・精度含む） | NOT NULL | デフォルト値 | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | reservation_id | 予約ID | bigint | Yes | ― | `GENERATED ALWAYS AS IDENTITY` による自動採番 |
| 2 | reservation_status | 予約状態 | varchar(32) | Yes | ― | `CONFIRMED`（予約済み）、`CANCELLED`（キャンセル済み） |
| 3 | reserved_at | 予約成立日時 | timestamptz(3) | Yes | ― | ― |
| 4 | member_id | 会員ID | bigint | Yes | ― | ― |
| 5 | room_id | 客室ID | bigint | Yes | ― | ― |
| 6 | guest_count | 宿泊人数 | integer | Yes | ― | 予約全体の宿泊人数 |
| 7 | check_in_at | チェックイン日時 | timestamptz(0) | Yes | ― | ― |
| 8 | check_out_at | チェックアウト日時 | timestamptz(0) | Yes | ― | ― |
| 9 | created_at | 作成日時 | timestamptz(3) | Yes | ― | ― |
| 10 | created_by | 作成者 | varchar(128) | Yes | ― | ― |
| 11 | updated_at | 更新日時 | timestamptz(3) | Yes | ― | ― |
| 12 | updated_by | 更新者 | varchar(128) | Yes | ― | ― |

## 制約定義

| 制約名 | 制約種別 | 対象カラム | 参照先・条件 | ON DELETE | ON UPDATE | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| pk_reservations | PRIMARY KEY | reservation_id | ― | ― | ― | ― |
| fk_reservations_member_id | FOREIGN KEY | member_id | members(member_id) | RESTRICT | RESTRICT | ― |
| fk_reservations_room_id | FOREIGN KEY | room_id | rooms(room_id) | RESTRICT | RESTRICT | ― |
| ck_reservations_reservation_status | CHECK | reservation_status | `reservation_status IN ('CONFIRMED', 'CANCELLED')` | ― | ― | ― |
| ck_reservations_guest_count | CHECK | guest_count | `guest_count BETWEEN 1 AND 100` | ― | ― | ― |
| ck_reservations_stay_period | CHECK | check_in_at, check_out_at | `(check_out_at AT TIME ZONE 'Asia/Tokyo')::date - (check_in_at AT TIME ZONE 'Asia/Tokyo')::date BETWEEN 1 AND 10` | ― | ― | 宿泊日数（日本時間）のチェック |

## インデックス定義

| インデックス名 | 対象カラム（順序含む） | 一意性 | 種別 | 用途・設定理由 |
| --- | --- | --- | --- | --- |
| idx_reservations_member_id | member_id | No | B-tree | 会員単位の検索・結合および会員削除時の参照元レコード検索の高速化 |
| idx_reservations_room_id | room_id | No | B-tree | 客室単位の検索・結合および客室削除時の参照元レコード検索の高速化 |

## 特記事項

| 項目 | 内容 |
| --- | --- |
| 共通設計方針からの例外 | ― |
| テーブル固有の設計意図 | 予約全体の状態と宿泊期間を管理する。予約成立時は[予約明細テーブル](reservation_details.md)に宿泊日ごとに1件、[客室確保テーブル](room_allocations.md)に1件登録する |
| データ登録・更新・削除時の注意点 | 予約成立後は宿泊条件を変更しない。キャンセルは予約全体の状態で管理し、部分キャンセルを許容しない。再度の申し込みには、キャンセル済みの予約IDを再利用せず、新たな予約IDを採番する。キャンセル後も履歴として保持する |
| セキュリティ・機密情報の取り扱い | 予約情報の参照・更新は認可された操作主体に限定する。実際の宿泊予約・決済情報は保持しない |
| その他 | ― |

### テーブル間の整合性

以下の整合性は、DB制約およびバックエンド側の処理で保証する。バックエンドでの具体的な保証方法は、バックエンド設計書に定義する。

- チェックイン日時とチェックアウト日時は、チェックイン日・チェックアウト日と予約成立時点の[施設テーブル](facilities.md)のチェックイン時刻・チェックアウト時刻をそれぞれ組み合わせた値とし、施設の時刻設定が変更されても維持する。
- 予約の客室IDが参照する[客室テーブル](rooms.md)の施設IDと客室種別IDは、予約時に選択した施設と客室種別に対応する。
- [予約明細テーブル](reservation_details.md)の宿泊日は予約期間内とし、チェックアウト日を含めない。
- 1予約につき宿泊日ごとに1件、泊数と同数の予約明細を登録する。
- 予約済みの場合は[客室確保テーブル](room_allocations.md)に同じ予約IDと客室IDのレコードが1件存在し、キャンセル済みの場合は存在しない。
- 宿泊人数は1人以上、予約成立時点の[客室種別テーブル](room_types.md)の最大宿泊人数以下とする。
