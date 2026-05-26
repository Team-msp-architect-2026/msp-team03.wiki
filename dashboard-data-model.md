# 📺 관제 화면 — 데이터 모델

> 현재 factory-a 대시보드가 사용하는 InfluxDB 모델과 후속 Hub 관제 화면을 위한 데이터 모델을 정의한다.

---

## 🗄️ 현재 모델 — factory-a InfluxDB

Database: `safe_edge_db` / Retention: 1일

### measurement 구조

| measurement | field | 값 | 용도 |
|---|---|---|---|
| `environment_data` | `temperature` | float (celsius) | 환경 온도 |
| `environment_data` | `humidity` | float (percent) | 환경 습도 |
| `environment_data` | `pressure` | float (hPa) | 환경 기압 |
| `ai_detection` | `fire_detected` | 0 또는 1 | 화재 감지 |
| `ai_detection` | `fallen_detected` | 0 또는 1 | 넘어짐 감지 |
| `ai_detection` | `bending_detected` | 0 또는 1 | 굽힘 감지 |
| `acoustic_detection` | `is_danger` | 0 또는 1 | 이상 소음 감지 |

### Grafana query 패턴

환경 센서 (Time series):

```sql
SELECT mean("temperature")
FROM "environment_data"
WHERE $timeFilter
GROUP BY time($__interval)
fill(null)
```

AI/소리 최근 N개 상태 (Stat):

```sql
SELECT "fire_detected"
FROM "ai_detection"
WHERE $timeFilter
ORDER BY time DESC
LIMIT 10
```

최근 10개 평균 → 0.0~0.2 안전 / 0.3~0.7 주의 / 0.8~1.0 위험으로 매핑한다.

Prometheus는 Node Exporter Full Dashboard(ID `1860`)를 그대로 사용한다.

---

## 📝 2026-05-13 멘토링 반영

### 기존 초안

기존 데이터 모델 초안은 factory-a의 InfluxDB 모델과 후속 Hub latest status store 후보를 함께 정리했다.

### 변경 이유

멘토링에서는 Dashboard의 준실시간성 기준과 latest status 저장소의 역할을 명확히 해야 한다는 피드백이 있었다. 또한 일일 운영 리포트를 MVP 최소 범위로 포함하는 방향이 추가됐다.

### 보강 방향

S3 raw는 Dashboard 카드 조회용이 아니라 원본 보존과 리포트 입력으로 둔다. Dashboard API는 latest status store를 read-only로 조회하고, DailyReport 모델을 별도로 두어 리포트 초안과 모델/설정 업데이트 후보를 표현한다.

---

## 🏗️ Hub latest status store — DynamoDB

M4 구현에서 latest status store는 **DynamoDB**로 확정됐다. IoT Core 수신 후 Lambda `data-processor`가 LATEST 항목을 갱신한다.

준실시간 Dashboard 카드에는 S3 raw를 직접 사용하지 않는다. Lambda가 DynamoDB LATEST 항목을 갱신하고, S3 raw는 원본 보존과 재처리, 일일 리포트 입력으로 사용한다.

### DynamoDB 테이블 스키마

```
테이블명: aegis-factory-status (ap-south-1)
pk: FACTORY#{factory_id}
sk: LATEST (최신 상태) / HISTORY#STATE#{timestamp} (이력, TTL 48h)
```

LATEST 항목 주요 필드:

```text
factory_id          string   "factory-a"
factory_state       map      normalize_factory_state() 결과 (센서·AI 값)
infra_state         map      normalize_infra_state() 결과 (노드·워크로드 상태)
risk                map      score, level, top_causes, calculated_at
pipeline_status     map      status, latest_infra_state_age_seconds
last_factory_state_at  timestamp
last_infra_state_at    timestamp
updated_at          timestamp
schema_version      string
```

### risk 필드 구조

```text
score               float    0~100 (높을수록 안전)
level               string   "safe" | "warning" | "danger"
top_causes          list     [{field, value, contribution}, ...]
calculated_at       timestamp
calculation_version string   "risk-v0.2.0"
```

판정 기준: safe ≥ 85, warning 50~84, danger < 50

### pipeline_status 필드 구조

```text
status                       string   "normal" | "warning" | "critical"
latest_infra_state_age_seconds  int   마지막 infra_state 수신 후 경과 초
```

판정 기준: normal < 40s, warning 40~60s, critical > 60s

### FactorySummary

공장 전체 위험 상태 요약. DynamoDB LATEST 항목의 `risk`·`pipeline_status`·`updated_at` 필드에서 조합한다.

```text
factory_id          string   "factory-a"
display_name        string   "Factory A"
risk_score          float    0~100 (DynamoDB risk.score)
status              string   "safe" | "warning" | "danger" (DynamoDB risk.level)
top_causes          list     주요 원인 필드 목록 (DynamoDB risk.top_causes)
pipeline_status     string   "normal" | "warning" | "critical"
updated_at          timestamp
```

### SensorObservation

필드별 최신 센서 값과 상태.

```text
factory_id          string
field_name          string   "temperature" | "humidity" | ...
value               float
unit                string   "celsius" | "percent" | ...
normalized_score    float    이 필드의 위험도 기여값
status              string   "safe" | "warning" | "danger"
source_timestamp    timestamp
```

### DeviceStatus

카메라·마이크·센서 장치별 연결 상태.

```text
factory_id          string
device_type         string   "camera" | "mic" | "bme280"
is_connected        bool
last_seen_at        timestamp
```

### PipelineStatus

데이터 수집 파이프라인 정상 여부.

```text
factory_id          string
heartbeat_miss      bool
s3_ingest_delay_s   int      S3 적재 지연 (초)
iot_connected       bool
last_received_at    timestamp
freshness_ok        bool
```

### RiskState

Risk Score Engine이 계산한 공장별 최신 위험 상태.

```text
factory_id          string
risk_score          float
status              string   "safe" | "warning" | "danger"
field_scores        map      필드별 가중치 적용 점수
score_delta_10m     float
calculated_at       timestamp
```

### RecentLog

상태 변화 이력.

```text
factory_id          string
event_type          string   "status_change" | "heartbeat_miss" | "deploy" | ...
message             string
occurred_at         timestamp
```

### DailyReport

하루 1회 생성하는 운영 리포트 초안이다. MVP에서는 자동 조치가 아니라 운영자가 검토할 요약과 후보 제안을 만드는 범위로 제한한다.

```text
report_id           string
report_date         date
factory_ids         list
summary             string
risk_highlights     list
ai_review_notes     list     Edge AI 실패/불확실 사례 후보
image_refs          list     S3 image/object reference
recommended_actions list     모델/설정 업데이트 후보
created_at          timestamp
```

---

## 🔌 후속 Dashboard API 후보 엔드포인트

Dashboard API는 Spoke K3s, ArgoCD, Control / Management VPC 내부 서비스를 직접 호출하지 않는다. latest status store와 S3 processed/latest prefix를 read-only로 조회한다.

| 엔드포인트 | 용도 |
|---|---|
| `GET /api/factories/summary` | 전체 공장 위험 카드 데이터 |
| `GET /api/factories/{factory_id}/sensors` | 공장별 센서 현황 |
| `GET /api/systems/abnormal` | 이상 시스템 목록 |
| `GET /api/logs/recent` | 최근 이벤트 로그 |
| `GET /api/pipeline/status` | 파이프라인 상태 |
| `GET /api/reports/daily` | 일일 운영 리포트 목록 |
| `GET /api/reports/daily/{report_id}` | 일일 운영 리포트 상세 |

접근 경로:

```
Route53 → ALB → WAF/Auth → Dashboard API → latest status store / S3 processed
```

---

## ⏱️ 목표 반영 지연

| 상황 | 목표 |
|---|---|
| IoT Core 수신 후 latest store 반영 | 1 ~ 5초 목표 |
| 일반 상태 변화 | 10 ~ 35초 이내 반영 |
| 장애 판정 | 40 ~ 60초 이내 반영 |

이 목표는 준실시간 관제 기준이며, 실제 판정값은 factory별 전송 주기, payload 크기, 초당 이벤트 수를 측정해 보정한다.

---

> **관련 문서**
> - [📺 관제 화면 — 화면 구성 계획](dashboard-screen-design)
> - [⚙️ Risk Score Engine](component-risk-score-engine)
> - [💾 데이터 생명주기](architecture-data-lifecycle)
