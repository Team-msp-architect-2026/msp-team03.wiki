# ⚙️ 컴포넌트 — Risk Score Engine

> 공장별 Risk Score를 계산하고, 관제 화면이 조회할 latest status store를 갱신하는 컴포넌트다.

---

## 🎯 역할

Risk Score Engine은 Aegis-Pi 데이터 플레인의 최종 처리 단계다.

```
Risk Normalizer
  → 정규화된 payload
  → Risk Score Engine   ← 이 컴포넌트
  → S3 processed        (장기 보존·재처리용)
  → latest status store 또는 S3 latest (Dashboard VPC 조회용)
  → Prometheus-compatible metrics (AMP/Grafana 선택 노출)
```

단일 메시지 변환이 아니라 **공장별 최근 상태를 유지하는 상태 기반 계산**을 수행한다. 이전 상태와 현재 상태를 비교해 score_delta, 상태 전환(안전 → 주의 → 위험)을 판정한다.

---

## 📊 Risk Score 계산 구조

Risk Score는 8개 입력 필드의 가중 합산으로 산출된다.

| 필드 | 가중치 | 단위 | 의미 |
|---|---|---|---|
| `node_status` | 20% | status | 노드 Ready 비율 |
| `temperature` | 15% | celsius | 환경 온도 |
| `pod_health` | 15% | status | Running Pod 비율 |
| `data_freshness` | 15% | seconds | 마지막 수신 후 경과 시간 |
| `humidity` | 10% | percent | 환경 습도 |
| `ai_event_rate` | 10% | events/hour | AI 이벤트 발생 빈도 |
| `storage_pressure` | 10% | percent | 스토리지 사용률 |
| `network_reachability` | 5% | status | 네트워크 도달 가능 여부 |

`camera_snapshot`과 `audio_level`은 `display: true`로 화면에는 표시하지만 `risk_enabled: false`로 Score 계산에는 포함하지 않는다.

---

## ⚖️ 가중치 적용 방식

가중치는 `configs/runtime/runtime-config.yaml`의 `global.fields` 섹션에 정의한다.

공장별로 가중치를 다르게 설정할 수 있다. 예를 들어 factory-c는 `network_reachability` 가중치를 5%에서 10%로 높이고 `storage_pressure`를 10%에서 5%로 낮춘다. 재정의하지 않은 필드는 global 기본값을 따른다.

```yaml
global:
  risk_score:
    max_total_weight: 100   # risk_enabled=true 필드 합산 기준

factories:
  factory-c:
    fields:
      network_reachability:
        weight: 10
      storage_pressure:
        weight: 5
```

---

## 🟢 판정 기준

| 상태 | Score 범위 | 표시 |
|---|---|---|
| 안전 | 낮음 | 🟢 안전 |
| 주의 | 중간 | 🟡 주의 |
| 위험 | 높음 | 🔴 위험 |

정확한 threshold는 `runtime-config.yaml` 내 공장 프로파일 dummy_data 설정(warning_threshold, critical_threshold)을 기준으로 결정된다.

---

## 📤 출력

### S3 processed

장기 보존 및 재처리 목적으로 저장된다.

```text
s3://aegis-bucket-data/processed/risk-score/{factory_id}/{date}/{message_id}.json
```

### latest status store

Dashboard VPC의 Web/API가 최신 상태를 빠르게 조회하기 위한 저장소다.

```text
저장 방식: latest object/table 중 MVP 구현에서 확정
조회 방식: Dashboard API IAM read-only 권한
```

각 공장의 최신 Risk Score, 상태(안전/주의/위험), 필드별 현황, top causes를 포함한다.

### Prometheus-compatible metrics (선택)

AMP/Grafana에서 Risk 결과를 함께 시각화할 수 있도록 Prometheus metric을 노출할 수 있다.

```text
aegis_factory_risk_score{factory_id="factory-a"} 42.5
aegis_factory_status{factory_id="factory-a", status="warning"} 1
```

---

## 🗂️ 배치 기준

```
Data / Dashboard VPC
  └── Private App Subnet
        ├── Event Processor / Risk Normalizer
        └── Risk Score Engine   ← 이 컴포넌트
```

최신 목표 구조에서는 Risk Engine을 1번 Data / Dashboard VPC 처리 영역에 둔다. 전환/검증 단계에서는 Hub EKS `risk` namespace에 임시 배치할 수 있지만, 사용자 Dashboard API와 같은 데이터 평면에서 processed/latest 결과를 관리하는 방향이 장기 기준이다.

---

## 🔧 M4 구현 위치

초기 설계에서는 Risk Score Engine을 독립 서비스로 두는 방안을 검토했다. M4 구현에서는 Lambda `data-processor` 내부 모듈로 통합했다.

| 항목 | 내용 |
|---|---|
| **구현 위치** | `apps/data-processor/processor/risk.py` |
| **실행 단위** | AWS Lambda (`data-processor`) — `factory_state` 메시지 수신 시 호출 |
| **출력** | DynamoDB `aegis-factory-status` 테이블 LATEST 항목 + S3 `processed/{factory_id}/risk_score/` |

### MVP 활성 필드

M4 MVP에서는 환경 센서·AI 관련 3개 필드만 활성화되어 있다. 인프라 기반 지표는 M6에서 추가한다.

| 필드 | 가중치 | M4 상태 |
|---|---|---|
| `temperature` | 15% | ✅ 활성 |
| `humidity` | 10% | ✅ 활성 |
| `ai_event_rate` | 10% | ✅ 활성 |
| `node_status` | 20% | ⏳ M6 추가 예정 |
| `pod_health` | 15% | ⏳ M6 추가 예정 |
| `data_freshness` | 15% | ⏳ M6 추가 예정 |
| `storage_pressure` | 10% | ⏳ M6 추가 예정 |
| `network_reachability` | 5% | ⏳ M6 추가 예정 |

현재 유효 가중치 합은 35%이며, Score는 이 범위 내에서 100점 만점으로 환산된다.

`apps/risk-score-engine/` 디렉터리는 설계 검토용 placeholder로 남아 있으며, 실제 계산 로직은 Lambda 내부에 있다.

---

> **관련 문서**
> - [⚙️ Risk Normalizer](component-risk-normalizer)
> - [📊 핵심 개념 — Risk Score 모델](concept-risk-score)
> - [📺 관제 화면 — 데이터 모델](dashboard-data-model)
