# ☁️ 아키텍처 — 클라우드 스토리지

> AWS Hub에서 IoT 데이터를 보관하는 클라우드 스토리지 구성이다. S3 raw/processed와 DynamoDB latest status를 다룬다.

---

## 🗂️ 스토리지 구성 요약

```text
AWS IoT Core
  → IoT Rule (SQL SELECT *)
  → S3: raw/{factory_id}/{source_type}/yyyy=.../mm=.../dd=.../
  → Lambda data-processor (trigger)
      → DynamoDB: aegis-factory-status (LATEST + HISTORY)
      → S3: processed/{factory_id}/{dataset}/yyyy=.../mm=.../dd=.../hh=.../
```

---

## 🪣 S3 버킷: aegis-bucket-data

### raw/ — IoT Rule 직접 적재

원본 MQTT payload를 IoT Rule이 가공 없이 S3에 기록한다.

```text
s3://aegis-bucket-data/
└── raw/
    └── {factory_id}/
        └── {source_type}/
            └── yyyy={year}/
                └── mm={month}/
                    └── dd={day}/
                        └── {message_id}.json
```

예시:
```text
raw/factory-a/factory_state/yyyy=2026/mm=05/dd=20/uuid-abc.json
raw/factory-b/infra_state/yyyy=2026/mm=05/dd=20/uuid-def.json
```

### processed/ — Lambda 변환 결과

Lambda data-processor가 정규화·Risk 계산 후 저장한다.

```text
└── processed/
    └── {factory_id}/
        └── {dataset}/
            └── yyyy={year}/
                └── mm={month}/
                    └── dd={day}/
                        └── hh={hour}/
                            └── {message_id}.json
```

dataset 종류:

| dataset | 내용 |
|---|---|
| `factory_state_normalized` | 정규화된 센서/AI 값 |
| `risk_score` | Risk Score, level, top_causes |
| `pipeline_status` | 파이프라인 수집 상태 |

---

## 🗄️ DynamoDB: aegis-factory-status

Lambda data-processor가 각 factory의 최신 상태와 이력을 기록한다.

### 테이블 구조

| 키 | 값 |
|---|---|
| Table | `aegis-factory-status` |
| Partition Key | `pk` = `FACTORY#{factory_id}` |
| Sort Key | `sk` |
| Streams | 활성화 (M6 Dashboard 조회 기반) |

### LATEST 아이템 (sk = LATEST)

```json
{
  "pk": "FACTORY#factory-a",
  "sk": "LATEST",
  "factory_id": "factory-a",
  "last_factory_state_at": "2026-05-20T10:00:00Z",
  "last_infra_state_at": "2026-05-20T10:00:05Z",
  "sensor": {
    "temperature_celsius_avg": 25.3,
    "humidity_percent_avg": 60.1,
    "pressure_hpa_avg": 1013.2
  },
  "ai_result": {
    "fire_score": 0.0,
    "fall_score": 0.33,
    "bend_score": 0.0,
    "abnormal_sound": "none"
  },
  "risk": {
    "score": 88.5,
    "level": "safe",
    "top_causes": [],
    "calculation_version": "risk-v0.2.0"
  },
  "pipeline_status": {
    "status": "normal",
    "age_seconds": 12
  }
}
```

### HISTORY 아이템 (TTL 48시간)

```text
sk = HISTORY#STATE#{ISO8601 timestamp}
```

LATEST 갱신 시마다 이전 상태를 HISTORY로 기록한다. 48시간 TTL로 자동 삭제된다.

---

## 🔒 Foundation 영속 리소스

DynamoDB는 EKS destroy와 무관하게 보존해야 한다. Foundation에서 관리한다.

```text
infra/foundation/  ← DynamoDB 포함
infra/hub/         ← EKS, VPC, NAT (destroyable)
```

→ 상세 결정 근거: [🏛️ ADR — DynamoDB: data-pipeline → foundation](adr-dynamodb-to-foundation)

---

> **관련 문서**
> - [💾 로컬 스토리지](architecture-local-storage)
> - [💾 데이터 생명주기](architecture-data-lifecycle)
> - [⚙️ Lambda Data Processor](component-data-processor)
> - [📋 S3 구조 참조](reference-s3-structure)
> - [🏛️ ADR — DynamoDB: data-pipeline → foundation](adr-dynamodb-to-foundation)
