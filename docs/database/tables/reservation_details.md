# reservation_details テーブル定義書

[DB設計書トップ](../README.md) / [テーブル一覧](../table-list.md) / [DB設計方針](../design-policy.md) / [ER図](../er-diagram.md)

## 基本情報

| 項目 | 内容 |
| --- | --- |
| 分類 | トランザクション |
| 物理名 | reservation_details |
| 論理名 | 予約明細 |
| スキーマ名 | lodgetter |
| 概要・用途 | 1予約につき宿泊日ごとに1件（泊数分）登録し、予約成立時に確定した宿泊料を管理する |

## カラム定義

| No. | 物理名 | 論理名 | データ型（桁数・精度含む） | NOT NULL | デフォルト値 | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | reservation_detail_id | 予約明細ID | bigint | Yes | ― | `GENERATED ALWAYS AS IDENTITY` による自動採番 |
| 2 | reservation_id | 予約ID | bigint | Yes | ― | ― |
| 3 | stay_date | 宿泊日 | date | Yes | ― | チェックアウト日を含めない |
| 4 | room_rate | 宿泊料 | integer | Yes | ― | 予約成立時点の基本宿泊料に基づく1室1泊の確定額（円） |
| 5 | created_at | 作成日時 | timestamptz(3) | Yes | ― | ― |
| 6 | created_by | 作成者 | varchar(128) | Yes | ― | ― |

## 制約定義

| 制約名 | 制約種別 | 対象カラム | 参照先・条件 | ON DELETE | ON UPDATE | 備考 |
| --- | --- | --- | --- | --- | --- | --- |
| pk_reservation_details | PRIMARY KEY | reservation_detail_id | ― | ― | ― | ― |
| fk_reservation_details_reservation_id | FOREIGN KEY | reservation_id | reservations(reservation_id) | RESTRICT | RESTRICT | ― |
| uq_reservation_details_reservation_id_stay_date | UNIQUE | reservation_id, stay_date | ― | ― | ― | ― |
| ck_reservation_details_room_rate | CHECK | room_rate | `room_rate BETWEEN 1000 AND 1000000` | ― | ― | ― |

## インデックス定義

| インデックス名 | 対象カラム（順序含む） | 一意性 | 種別 | 用途・設定理由 |
| --- | --- | --- | --- | --- |
| ― | ― | ― | ― | ― |

## 特記事項

| 項目 | 内容 |
| --- | --- |
| 共通設計方針からの例外 | ― |
| テーブル固有の設計意図 | [客室種別テーブル](room_types.md)の基本宿泊料を基に算出した日別宿泊料を予約時点で保持し、以後の基本宿泊料の変更から独立して管理する。予約IDによる検索には複合一意制約に伴うインデックスを利用する |
| データ登録・更新・削除時の注意点 | 登録後は更新しない。キャンセル後も履歴として保持する。テーブル間の整合性は[予約テーブル](reservations.md#テーブル間の整合性)を参照 |
| セキュリティ・機密情報の取り扱い | 予約情報と同様に認可された操作主体に参照を限定する |
| その他 | ― |
