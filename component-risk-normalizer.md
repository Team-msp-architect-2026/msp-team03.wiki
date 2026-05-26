# ⚙️ 컴포넌트 — Risk Normalizer

> S3에 적재된 원본 데이터를 읽어 Risk Score Engine이 처리할 수 있는 포맷으로 정규화하는 컴포넌트다.

---

## 🎯 역할

Risk Normalizer는 수집과 계산 사이의 변환 계층이다.

```
Edge Agent
  → AWS IoT Core
  → S3 raw (JSON, 공장별 source_type별 파티션)
  → Risk Normalizer   ← 이 컴포넌트
  → Risk Score Engine 입력 포맷
  → Risk Score Engine
```

S3 raw 데이터는 공장·source_type별로 구조와 필드명이 다를 수 있다. Normalizer는 이 이질적인 원본을 Risk Score Engine이 기대하는 공통 구조로 변환한다. 변환 로직과 계산 로직을 분리함으로써, 계산 기준이 바뀌어도 원본 데이터를 보존한 채 재처리가 가능하다.

---

## 📥 입력

```text
s3://aegis-bucket-data/raw/{factory_id}/{source_type}/{date}/{message_id}.json
```

| source_type | 원본 내용 |
|---|---|
| `sensor` | temperature, humidity 등 환경 센서 값 |
| `system_status` | 노드 Ready 상태, 클러스터 전반 |
| `device_status` | 센서·카메라·마이크 장치 상태 |
| `workload_status` | Pod·Deployment 상태 |
| `heartbeat` | Edge Agent 생존 신호 |

---

## 📤 출력

정규화된 데이터는 Risk Score Engine의 입력 포맷으로 변환된다.

출력에 포함되는 핵심 필드:

```text
factory_id
source_type
source_timestamp
normalized_fields  (Risk Score Engine이 기대하는 구조)
message_id         (원본 추적용)
```

---

## 🔄 source_type별 정규화 기준

| source_type | 정규화 처리 |
|---|---|
| `sensor` | temperature, humidity를 표준 단위(celsius, percent)로 변환, 결측값 표시 |
| `system_status` | 노드 Ready 수 / 전체 수 비율 계산, NotReady 노드 목록 추출 |
| `device_status` | 장치별 정상·비정상 상태 플래그로 변환 |
| `workload_status` | Running Pod 수 / 전체 Pod 수, Restart Count 추출 |
| `heartbeat` | 마지막 수신 시각 기록, 미수신 여부 플래그 |

---

## 🗂️ 배치 기준

```
Data / Dashboard VPC
  └── Private App Subnet
        ├── Event Processor / Risk Normalizer   ← 이 컴포넌트
        └── Risk Score Engine
```

최신 목표 구조에서는 Risk Normalizer를 사용자 대시보드와 같은 Data / Dashboard VPC 처리 영역에 둔다. 전환 단계에서 Hub EKS `risk` namespace에 검증용으로 둘 수 있지만, 장기 기준은 Dashboard API가 조회하는 processed/latest 데이터와 같은 데이터 평면에 배치하는 것이다.

S3 데이터 접근은 네트워크 연결이 아니라 IAM 권한으로 제한한다. 원시 데이터는 `raw/` prefix에서 읽고, 처리 결과는 `processed/`와 `latest/`에 기록한다.

---

---

## 🔧 M4 구현 위치

초기 설계에서는 Risk Normalizer를 독립 서비스(K8s 또는 Lambda)로 두는 방안을 검토했다. M4 구현에서는 Lambda `data-processor` 내부 모듈로 통합했다.

| 항목 | 내용 |
|---|---|
| **구현 위치** | `apps/data-processor/processor/normalizer.py` |
| **실행 단위** | AWS Lambda (`data-processor`) — IoT Rule 이벤트로 트리거 |
| **분리 방식** | `factory_state` 메시지 → `normalize_factory_state()`, `infra_state` 메시지 → `normalize_infra_state()` |

`apps/risk-normalizer/` 디렉터리는 설계 검토용 placeholder로 남아 있으며, 실제 정규화 로직은 Lambda 내부에 있다.

---

> **관련 문서**
> - [⚙️ Edge Agent](component-edge-agent)
> - [⚙️ Risk Score Engine](component-risk-score-engine)
> - [💾 데이터 생명주기](architecture-data-lifecycle)
