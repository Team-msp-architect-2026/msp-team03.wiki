# 💾 데이터 생명주기

> 센서 데이터가 엣지에서 생성되어 클라우드 관제 화면에 반영될 때까지의 전체 흐름을 개괄한다.

---

## 🗺️ 전체 데이터 흐름

```
[엣지 수집]
InfluxDB (sensor/AI/audio)
Kubernetes API (node/pod/device)
          │
          ▼
[factory-a] factory-a-log-adapter
[factory-b/c] dummy generator
          │
          ▼ canonical JSON → outbox
          │
          ▼
edge-iot-publisher
          │ MQTT over TLS (X.509 cert)
          ▼
AWS IoT Core
    ├──▶ [원본 보존]
    │    S3 raw/{factory_id}/{source_type}/yyyy=.../mm=.../dd=.../
    │
    └──▶ [Lambda data-processor]
              ├──▶ DynamoDB aegis-factory-status (LATEST + HISTORY)
              │         └──▶ Dashboard API/Web (최신 상태 조회)
              └──▶ S3 processed/{factory_id}/{dataset}/yyyy=.../hh=.../
```

---

## 📂 로컬 스토리지 (엣지)

| 구성 요소 | 역할 |
|---|---|
| InfluxDB | safe_edge_db — 센서/AI/오디오 결과 보관 |
| AI Snapshot | worker2 hostPath — 카메라 캡처 결과 |
| Outbox | Longhorn PVC (factory-a) / hostPath (factory-b/c) — publish 버퍼 |

→ 상세: [💾 로컬 스토리지](architecture-local-storage)

---

## ☁️ 클라우드 스토리지

| 구성 요소 | 역할 |
|---|---|
| S3 `raw/` | IoT Rule 직접 적재, 원본 보존/재처리/감사 |
| S3 `processed/` | Lambda 정규화·Risk 계산 결과 |
| DynamoDB `aegis-factory-status` | LATEST 상태 (Dashboard 조회), HISTORY (48h TTL) |

→ 상세: [☁️ 클라우드 스토리지](architecture-cloud-storage)

---

## ⏱️ 데이터 반영 지연 기준

| 구간 | 목표 지연 |
|---|---|
| 센서 수집 → outbox 기록 | 수집 주기 기준 (3초 / 20초) |
| outbox → IoT Core 수신 | + 네트워크 지연 |
| IoT Core → S3 raw | 수 초 이내 |
| IoT Core → DynamoDB LATEST | 메시지 수신 후 1~5초 목표 |
| 장애 판정 → 관제 화면 반영 | 40~60초 이내 |

---

## 📡 IoT Topic 구조

```text
aegis/{factory_id}/{source_type}

예:
  aegis/factory-a/factory_state
  aegis/factory-a/infra_state
  aegis/factory-b/factory_state
  aegis/factory-c/infra_state
```

IoT Rule은 `aegis/+/+` 패턴으로 수신해 S3 `raw/` prefix에 자동 적재한다.

→ 상세: [📡 IoT 데이터 계약](architecture-iot-data-contract)

---

> **관련 문서**
> - [💾 로컬 스토리지](architecture-local-storage)
> - [☁️ 클라우드 스토리지](architecture-cloud-storage)
> - [📡 IoT 데이터 계약](architecture-iot-data-contract)
> - [⚙️ Lambda Data Processor](component-data-processor)
> - [🗄️ 데이터 모델](dashboard-data-model)
