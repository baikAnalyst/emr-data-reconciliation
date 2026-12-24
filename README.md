# 🏥 외래 EMR 수납 데이터 정제 & 재정 대사(Reconciliation) 엔진

![Python](https://img.shields.io/badge/Python-3776AB.svg?logo=python&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-Cleaning-CD792C.svg?logo=polars&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1.svg?logo=mysql&logoColor=white)
![Medallion](https://img.shields.io/badge/Views-Silver_7_·_Gold_3-6E56CF.svg)
![Reconciled](https://img.shields.io/badge/Reconciled-496,863_Encounters-success.svg)
![Gap](https://img.shields.io/badge/Reconciliation_Gap-0_KRW-brightgreen.svg)

> **"돈의 기록은 지우지 않는다. 격리하고, 이유를 남기고, 1원까지 맞춘다."**  
> 외래 EMR(전자의무기록)의 결제·환불 **1,507,501건**을 정제하고, 진료 **496,863건**마다 `결제 − 환불 = 순청구액`이 성립하는지 전수 대조한 데이터 신뢰성 프로젝트입니다.  
> 👤 **수납 데이터 정제 · 재정 대사 모델링 담당**: **백선영 ([@baikAnalyst](https://github.com/baikAnalyst))**

이 문서는 4인 팀 프로젝트 가운데 **백선영이 맡은 부분**을 정리한 것입니다. 17개 테이블 전체와 다른 팀원의 분석은 [팀 전체 README](docs/TEAM_README.md)에 있습니다. 데이터는 실제 환자 기록이 아닌 **실습용 합성 데이터**입니다.

---

## 📌 Executive Summary (핵심 성과 지표)

| 지표 | 수치 | 엔지니어링 의미 |
| :--- | :---: | :--- |
| **담당 원천 데이터** | **1,509,513행** | `payments` 1,507,501 · `hospital_departments` 2,000 · `departments` 12 |
| **설명할 수 없는 유실** | **0건** | 수신 행 = 제외 + 격리 + 정제. 모든 행의 행방을 사유 코드로 설명 |
| **재정 대사 차액** | **0원** | 진료 496,863건 전수에서 순수납액 19,381,620,860원 = 순청구액 |
| **환불 추적** | **47,496건 전부 연결** | 같은 진료 · 결제 이후 시각 · 원결제 금액 이내인지까지 검증 |
| **추측해서 고치지 않은 값** | **22,503건** | 사전에 없는 코드(`UNREGISTERED`)는 원문 그대로 격리 |
| **조인 금액 팽창 차단** | **3배 → 1배** | 선집계 없이 조인하면 결제액이 195.7억 원에서 587.1억 원으로 부풀어 오름 |

---

## 🏗️ 1. Architecture

```mermaid
flowchart TD
    A["원천 CSV<br/>LEGACY_A · LEGACY_B 두 시스템"] --> B["Polars 정제<br/>표기 통일 → 중복 제외 → 규칙 검사 → 참조 검사"]
    B -->|정상| C[("team3_medallion<br/>정제 테이블")]
    B -->|"격리 · 사유 코드와 원문 보존"| D[("team3_medallion_dq<br/>격리·제외 원장")]
    B -->|"제외 · 완전 중복"| D
    C --> S["Silver 뷰 7종<br/>진료 1건 = 1행으로 먼저 합산"]
    D -->|격리 건수도 함께 연결| S
    S --> G["Gold 뷰 3종<br/>청구 ↔ 처방 ↔ 수납 3자 대사"]
```

| 계층 | 주요 뷰 | 역할 |
| :--- | :--- | :--- |
| **Silver** | `baek_silver_payment_totals` | 진료별 결제액·환불액·거래 건수 선집계 |
| **Silver** | `baek_silver_service_totals` | 진료별 처방 금액 선집계, 단가·적용 기간 검사 |
| **Silver** | `baek_silver_refund_links` | 환불과 원결제를 연결하고 상태를 분류 |
| **Gold** | `baek_gold_encounter_finance` | 청구·처방·수납을 진료 단위 1:1로 결합해 차액 계산 |
| **Gold** | `baek_gold_original_payment_refunds` | 원결제별 누적 환불액이 결제액을 넘는지 확인 |
| **Gold** | `baek_gold_collection_topic` | 비교할 수 있는 진료와 판단을 보류할 진료를 구분 |

---

## 🧹 2. 정제 규칙: 고칠 것, 격리할 것, 제외할 것

판단 기준은 하나입니다. **근거가 있으면 고치고, 없으면 원문 그대로 격리합니다.**

### 2.1 근거가 있어 고친 값

| 컬럼 | 무엇을 고쳤나 | 건수 |
| :--- | :--- | ---: |
| `encounter_id` | 하이픈 표기 → 밑줄 표기 (`ENC-…` → `ENC_…`) | 15,003 |
| `transacted_at` | 슬래시 날짜 → 하이픈 날짜 | 15,001 |
| `transaction_type` | 시스템별 옛 코드 → 표준 코드 (매핑표에 1:1로 있을 때만) | 14,998 |

### 2.2 근거가 없어 격리한 88,006건

격리 원장 [`payments_quarantine.csv`](Database/data/team3_medallion_dq/payments_quarantine.csv)의 `_issues` 컬럼을 그대로 집계한 값입니다.

| 사유 코드 | 건수 | 뜻 |
| :--- | ---: | :--- |
| `NULL_OR_TYPE:encounter_id` | 15,004 | 어느 진료의 거래인지 없음 |
| `UNREGISTERED:payment_method` | 15,000 | 코드 사전에 없는 결제 수단 |
| `AMOUNT_RANGE` | 15,000 | 0 이하이거나 정수 범위를 넘는 금액 |
| `NULL_OR_TYPE:transacted_at` | 14,998 | 거래 일시가 없거나 존재하지 않는 날짜 |
| `FK_MISSING:encounter_id` | 14,001 | 존재하지 않는 진료를 가리킴 |
| `UNREGISTERED:transaction_type` + `FK_MISSING:encounter_id` | 7,503 | 결제인지 환불인지 모르고, 진료도 없음 |
| `ORIGINAL_UNUSABLE_OR_NOT_PAYMENT` | 5,501 | 환불의 원거래가 격리됐거나 결제가 아님 |
| `ORIGINAL_MISSING` | 999 | 환불의 원결제가 어디에도 없음 |
| **합계** | **88,006** | |

<p align="center">
  <img src="data_visualization/소주제_수납대사검증_및_창구업무복잡도최적화/차트_4_정제규칙별_격리현황.png" alt="결제 격리 88,006건의 규칙별 영향" width="820">
</p>

> 차트는 한 거래가 여러 규칙에 걸리면 규칙마다 세므로 막대의 합이 88,006보다 큽니다.

---

## 🔍 3. Row Reconciliation (행 단위 대조)

### 3.1 모든 행의 행방을 설명합니다

$$1{,}507{,}501\ (\text{수신}) = 7{,}501\ (\text{중복 제외}) + 88{,}006\ (\text{격리}) + 1{,}411{,}994\ (\text{1차 정제})$$

정제 코드에 이 등식을 `assert`로 넣어, 한 행이라도 맞지 않으면 저장 전에 멈춥니다.

```python
assert raw.height == clean.height + quarantine.height + excluded.height, '원본과 결과의 행 수가 맞지 않습니다.'
assert clean[pk].n_unique() == clean.height, '정상 데이터에 PK 중복이 있습니다.'
```

### 3.2 부모가 격리되면 자식도 격리합니다

| 단계 | 건수 | 설명 |
| :--- | ---: | :--- |
| 1차 정제 통과 | 1,411,994 | 결제 자체의 값은 정상 |
| 연쇄 격리 | − 679,530 | 상위 접수·진료가 격리되어 근거를 잃은 결제 |
| **최종 정제 DB** | **732,464** | 진료까지 끊김 없이 이어지는 결제 |

값 자체는 멀쩡해도, 어느 진료의 돈인지 설명할 수 없는 결제는 대사에 넣지 않았습니다. 남겨 두면 부모 없는 매출이 됩니다.

| 테이블 | 수신 | 1차 격리·제외 | 1차 정제 | 최종 DB |
| :--- | ---: | ---: | ---: | ---: |
| `payments` | 1,507,501 | 95,507 | 1,411,994 | 732,464 |
| `hospital_departments` | 2,000 | 71 | 1,929 | 1,870 |
| `departments` | 12 | 0 | 12 | 12 |

---

## 💰 4. Financial Reconciliation (3자 재정 대사)

### 4.1 두 개의 등식을 진료마다 확인합니다

| 대조 | 등식 | 결과 (496,863건) |
| :--- | :--- | :---: |
| **수납 ↔ 청구** | `결제 합 − 환불 합 = net_charge` | 불일치 **0건** |
| **처방 ↔ 청구** | `처방 금액 합 = gross_charge` | 불일치 **0건** |

| 항목 | 금액 |
| :--- | ---: |
| 총 결제액 | 19,568,700,200원 |
| 총 환불액 | − 187,079,340원 |
| **순수납액 = 순청구액** | **19,381,620,860원** |

### 4.2 직접 확인하기

DB를 만들지 않아도 됩니다. 저장소를 받은 뒤 맨 위 폴더에서 실행하면 위의 대사 결과가 나옵니다.

```bash
pip install duckdb
```

```python
import duckdb

D = "Database/data/team3_medallion"
print(duckdb.sql(f"""
WITH pay AS (
    SELECT encounter_id,
           SUM(CASE WHEN transaction_type = 'PAYMENT' THEN amount ELSE 0 END) AS paid,
           SUM(CASE WHEN transaction_type = 'REFUND'  THEN amount ELSE 0 END) AS refunded
    FROM read_csv('{D}/payments.csv', nullstr='NULL') GROUP BY encounter_id
), svc AS (
    SELECT encounter_id, SUM(line_amount) AS service
    FROM read_csv('{D}/encounter_services_part*.csv', nullstr='NULL') GROUP BY encounter_id
)
SELECT COUNT(*)                                                                AS encounters,
       SUM(paid) - SUM(refunded)                                               AS net_paid,
       SUM(net_charge)                                                         AS net_charge,
       COUNT(*) FILTER (WHERE paid - refunded IS DISTINCT FROM net_charge)     AS payment_gap,
       COUNT(*) FILTER (WHERE service IS DISTINCT FROM gross_charge)           AS service_gap
FROM read_csv('{D}/encounters.csv', nullstr='NULL')
LEFT JOIN pay USING (encounter_id)
LEFT JOIN svc USING (encounter_id)
"""))
```

| encounters | net_paid | net_charge | payment_gap | service_gap |
| ---: | ---: | ---: | ---: | ---: |
| 496,863 | 19,381,620,860 | 19,381,620,860 | 0 | 0 |

### 4.3 실제 함정: 조인 한 번에 매출이 3배가 됩니다

진료 1건에는 처방이 여러 줄, 결제도 여러 줄 붙습니다. 두 테이블을 바로 조인하면 결제가 처방 줄 수만큼 복제됩니다.

| 방식 | 결과 행 수 | 결제 합계 |
| :--- | ---: | ---: |
| ❌ `payments`와 `encounter_services`를 바로 조인 | 2,197,392 | **58,706,100,600원** |
| ✅ 진료 단위로 각각 합산한 뒤 1:1 조인 | 496,863 | **19,568,700,200원** |

오류 메시지 없이 숫자만 3배가 되는 유형이라, 합산 순서를 Silver 뷰 구조로 고정했습니다.

### 4.4 환불은 원결제까지 거슬러 올라갑니다

```sql
-- baek_silver_refund_links 의 판정 순서 (요약)
CASE
  WHEN p.payment_id IS NULL                 THEN 'MISSING_ORIGINAL'
  WHEN p.transaction_type <> 'PAYMENT'      THEN 'ORIGINAL_NOT_PAYMENT'
  WHEN r.encounter_id <> p.encounter_id     THEN 'DIFFERENT_OR_UNKNOWN_ENCOUNTER'
  WHEN r.transacted_at <= p.transacted_at   THEN 'REFUND_NOT_AFTER_PAYMENT'
  WHEN r.amount > p.amount                  THEN 'INVALID_AMOUNT'
  ELSE 'LINK_VALID'
END
```

최종 DB의 환불 **47,496건이 모두 `LINK_VALID`** 조건을 만족하고, 원결제별 누적 환불액이 결제액을 넘는 경우도 **0건**입니다. 원문은 [`01_build_silver_views.sql`](data_analysis/소주제_수납대사검증_및_창구업무복잡도최적화/01_build_silver_views.sql)에 있습니다.

---

## 📊 5. Audit Evidence (실제 기록으로 보는 증적)

### 5.1 맞는 기록: 진료 1건을 끝까지 따라가기

```json
{
  "encounter_id": "ENC_000500001",
  "services":  [6400, 21300, 14900],
  "gross_charge": 42600,
  "payments": [
    {"payment_id": "PAY_000500001", "type": "PAYMENT", "amount": 42600, "at": "2025-10-02 09:14:00"},
    {"payment_id": "PAY_001400001", "type": "REFUND",  "amount": 4260,  "at": "2025-10-02 10:09:00",
     "original_payment_id": "PAY_000500001"}
  ],
  "net_charge": 38340
}
```

- 처방 `6,400 + 21,300 + 14,900 = 42,600` → 총청구액과 일치
- 수납 `42,600 − 4,260 = 38,340` → 순청구액과 일치
- 환불은 같은 진료의 결제를 가리키고, 결제 55분 뒤에 발생

### 5.2 틀린 기록: 지우지 않고 이유와 위치를 남기기

```json
{
  "payment_id": "PAY_001000001",
  "encounter_id": "ENC_999999999",
  "transaction_type": "UNREGISTERED",
  "amount": "6300",
  "_file": "payments_2023-01.csv",
  "_csv_line": "3",
  "_issues": "UNREGISTERED:transaction_type;FK_MISSING:encounter_id"
}
```

원본 파일명과 줄 번호가 있어 **원천 시스템의 어느 줄인지** 바로 찾아갈 수 있습니다. `UNREGISTERED`를 결제로 추측해 바꿨다면 없는 매출 6,300원이 생겼을 기록입니다.

---

## 🧾 6. 분석: 차액은 0원인데 창구는 왜 바쁜가

금액이 맞는다는 결과와, 맞추기 위해 사람이 확인하는 일은 다른 문제입니다.

| 진료 유형 | 진료 수 | 비율 | 창구에서 확인할 것 |
| :--- | ---: | ---: | :--- |
| 단일 결제 | 261,262 | 52.58% | 청구액과 결제 1건 비교 |
| 분할 결제 | 188,105 | 37.86% | 여러 건을 합산해 비교 |
| 환불 발생 | 47,496 | 9.56% | 원결제를 찾아 금액과 시각 확인 |

| 진료 시작 시각 | 08시 | 09시 | 10시 | 11시 | 12시 | 13시 | 14시 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 진료 수 | 48,695 | 85,239 | 79,671 | 86,843 | 81,138 | 81,969 | 33,308 |
| 분할 결제 비율 | **60.5%** | 38.0% | 38.0% | 37.8% | 37.5% | 37.8% | 5.2% |
| 환불 비율 | 4.7% | 9.6% | 9.5% | 9.6% | 9.3% | 10.0% | **16.3%** |

- 진료의 **47.42%(235,601건)** 는 거래를 두 건 이상 확인해야 끝납니다.
- 08시에는 분할 결제, 14시에는 환불 비율이 가장 높습니다.

### 6.1 개선안: 어긋난 것만 사람이 다시 본다

차액 0원에 원결제까지 정상인 거래는 재확인을 줄이고, 차이나 보류가 있는 거래만 사람이 보는 방식입니다. 결제 1,749건 시나리오로 작업량을 비교했습니다.

<p align="center">
  <img src="data_visualization/소주제_수납대사검증_및_창구업무복잡도최적화/차트_3_수납복잡화_시나리오_작업시간_절감효과.png" alt="수납 확인 작업량 시뮬레이션" width="820">
</p>

| 시나리오 | 작업 시간 | 인일(1인 하루 360분) |
| :--- | ---: | ---: |
| 기본 2단계 | 20,937분 | 58.2 |
| 전부 재확인하는 3단계 | 46,920분 | 130.3 |
| 반복 재확인을 절반으로 축소 | 39,162.8분 | 108.8 (**−21.5**) |

> ⚠️ 원천 데이터에는 직원 작업 시간 기록이 없습니다. 위 시간은 **가정값으로 계산한 시뮬레이션**이며 실제 병원의 절감 실적이 아닙니다.

---

## 🧭 7. 한계와 다음 단계

| 한계 | 다음 단계 |
| :--- | :--- |
| 합성 데이터라 실제 병원의 오류 분포와 다를 수 있음 | 실제 정산 데이터로 규칙별 격리 비율 재확인 |
| 차액 0원은 **격리 후 남은 데이터**에 대한 결과 | 격리된 거래의 금액 규모를 함께 보고 |
| 정제와 대사를 수동으로 실행 | 스케줄러로 매일 실행하고 등식이 깨지면 알림 |
| 격리한 행을 원천에서 고쳐 되돌리는 절차가 없음 | 사유 코드별 재처리 흐름 추가 |

---

## 📂 8. Repository Structure

```text
.
├── data/cleaning/백선영_cleaning/        # 담당 테이블 정제 노트북 3개, 정제 명세서
├── data_analysis/소주제_수납대사검증…/     # Silver 7종 · Gold 3종 뷰 SQL, 대사 쿼리
├── data_visualization/소주제_수납대사검증…/ # 차트 코드, 대사 대시보드(Streamlit)
├── report/                              # 분석 보고서, 발표 자료
├── Database/                            # 정제 DB를 다시 만드는 CSV와 build_db.sql (팀 공용)
└── docs/TEAM_README.md                  # 팀 전체 README
```

| 문서 | 내용 |
| :--- | :--- |
| [수납 정제 노트북](data/cleaning/백선영_cleaning/payments_cleaning.ipynb) | 결제·환불 정제 코드 전체 |
| [정제·무결성 검증 명세서](data/cleaning/백선영_cleaning/수납_데이터클리닝_및_무결성검증_엔지니어링명세서.md) | 규칙과 건수의 상세 설명 |
| [Silver 뷰 SQL](data_analysis/소주제_수납대사검증_및_창구업무복잡도최적화/01_build_silver_views.sql) · [Gold 뷰 SQL](data_analysis/소주제_수납대사검증_및_창구업무복잡도최적화/02_build_gold_views.sql) | 대사 모델 원문 |
| [분석 보고서](report/소주제_수납대사검증_및_창구업무복잡도최적화_report.md) | 창구 업무 분석과 개선안 |
| [DB 다시 만들기](Database/README.md) | 빈 MySQL에 같은 DB를 복원하는 방법 |

**팀 역할**: 백선영(수납·진료과 정제, 수납 대사) · 황유민(의사·세션·접수) · 홍석환(진료·처방) · 박준범(환자·예약). 자세한 구분은 [팀 전체 README](docs/TEAM_README.md)에 있습니다.
