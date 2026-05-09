# 💾 데이터 생명주기

> Aegis-Pi에서 센서 데이터가 생성되어 관제 화면에 반영될 때까지의 전체 흐름과 보존 정책을 정리한다.

---

## 🗺️ 전체 데이터 흐름

```
[수집]
센서 (BME280 / Camera / Mic)
AI 추론 결과 (Vision / Audio)
    │
    ▼
[로컬 저장 — Hot Tier]
InfluxDB safe_edge_db
보존 기간: 1일
    │
    ├──▶ Grafana 현장 대시보드 (실시간 확인)
    │
    ▼
[클라우드 송신]
Edge Agent
    │  MQTT over TLS (IoT 인증서)
    ▼
AWS IoT Core
    │  IoT Rule
    ▼
[클라우드 저장 — Cold Tier]
S3 Bucket: aegis-bucket-data
    raw/{factory_id}/...
    │
    ▼
[처리 - Data / Dashboard VPC]
Event Processor / Risk Normalizer → Risk Score Engine
    │
    ├──▶ S3 processed/{factory_id}/...
    └──▶ latest status store 또는 S3 latest
                │
                ▼
         [관제 화면]
         Dashboard VPC Web/API
         (read-only 조회)
```

---

## 🔥 로컬 Hot Tier — InfluxDB

공장 엣지에서 수집된 데이터는 우선 로컬 InfluxDB에 저장된다.

| 항목 | 값 |
|---|---|
| **Database** | `safe_edge_db` |
| **보존 기간** | 1일 (retention policy) |
| **스토리지** | Longhorn PVC (worker 노드 간 복제) |
| **접근** | Grafana 현장 대시보드 직접 쿼리 |

### InfluxDB Measurement 구조

| Measurement | 용도 | 주요 Field |
|---|---|---|
| `environment_data` | BME280 환경 센서 | `temperature`, `humidity`, `pressure` |
| `ai_detection` | 영상 기반 AI 감지 결과 | `fire_detected`, `fallen_detected`, `bending_detected` |
| `acoustic_detection` | 소리 기반 이상 감지 | `is_danger` |

### AI 상태 해석 기준

`ai_detection`, `acoustic_detection`의 값(0 또는 1)은 최근 N개의 평균으로 환산해 상태를 표현한다.

| 평균값 범위 | 상태 |
|---|---|
| 0.0 ~ 0.2 | 🟢 안전 |
| 0.3 ~ 0.7 | 🟡 주의 |
| 0.8 ~ 1.0 | 🔴 위험 |

---

## 🖼️ AI 스냅샷 보존 정책

AI 이벤트 발생 시 저장되는 이미지 스냅샷은 별도 보존 정책으로 관리된다.

```
AI 이벤트 발생
    │
    ▼
/app/snapshots (컨테이너 내부)
    │ hostPath 마운트
    ▼
/var/lib/safe-edge/snapshots (노드 로컬)
```

| 정책 | 내용 |
|---|---|
| **24시간 cleanup** | sidecar 컨테이너가 24시간 초과 jpg/jpeg/png 삭제 |
| **일일 전체 purge** | 매일 03:00 KST, master OS cron 기준으로 worker1/worker2 로컬 디렉터리 정리 |

> ⚠️ AI 스냅샷은 node-local hostPath 저장 방식이므로 노드 장애 시 해당 노드의 스냅샷은 유실된다. 장기 보존이 필요한 이벤트는 별도 처리 필요 (후속 단계).

---

## ❄️ 클라우드 Cold Tier — S3

IoT Core를 통해 수집된 데이터는 S3에 계층화되어 저장된다.

| S3 Prefix | 내용 | 생산자 | 소비자 |
|---|---|---|---|
| `raw/{factory_id}/` | IoT Core에서 수신한 원시 데이터 | IoT Rule | Risk Normalizer |
| `processed/{factory_id}/` | 정규화·판단 처리 결과 | Event Processor / Risk Score Engine | Dashboard API |
| `latest/{factory_id}/` | 공장별 최신 상태 스냅샷 | Risk Score Engine | Dashboard API |

```
S3 Bucket: aegis-bucket-data (ap-south-1)
├── raw/
│   ├── factory-a/
│   ├── factory-b/
│   └── factory-c/
├── processed/
│   ├── factory-a/
│   ├── factory-b/
│   └── factory-c/
└── latest/
    ├── factory-a/
    ├── factory-b/
    └── factory-c/
```

---

## 📡 IoT Topic 구조

Edge Agent가 AWS IoT Core로 데이터를 발행할 때 사용하는 topic 체계다.

```
aegis/{factory_id}/{source_type}

예시:
  aegis/factory-a/sensor
  aegis/factory-a/system_status
  aegis/factory-a/device_status
  aegis/factory-a/workload_status
  aegis/factory-a/heartbeat
  aegis/factory-b/sensor
  aegis/factory-b/heartbeat
  aegis/factory-c/sensor
  aegis/factory-c/heartbeat
```

IoT Rule은 topic 패턴 `aegis/+/+`를 수신해 S3 `raw/` prefix에 자동 적재한다.

---

## ⏱️ 데이터 반영 지연 기준

| 구간 | 목표 지연 |
|---|---|
| 센서 수집 → InfluxDB 저장 | 즉시 (수집 주기 기준) |
| Edge Agent → IoT Core → S3 | 수 초 이내 |
| Risk Score 계산 → latest store | 전체 10 ~ 35초 이내 |
| 장애 판정 → 관제 화면 반영 | 40 ~ 60초 이내 |

---

> **관련 문서**
> - [⚙️ Edge Agent](component-edge-agent)
> - [⚙️ Risk Normalizer](component-risk-normalizer)
> - [🗄️ 데이터 모델](dashboard-data-model)
