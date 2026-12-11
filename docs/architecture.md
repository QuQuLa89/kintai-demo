# システムアーキテクチャ設計書（フェーズ1凍結版・EGMレビュー反映済み）

本書は `docs/decisions/0001-authz-http-status-403-404.md`、`docs/decisions/0002-phase1-mvp-scope.md`、および `docs/qa_log.md` で確定したフェーズ1要件に基づく、`kintai-demo` の技術設計・計算仕様・データモデル・API・画面構成を定義します。

---

## 1. システム全体構成

フェーズ1は運用保守性と脱ブラックボックス化を重視し、過剰な分散構成や不要なキャッシュ層を避けたシンプルなモジュラーモノリス構成を採用します。

- Frontend: React + TypeScript + Vite（SPA）
- Backend: Java 21 + Spring Boot 3.x（REST API / Spring Security / Spring Data JPA）
- Database: PostgreSQL 16
- Migration: Flyway（SQL マイグレーションによるスキーマ・インデックス・制約管理）
- Local / Test Infra: Docker Compose（PostgreSQL / Backend / Frontend + テストシード自動投入・リセットスクリプト）

```mermaid
flowchart LR
    Browser["PC / スマホ / 共有タブレット (React + Vite)"] -->|"HTTPS / JSON + X-Correlation-Id"| API["Spring Boot REST API & Security Filter"]
    API --> App["Application Service (業務フロー・認可・監査ログ・再計算制御)"]
    App --> Core["Pure Calculation Core (Spring/JPA 非依存・1分単位区間計算エンジン)"]
    App --> Repo["Spring Data JPA Repository"]
    Repo --> DB[("PostgreSQL 16")]
```

---

## 2. バックエンド設計と純粋計算コア（計算仕様の詳細）

### 2.1 パッケージ構成方針

労働基準法および就業規則の計算ロジックをインフラ（DB・HTTP）から完全に切り離すため、以下の4層に分離します。

- `presentation`: Controller、DTO、例外ハンドラ（401/403/404 変換・相関 ID 出力）、CSV 入出力変換
- `application`: ユースケース実行、拠点/所有者認可チェック、監査ログ記録、同週・同月後続日の再計算制御、トランザクション境界
- `domain.calculation`: **純粋計算コア**（`java.time` と整数分 `long` のみを扱い、Spring / JPA / DB に一切依存しない）
- `infrastructure`: JPA Entity、Spring Data Repository、集計クエリ、Flyway

### 2.2 計算コアの入出力インターフェース（素案）

計算コアは外部状態を持たない純粋関数群として設計し、ゴールデンケース表の入力から期待値を 1:1 で検証可能にします。

#### 入力モデル（`CalculationCommand`）
- 対象従業員属性（`employeeId`, `workStyleType`=`FIXED`/`SHIFT`※将来拡張用に `FLEX`/`MONTHLY_VARIABLE` を列挙型へ予約, `birthDate` 18歳未満判定用, `isExecutiveExempt` 管理監督者フラグ）
- 就業ルール設定（`RuleConfig`）
  - `legalHolidayDayOfWeek`: `SUNDAY`（0:00〜24:00 暦日判定）
  - `prescribedHolidayDayOfWeek`: `SATURDAY`（0:00〜24:00 暦日判定）
  - `weekStartDayOfWeek`: `SUNDAY`（法定起算週：日曜〜土曜）
  - `dailyNormalBreakAuto`: 固定制の自動控除区間 `[12:00, 13:00)`（実勤務区間との重複分のみ差し引く）
  - `monthlyRoundingMode`: `NONE`（本番確定：1分単位丸めなし。将来変更用設定値として `HALF_UP_30` を予約）
  - 各種割増率パラメータ（法定外 25%、60h超 50%、深夜 25%、所定休日 25%、法定休日 35%）
- 対象日の勤怠実績・予定・休暇
  - 予定勤務（`workDate`, `scheduledStart`, `scheduledEnd`, `scheduledBreakMinutes`）※休日判定は全社共通の暦日ルール（土曜＝所定休日、日曜＝法定休日）に従います。
  - 打刻区間（`clockIn`, `clockOut`）および確定済み休憩区間リスト `List<TimeInterval>`（固定制の自動控除または承認済み例外区間、シフト制の分割休憩打刻区間）
  - 承認済み休暇（`NONE` / `FULL_DAY_PAID` / `HALF_AM_PAID` / `HALF_PM_PAID` / `SPECIAL_PAID` / `SPECIAL_UNPAID`）
  - 同一法定起算週（日曜〜土曜）に属する前日までの確定済み週累計算定対象時間（週またぎ・月またぎ時の40時間超過判定用）
  - 当月における前日までの累積法定外残業時間（月60時間超過判定用）

#### 出力モデル（`DailyBreakdownResult` / `MonthlySummaryResult`）
すべての時間値は **1分単位の整数（`int` / `long` minutes）** で保持し、10進時間換算が必要な場合は CSV 出力層でのみ変換します。

- `totalActualMinutes`: 総実労働時間
- `prescribedWorkingMinutes`: 所定労働時間（通常賃金 1.00倍）
- `statutoryInnerOvertimeMinutes`: 法定内残業時間（通常賃金 1.00倍、別枠集計）
- `overtimeUnder60hMinutes`: 法定外残業時間・月60時間以下（25%割増）
- `overtimeOver60hMinutes`: 法定外残業時間・月60時間超（50%割増）
- `prescribedHolidayMinutes`: 所定休日労働時間（25%割増）
- `legalHolidayMinutes`: 法定休日労働時間（35%割増）
- `nightWorkMinutes`: 深夜労働時間（22:00〜翌5:00、+25%割増の別軸集計）
- `deductionMinutes`: 遅刻・早退・欠勤による控除対象時間（事後有給振替承認分を除く）
- `paidLeaveTakenDays` / `paidLeaveTakenMinutes`: 有給消化分（全日・半日）
- `complianceAlerts`: 休憩不足警告（実労働6h超で休憩45分未満 / 8h超で60分未満）、年少者22:00超退勤違反アラート等

### 2.3 労働時間区分の切り分け優先順位と不変条件

#### 不変条件（重複・欠落ゼロ原則）
任意の確定日および月次集計において、以下の等式が常に成立することを単体テストで保証します。

```text
prescribedWorkingMinutes
+ statutoryInnerOvertimeMinutes
+ overtimeUnder60hMinutes
+ overtimeOver60hMinutes
+ prescribedHolidayMinutes
+ legalHolidayMinutes
== totalActualMinutes
```

※ `nightWorkMinutes`（22:00〜翌5:00）は上記各区分と重複して加算される割増付加軸であり、上記等式の加算項目には含めません。

#### 切り分け優先順位（6ステップ）
#### Step 1. 時刻区間の差集合による休憩控除
出勤〜退勤の実時刻区間 `[clockIn, clockOut)` から、確定済み休憩区間（`List<TimeInterval>`）を時刻区間の差集合として差し引き、正味実労働の連続時刻区間リストを生成します。固定制の自動休憩 `[12:00, 13:00)` は実打刻区間と重複する時間帯のみ控除します（半日有給で 13:00 出勤や 12:00 退勤の日は重複ゼロのため控除されません）。例外申請が承認された場合は承認済み時間帯で差し替えます。時刻区間ベースで控除するため、休憩が `22:00` / `0:00` / `5:00` 境界を跨いだ場合も深夜時間・法定休日時間から正確に除外されます。

#### Step 2. 帰属日確定と暦日実時刻分割
勤務全体の帰属日（`workDate`）は出勤時刻の属する暦日とし、月次集計および月次締めの対象月も `workDate` の属する年月とします（例：月末土曜 22:00〜翌月1日日曜 05:00 の夜勤は前月末土曜の勤務として集計し、日次・月次の不変条件を一致させます）。管理監督者（`isExecutiveExempt = true`）の場合は労基法41条2号に基づき時間外・休日割増を算出せず、全実労働を `prescribedWorkingMinutes`、暦日 22:00〜翌5:00 を `nightWorkMinutes` として集計し、36協定集計から除外します。正味実労働区間を暦日の `0:00` / `5:00` / `22:00` 境界で分割し、暦日が日曜日（0:00〜24:00）にあたる区間は法定休日労働（`legalHolidayMinutes`）に即確定して以降の週40時間算定対象から除外します。全区間について暦日 `22:00〜翌5:00` に含まれる分数を `nightWorkMinutes` へ別軸加算します（土曜夜勤の日曜 0:00〜5:00 は `legalHolidayMinutes` と `nightWorkMinutes` の両方に計上され、合計60%割増の対象となります）。

#### Step 3. 日次8時間基準の切り分け（日曜暦日以外の実労働分）
同一 `workDate` の残余実労働分を時刻順に積み上げます。半日有給（`HALF_AM_PAID` / `HALF_PM_PAID`）を取得した日は予定所定労働時間の半分（例：480分 → 240分）を有給消化分とし、当日の残り予定所定 `effectiveScheduledMinutes = scheduledMinutes - paidLeaveMinutes` を所定労働上限とします（有給消化分は実労働時間および週40時間算定には含めません）。所定休日（土曜暦日）の実労働分についても労基法32条（1日8時間上限）を適用し、日次 480分（8時間）までの分を「所定休日労働候補」として保持し、日次 480分を超えた分は Step 3 で法定外残業（暫定60h以下）へ確定させます。通常勤務日（月〜金）は `effectiveScheduledMinutes` までを `prescribedWorkingMinutes`、それ超〜日次実労働 480分までを `statutoryInnerOvertimeMinutes`、日次 480分超を法定外残業（暫定60h以下）へ割り当てます。

#### Step 4. 週40時間基準の切り分け（法定起算週：日曜日〜土曜日）
法定起算週単位で、日曜日の法定休日労働と Step 3（日次480分超）で既に法定外残業へ確定済みの分を除いた「週40時間算定対象分（所定労働＋法定内残業＋土曜480分以内の所定休日労働候補）」を曜日・時刻順に積み上げます。週の途中から新月が始まる月またぎ週では、同週の前月側先行日（日曜〜月末日）の確定済み算定対象時間を初期累計として読み込んだうえで当月側を加算し、当月側で 2400分を超えた分のみを当月の法定外残業へ計上します（前月の確定済み集計は遡及変更しません）。累計 2400分（40時間）を超えた分は法定外残業（暫定60h以下）へ振り替え、週40時間以内のまま残った土曜480分以内の候補分を `prescribedHolidayMinutes`（25%）、振り替えられた分を二重計上防止のため `overtimeUnder60hMinutes`（Step 5 対象・36協定算入）側へ確定します。

#### Step 5. 月60時間超の切り分け
月初から日時順に法定外残業（日次8h超＋週40h超振替分。法定休日労働は含めない）を累計し、3600分（60時間）を超えた分から `overtimeOver60hMinutes`（50%）へ配分します。

#### Step 6. 36協定集計と過去実績必要月数の扱い
時間外実績には `overtimeUnder60hMinutes + overtimeOver60hMinutes` を算入し、特別条項の単月100h未満・複数月平均80h判定にはさらに `legalHolidayMinutes` を加算します。単月45hおよび単月100h未満は当月のみで判定し、2〜6ヶ月平均80h以内は前1〜5ヶ月分の月別実績、年720hおよび月45h超年6回は年度起算月から前月まで（最大11ヶ月分）を必要月数とします。初期過去実績 CSV が未投入等で必要月数に満たない指標については、推測補完せず `DATA_INSUFFICIENT（データ不足）` ステータスと欠損月リストを返却します。

### 2.4 過去日修正時の再計算制御と未確定日の扱い

- 過去日の打刻修正申請承認・例外休憩承認・事後有給振替承認・警告フラグ確認が完了した場合、アプリケーションサービスは同一トランザクション内で**対象日の属する法定起算週の末日（土曜）および対象月末日の遅い方まで**の `daily_attendance_records` を日付順に再計算します。
- `UNCLOSED_ERROR`（退勤漏れ未確定）または `WARNING_PENDING`（GPS/IP 警告未確認・年少者違反未是正）が対象月内に1件でも存在する間は、月次締め確定APIを業務エラー（`409 Conflict` 等）でブロックします。

---

## 3. データベース設計（PostgreSQL 16）

### 3.1 主要テーブル設計

主キーはすべて `UUID` としつつ、ID 推測困難性に依存せず全 API でサーバーサイド認可チェックを実施します。

| テーブル名 | 主な役割 | 重要カラム・制約 |
| --- | --- | --- |
| `locations` | 拠点マスタ（本社・工場2・カフェ12） | `id`, `code` (UNIQUE), `name`, `location_type` (`HQ`/`FACTORY`/`STORE`), `latitude`, `longitude`, `allowed_radius_m`, `allowed_global_ips` |
| `kiosk_terminals` | 共有タブレット端末管理 | `id`, `location_id` (FK), `terminal_code` (UNIQUE), `token_hash`, `active` |
| `employees` | 従業員マスタ（350名） | `id`, `employee_code` (UNIQUE), `name`, `email`, `role` (`EMPLOYEE`/`PART_TIME`/`SITE_MANAGER`/`HQ_ADMIN`), `location_id` (FK), `birth_date`, `hire_date`, `paid_leave_base_date`, `work_style_type` (`FIXED`/`SHIFT`), `ic_card_id` (UNIQUE nullable), `pin_hash`, `password_hash`, `is_executive_exempt`, `active` |
| `employee_weekly_work_days_history` | 週所定労働日数履歴（C-05） | `id`, `employee_id` (FK), `weekly_work_days`, `effective_from` (DATE), `created_by`, `created_at`（履歴追加型） |
| `employment_rule_settings` | 就業規則・36協定設定（単一アクティブ設定） | `id`, `monthly_rounding_mode` (`NONE`), `double_punch_guard_minutes` (default 3), `ot_warn_level_1` (35h), `ot_warn_level_2` (42h), `ot_limit_monthly` (45h) |
| `planned_shifts` | 予定シフト（勤務日・所定時間帯） | `id`, `employee_id` (FK), `work_date`, `scheduled_start`, `scheduled_end`, `scheduled_break_minutes`, `UNIQUE(employee_id, work_date)` |
| `time_punches` | 打刻原本（追記専用・アプリ層で更新削除禁止） | `id`, `employee_id` (FK), `location_id` (FK), `kiosk_terminal_id` (FK nullable), `punch_type` (`CLOCK_IN`/`CLOCK_OUT`/`BREAK_START`/`BREAK_END`), `punched_at`, `punch_method` (`WEB`/`IC_SIMULATED`/`PIN_FALLBACK`), `pin_fallback_flag`, `gps_lat`, `gps_lng`, `client_ip`, `gps_ip_warning_flag`, `warning_confirmed_by`, `warning_confirmed_at`, `is_voided` |
| `break_records` | 確定休憩区間（自動控除・例外・打刻） | `id`, `daily_attendance_id` (FK), `start_at`, `end_at`, `source_type` (`AUTO_FIXED`/`PUNCHED`/`EXCEPTION_APPROVED`) |
| `daily_attendance_records` | 日次勤怠確定・集計レコード | `id`, `employee_id` (FK), `work_date`, `status` (`NORMAL`/`UNCLOSED_ERROR`/`WARNING_PENDING`/`CONFIRMED`), 各分単位集計値カラム群, `UNIQUE(employee_id, work_date)` |
| `attendance_correction_requests` | 修正申請・例外休憩・事後有給振替 | `id`, `employee_id` (FK), `target_date`, `request_type`, `requested_payload_json`, `reason`, `status` (`PENDING`/`APPROVED`/`REJECTED`), `requested_by`, `proxy_for_employee_id`, `approved_by` (**CHECK `approved_by <> employee_id AND approved_by <> requested_by`**), `approved_at` |
| `special_leave_types` | 特別休暇マスタ（C-04） | `id`, `code`, `name`, `is_paid`, `counts_as_attendance` |
| `leave_balances` & `leave_requests` | 有給残数・休暇申請（将来拡張構造） | `balance_days`, `balance_minutes`（日数＋分保持）、`leave_unit` (`FULL_DAY`/`HALF_AM`/`HALF_PM`)、`request_status` |
| `prior_overtime_summaries` | 36協定初期過去実績サマリ（A-01） | `id`, `employee_id` (FK), `year_month` (`YYYY-MM`), `overtime_minutes`, `legal_holiday_minutes`, `exceeded_45h_flag`, `UNIQUE(employee_id, year_month)` |
| `monthly_closings` | 月次締め・解除管理（E-01） | `id`, `year_month`, `location_id` (FK nullable), `status` (`OPEN`/`CLOSED`/`REOPENED`), `closed_by`, `closed_at`, `reopened_by`, `reopen_reason` |
| `audit_logs` | 追記専用・5年以上保持監査ログ（E-03） | `id`, `occurred_at`, `actor_employee_id` (nullable: 401用), `actor_role` (nullable: 401用), `proxy_target_id`, `action_type`, `target_resource`, `target_id`, `before_json`, `after_json`, `reason`, `client_ip`, `correlation_id`, `http_status` |

### 3.2 追記専用保証と性能設計（12.7万件／10秒以内）

- 追記専用（Append-Only）保証として `time_punches` および `audit_logs` にはアプリケーション層で UPDATE/DELETE メソッドを実装せず、修正は修正申請承認を介した新規レコードまたは `is_voided` 制御のみとします（自動パージ処理も設けず 5年以上保持）。
- 12.7万レコード性能対策として `time_punches(employee_id, punched_at)`、`daily_attendance_records(work_date, employee_id)`、`daily_attendance_records(employee_id, work_date)` に複合インデックスを配置します。非正規化の月次キャッシュテーブルは持たず（同期不整合リスク回避）、`daily_attendance_records` を都度更新したうえで、月次集計・給与 CSV 出力時は対象月の日次レコード（350名×31日≒約 1万行）をインデックススキャン＋SQL `GROUP BY` で一括集約し、`BufferedWriter` でストリーミング出力して 10秒以内を達成します。

---

## 4. API 設計・認可マトリクス（401 / 403 / 404 三分割＋相関 ID）

### 4.1 認可ポリシーと相関 ID

ADR-0001 に基づき、全リクエストで `CorrelationIdFilter` が `X-Correlation-Id`（未指定時は UUID 生成）を払い出し、MDC・レスポンスヘッダ・エラーボディ・`audit_logs` へ記録します。

| ケース | HTTP ステータス | レスポンス方針 | 監査ログ記録（`audit_logs`） |
| --- | --- | --- | --- |
| 未認証・トークン無効 | `401 Unauthorized` | `correlationId` 付き汎用認証エラー | `actor_* = NULL`、試行 IP・パス・時刻・相関 ID を記録 |
| 機能権限不足（例：一般社員が管理者 API を呼ぶ） | `403 Forbidden` | 権限不足メッセージ＋`correlationId` | 操作者・対象 API・時刻・相関 ID を記録 |
| 他人の個別リソース／他拠点データ参照 | `404 Not Found` | リソース未存在と区別不能なエラー＋`correlationId` | 内部理由（`CROSS_SITE_DENIED` / `IDOR_DENIED` / `NOT_FOUND`）と相関 ID を記録 |
| 自分のリソースに対する禁止操作（自己承認・締め後編集） | `403 Forbidden` | 業務理由メッセージ＋`correlationId` | 操作者・対象・禁止理由・相関 ID を記録 |

### 4.2 ロール別アクセス境界と共有タブレット拠点扱い

| API 領域 | `EMPLOYEE`（一般） | `PART_TIME`（アルバイト） | `SITE_MANAGER`（拠点管理者） | `HQ_ADMIN`（本社人事経理・システム管理者） |
| --- | --- | --- | --- | --- |
| 個人打刻・自身の勤怠・自身の申請 | 可 | 可（シフト希望参照含む） | 可（自拠点承認可・**自己承認不可**） | 可（**自己承認不可**） |
| 共有タブレット連続打刻（`kiosk_terminals` 認証） | 端末トークン＋従業員カード ID / PIN で打刻実行 | 同左 | 端末管理＋PINフラグ一覧確認（自拠点） | 端末管理＋全拠点確認 |
| 他メンバーの勤怠閲覧・承認 | 不可（`404`） | 不可（`404`） | 自拠点メンバーのみ可（他拠点は `404`） | 全拠点可 |
| マスタ設定・初期 CSV インポート・生打刻/監査ログ CSV 出力・給与 CSV 出力・締め解除 | 不可（`403`） | 不可（`403`） | 不可（`403`） | 可 |

※ 共有タブレット打刻時は打刻実行レコードに端末の `location_id` を記録し、従業員の所属拠点と異なる場合はヘルプ（他拠点応援）勤務として警告フラグまたは端末拠点名付きで記録します。

---

## 5. CSV 入出力仕様

### 5.1 初期一括インポート（フェーズ1必須・原子性＆冪等性付き）

1. **従業員・有給初期投入 CSV**: `employee_code`, `name`, `email`, `role`, `location_code`, `birth_date`, `hire_date`, `paid_leave_base_date`, `current_paid_leave_days`, `weekly_work_days`, `work_style_type`, `ic_card_id`, `is_executive_exempt`
2. **予定シフト初期/月次投入 CSV**: `employee_code`, `work_date`, `scheduled_start`, `scheduled_end`, `scheduled_break_minutes`
3. **過去実績サマリ CSV（36協定初期監視用）**: `employee_code`, `year_month`, `overtime_minutes`, `legal_holiday_minutes`, `exceeded_45h_flag`

- **検証・取込仕様**: ドライラン（全行バリデーション＋プレビュー結果返却）後に確定実行します。1行でもエラーがある場合はトランザクション全体をロールバックし、エラー行番号と理由一覧を返します。再実行時は自然キー（`employee_code` / `(employee_code, work_date)` / `(employee_code, year_month)`）による冪等な Upsert を行います。

### 5.2 汎用給与連携 CSV 出力

- 出力形式：UTF-8（BOM あり）/ Shift-JIS 切替、ヘッダ行あり/なし切替（クエリパラメータまたは出力設定で選択）。
- 主な列：`year_month`, `employee_code`, `employee_name`, `work_days`, `prescribed_minutes`, `prescribed_hours_decimal`, `statutory_inner_ot_minutes`, `ot_under_60h_minutes`, `ot_over_60h_minutes`, `prescribed_holiday_minutes`, `legal_holiday_minutes`, `night_minutes`, `deduction_minutes`, `paid_leave_taken_days`, `paid_leave_remaining_days`（確定分・10進時間を出力し、金額計算は行いません）。

---

## 6. フロントエンド設計（React + Vite + TypeScript）

- `/login`: 通常ログイン画面（テスト・デモ用シードデータのワンクリック資格情報入力補助付き）
- `/punch`: PC・スマホ Web 打刻画面（GPS 取得・警告状態表示・当日の勤怠状況・修正/休暇申請導線）
- `/kiosk`: **共有タブレット連続打刻モード**
  - カード ID 入力欄への常時自動フォーカス（汎用 USB/Bluetooth 非接触カードリーダーのキーボード入力エミュレーションに対応）。
  - カード未所持時の「PIN コード切替」ボタン（打刻時に `PIN_FALLBACK` フラグを自動付与）。
  - 打刻完了レスポンス表示後 **3秒以内にタイマーで入力欄・前任者情報を自動クリアし待機画面へリセット**。
  - 短時間（デフォルト3分以内）の同一種別連続打刻時は確認/警告モーダルを表示し誤打刻を防止。
- `/my-attendance` & `/requests`: 自身の月次勤怠表、未退勤エラー・GPS 警告の可視化、修正/休暇申請
- `/manager`: 拠点管理者ダッシュボード（自拠点のみの承認待ち一覧、PIN フォールバック打刻一覧、休憩不足・連勤・36協定・年5日未達警告）
- `/admin`: 本社人事経理・システム管理者画面（全拠点締め処理・特権締め解除、初期 CSV インポート画面、汎用給与 CSV 出力、監査ログ閲覧/CSV 出力、マスタ＆相関 ID 追跡検索）

---

## 7. ローカル開発・並列テスト環境（Docker Compose）

- `docker-compose.yml` で `postgres`（16-alpine）、`backend`（Spring Boot）、`frontend`（Vite dev server）を一括起動します。
- テストシードデータ（本社・工場2拠点・カフェ拠点、一般社員・夜勤シフト社員・18歳未満アルバイト・拠点管理者・本社管理者、過去月次サマリ含む）をワンコマンドで初期化・投入するスクリプトを用意します。
- 並列テスト時は `git worktree` と `COMPOSE_PROJECT_NAME` の分離により、複数エージェントが独立した DB コンテナ上で衝突なく検証できます。
