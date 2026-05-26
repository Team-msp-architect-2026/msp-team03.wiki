# ⚙️ 컴포넌트 — Pipeline Status Aggregator

> IoT Core 수신 상태와 S3 적재 상태를 집계해 `pipeline_status`를 계산하는 컴포넌트다.

---

## 🎯 역할

Pipeline Status Aggregator는 데이터가 **이상한 것**과 데이터가 **오지 않는 것**을 구분한다.

```
AWS IoT Core 수신 기록
S3 적재 타임스탬프
Edge Agent heartbeat
  → Pipeline Status Aggregator   ← 이 컴포넌트
  → pipeline_status 계산
  → latest status store 반영
```

Risk Score Engine은 센서 이상, AI 이벤트, 노드 장애를 판정한다. 그러나 데이터가 아예 도착하지 않으면 이상인지 정상인지 판단 자체가 불가능하다. Pipeline Status Aggregator는 데이터 흐름 자체가 정상인지를 독립적으로 감시한다.

---

## 🔍 왜 별도 컴포넌트인가

Risk Score Engine은 수신된 데이터의 **값**을 분석한다. Pipeline Status Aggregator는 데이터가 **도착하고 있는지**를 분석한다.

| 판정 유형 | 담당 컴포넌트 |
|---|---|
| 센서 값 이상 (온도 초과 등) | Risk Score Engine |
| AI 이벤트 급증 | Risk Score Engine |
| 데이터 미수신 (heartbeat miss) | **Pipeline Status Aggregator** |
| S3 적재 지연 | **Pipeline Status Aggregator** |
| Edge Agent 연결 끊김 | **Pipeline Status Aggregator** |

두 판정을 분리하면 "데이터가 없어서 위험 판정 불가"와 "데이터가 있고 실제로 위험"을 관제 화면에서 명확히 구분해 표시할 수 있다.

---

## 📋 pipeline_status 항목

| 항목 | 내용 |
|---|---|
| heartbeat_miss | Edge Agent heartbeat 미수신 지속 시간 |
| s3_ingest_delay | IoT Core 수신 후 S3 적재까지 경과 시간 |
| iot_disconnect | IoT Core 연결 끊김 감지 |
| last_received_at | 마지막 메시지 수신 타임스탬프 |
| freshness_ok | 데이터 신선도 정상 여부 |

---

## 📤 출력

계산된 `pipeline_status`는 latest status store에 반영된다.

```text
latest status store
  └── {factory_id}
        ├── pipeline_status
        │     ├── heartbeat_miss: false
        │     ├── s3_ingest_delay_seconds: 8
        │     ├── last_received_at: "2026-05-07T..."
        │     └── freshness_ok: true
        └── risk_score / sensor_status / ...
```

Dashboard VPC의 Web/API는 이 데이터를 read-only IAM 권한으로 조회한다. Data / Dashboard VPC와 Control / Management VPC 사이에 VPC Peering을 두지 않는다.

---

## 🗂️ 배치 기준

```
Data / Dashboard VPC
  └── Private App Subnet
        └── Pipeline Status Aggregator   ← 이 컴포넌트
```

장기 기준은 데이터 파이프라인 상태 집계를 Data / Dashboard VPC 처리 영역에 두는 것이다. 다만 Hub EKS에서 배포/수집 경로를 먼저 검증하는 전환 단계에서는 `ops-support` namespace에 임시 배치할 수 있다. 핵심 원칙은 Dashboard가 제어 평면 API를 직접 호출하지 않고, 집계된 latest 상태만 읽는 것이다.

---

## 🔧 M4 구현 위치

초기 설계에서는 Pipeline Status Aggregator를 독립 서비스로 두는 방안을 검토했다. M4 구현에서는 Lambda `data-processor` 내부 모듈로 통합했다.

| 항목 | 내용 |
|---|---|
| **구현 위치** | `apps/data-processor/processor/pipeline_status.py` |
| **실행 단위** | AWS Lambda (`data-processor`) — 모든 메시지 처리 시 호출 |
| **판정 기준** | `last_infra_state_at` 기준 경과 시간: normal < 40s, warning 40~60s, critical > 60s |
| **출력** | DynamoDB LATEST 항목의 `pipeline_status` 필드에 병합 저장 |

`apps/pipeline-status-aggregator/` 디렉터리는 설계 검토용 placeholder로 남아 있으며, 실제 집계 로직은 Lambda 내부에 있다.

---

> **관련 문서**
> - [⚙️ Edge Agent](component-edge-agent)
> - [⚙️ Risk Score Engine](component-risk-score-engine)
> - [📺 관제 화면 — 사용자 플로우](dashboard-user-flow)
