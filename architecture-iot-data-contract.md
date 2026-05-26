# 📡 IoT 데이터 계약

> Edge data-plane이 AWS IoT Core로 전송하는 canonical JSON 포맷을 정의한다.
> 기준일: 2026-05-18 (source of truth)

---

## 🎯 목적

이 계약은 엣지와 클라우드 처리 사이의 경계를 고정한다.

- Edge는 원본 사실과 집계값만 보내고, 최종 위험 판단은 Lambda data-processor가 수행한다.
- IoT Core topic과 S3 raw partition을 단순하게 유지한다.
- AI 모델의 순간 오탐에 민감하지 않도록 최근 window 평균값을 보낸다.

---

## 📋 source_type 확정 과정

초기안은 `sensor`, `ai_result`, `node_status`, `workload_status`, `device_status`, `pipeline_heartbeat`를 각각 별도 topic으로 전송하는 구조였다.

다음 이유로 두 개로 통합했다.

| 결정 | 이유 |
|---|---|
| factory_state로 묶기 | Risk Score 입력을 하나의 메시지로 단순화, 3초 주기로 충분 |
| AI 즉시 이벤트 대신 window 평균 | 현재 모델이 충분히 안정적이지 않아 오탐 민감도가 높음 |
| pipeline_heartbeat 별도 제거 | 20초 infra_state 안에 포함해도 1분 내 health check 가능 |
| Edge 최종 판정 제거 | cloud-side threshold/정책 조정 유연성을 위해 score만 전달 |

최종 source_type:

```text
factory_state  — 3초 주기 (Risk Score 입력)
infra_state    — 20초 주기 (클러스터·노드·장치·파이프라인 상태)
```

---

## 📡 MQTT Topic

```text
aegis/{factory_id}/{source_type}
```

사용 topic 목록:

```text
aegis/factory-a/factory_state
aegis/factory-a/infra_state
aegis/factory-b/factory_state
aegis/factory-b/infra_state
aegis/factory-c/factory_state
aegis/factory-c/infra_state
```

---

## 🗂️ S3 Raw Path

IoT Rule이 메시지를 아래 경로로 저장한다.

```text
raw/{factory_id}/{source_type}/yyyy={YYYY}/mm={MM}/dd={DD}/{message_id}.json
```

예시:

```text
raw/factory-a/factory_state/yyyy=2026/mm=05/dd=14/factory-a:factory_state:worker2:2026-05-14T01:00:00Z.json
raw/factory-a/infra_state/yyyy=2026/mm=05/dd=14/factory-a:infra_state:cluster:2026-05-14T01:00:00Z.json
```

---

## 📦 공통 Envelope

모든 메시지는 같은 envelope 구조를 사용한다.

```json
{
  "schema_version": "0.1.0",
  "message_id": "factory-a:factory_state:worker2:2026-05-14T01:00:00Z",
  "factory_id": "factory-a",
  "node_id": "worker2",
  "environment_type": "physical-rpi",
  "input_module_type": "sensor",
  "source_type": "factory_state",
  "source_timestamp": "2026-05-14T01:00:00Z",
  "published_at": "2026-05-14T01:00:01Z",
  "data_plane_instance_id": "edge-iot-publisher-7f8c9d",
  "payload": {}
}
```

| 필드 | 설명 |
|---|---|
| `schema_version` | 메시지 스키마 버전 (`0.1.0`) |
| `message_id` | idempotency key. `{factory_id}:{source_type}:{node_id}:{source_timestamp}` |
| `factory_id` | `factory-a`, `factory-b`, `factory-c` |
| `node_id` | `master`, `worker1`, `worker2`, `cluster`, 또는 VM 노드 ID |
| `environment_type` | `physical-rpi`, `vm-mac`, `vm-windows` |
| `input_module_type` | `sensor` (factory-a), `dummy` (factory-b/c) |
| `source_type` | `factory_state` 또는 `infra_state` |
| `source_timestamp` | 원본 데이터 기준 시각 (UTC ISO 8601) |
| `published_at` | IoT Core publish 시각. edge-iot-publisher가 채움 |
| `data_plane_instance_id` | 메시지를 publish한 edge-iot-publisher 인스턴스 식별자 |

envelope 필드가 하나라도 없으면 Lambda data-processor가 `EnvelopeError`로 처리를 건너뛴다.

`message_id`는 local outbox 파일명, MQTT payload, S3 raw object key, DynamoDB `source_message_id`를 잇는 추적 키다. 같은 `message_id`를 재전송해도 cloud-side에서 동일하게 처리되도록 idempotent 설계됐다.

---

## 🏭 factory_state

Risk Score 계산용 데이터. 3초 주기로 전송한다.

센서값은 최근 3초 window의 평균값을 보낸다. AI 결과는 최근 N개 추론 결과의 평균 score로 보낸다.

```json
{
  "schema_version": "0.1.0",
  "message_id": "factory-a:factory_state:worker2:2026-05-14T01:00:00Z",
  "factory_id": "factory-a",
  "node_id": "worker2",
  "environment_type": "physical-rpi",
  "input_module_type": "sensor",
  "source_type": "factory_state",
  "source_timestamp": "2026-05-14T01:00:00Z",
  "published_at": "2026-05-14T01:00:01Z",
  "data_plane_instance_id": "edge-iot-publisher-7f8c9d",
  "payload": {
    "aggregation_window_seconds": 3,
    "sensor": {
      "sample_count": 5,
      "temperature_celsius_avg": 24.6,
      "humidity_percent_avg": 58.1,
      "pressure_hpa_avg": 1012.7
    },
    "ai_result": {
      "sample_count": 3,
      "fire_score": 0.0,
      "fall_score": 0.6667,
      "bend_score": 0.3333,
      "abnormal_sound": "none"
    }
  }
}
```

`abnormal_sound` 값 기준:
- 이상소음 감지 없음: `"none"`
- event_type 라벨 있음: 해당 라벨 (예: `"impact"`)
- 위험 감지는 있지만 라벨 없음: `"abnormal_sound"`

Lambda data-processor는 `factory_state.payload`의 아래 필드로 Risk Score를 계산한다.

```text
sensor.temperature_celsius_avg   → temperature risk
sensor.humidity_percent_avg      → humidity risk
ai_result.fire_score             → AI risk (peak of fire/fall/bend)
ai_result.fall_score
ai_result.bend_score
ai_result.abnormal_sound         → sound bonus
```

---

## 🖥️ infra_state

클러스터·노드·장치·워크로드·파이프라인 상태 확인용 데이터. 20초 주기로 전송한다.

```json
{
  "schema_version": "0.1.0",
  "message_id": "factory-a:infra_state:cluster:2026-05-14T01:00:00Z",
  "factory_id": "factory-a",
  "node_id": "cluster",
  "source_type": "infra_state",
  "payload": {
    "heartbeat": {
      "agent_status": "alive",
      "last_successful_publish_at": "2026-05-14T01:00:01Z",
      "last_checkpoint_timestamp": "2026-05-14T01:00:00Z",
      "publish_sequence": 12345
    },
    "cluster": {
      "cluster_name": "factory-a",
      "kubernetes_version": "v1.34.6+k3s1"
    },
    "nodes": [
      {
        "node_id": "worker2",
        "role": "sensor-ai-audio-preferred",
        "ready": true,
        "cpu_usage_percent": 44.8,
        "memory_usage_percent": 63.0,
        "disk_usage_percent": 45.5,
        "network_reachability": "ok"
      }
    ],
    "workloads": [
      {
        "namespace": "ai-apps",
        "name": "safe-edge-integrated-ai",
        "status": "Running",
        "ready": true,
        "restart_count": 0,
        "node_id": "worker2"
      }
    ],
    "devices": {
      "bme280": { "available": true, "last_seen_at": "2026-05-14T01:00:00Z" },
      "camera": { "available": true, "last_seen_at": "2026-05-14T01:00:00Z" },
      "microphone": { "available": true, "last_seen_at": "2026-05-14T01:00:00Z" }
    }
  }
}
```

`pipeline_heartbeat`는 별도 topic으로 보내지 않는다. `infra_state.payload.heartbeat`에 포함한다.

Lambda data-processor는 `infra_state` 수신 시각을 기준으로 `pipeline_status`를 계산한다.

---

## 📏 Null / 결측값 정책

| 상황 | 처리 |
|---|---|
| 센서 읽기 실패 | `sample_count: 0`, 수치 필드는 `null` |
| AI 추론 실패 | `sample_count: 0`, score 필드는 `null` |
| 장치 없음 | `available: false`, `last_seen_at: null` |
| 노드/워크로드 조회 실패 | 빈 배열 `[]` |
| 상태 문자열 불명 | `"unknown"` |

필드 삭제보다 명시적 `null`, `false`, `"unknown"`, 빈 배열을 선호한다. envelope 필드는 `null` 허용 안 함.

---

## 💬 Local Spool/Outbox

Edge adapter와 generator는 IoT Core에 직접 publish하지 않고 local spool에 파일을 남긴다.

```text
/var/lib/aegis/outbox/           — publish 대기 파일 ({message_id}.json)
/var/lib/aegis/outbox/tmp/       — 원자적 쓰기 임시 파일
/var/lib/aegis/outbox/quarantine/ — 스키마 검증 실패 파일
```

edge-iot-publisher는 `outbox/`의 `.json` 파일을 scan해 IoT Core publish 후 성공하면 삭제한다. publish 실패 시 파일을 보존하고 exponential backoff로 재시도한다.

---

## 📊 트래픽 추산

| source_type | compact JSON | 주기 | 공장 1개 하루 |
|---|---|---|---|
| `factory_state` | 약 0.6 KB | 3초 | 약 18 MB |
| `infra_state` | 약 1.6 KB | 20초 | 약 7 MB |
| 합계 | — | — | 약 25 MB |

3개 공장 합산 하루 약 75 MB. IoT Core / S3 병목보다 처리 단순성이 우선이다.

---

> **관련 문서**
> - [⚙️ Edge Agent](component-edge-agent)
> - [⚙️ Lambda Data Processor](component-data-processor)
> - [💾 데이터 생명주기](architecture-data-lifecycle)
> - [🏛️ ADR — IoT Core 채택](adr-iot-core)
