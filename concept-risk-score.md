# 📊 핵심 개념 — Risk Score 모델

> 공장별 위험 수준을 정량화하는 Risk Score의 구성 지표, 가중치, 판정 기준을 정리한다.

---

## 🎯 Risk Score란

**Risk Score**는 공장의 현재 위험 수준을 0~100 범위의 단일 수치로 표현한 값이다.

센서 온도 하나, 노드 상태 하나만으로는 "지금 이 공장이 얼마나 위험한가?"를 판단하기 어렵다.  
Risk Score는 **여러 지표를 가중 합산**해 종합적인 위험도를 계산하고,  
관제 담당자가 여러 공장을 **한 눈에 비교**할 수 있도록 만든다.

```
센서 지표    │ temperature, humidity
시스템 지표  │ node_status, pod_health
파이프라인   │ data_freshness, network_reachability
운영 지표    │ ai_event_rate, storage_pressure
             ↓
        가중 합산 계산
             ↓
      Risk Score (0 ~ 100)
             ↓
    🟢 안전  /  🟡 주의  /  🔴 위험
```

---

## ⚖️ 8개 입력 지표 & 가중치

| 지표 | 가중치 | 단위 | 설명 |
|---|---|---|---|
| `node_status` | **20%** | status | 클러스터 노드 Ready 여부 |
| `temperature` | **15%** | celsius | 현장 온도 |
| `pod_health` | **15%** | status | 핵심 워크로드 Pod 상태 |
| `data_freshness` | **15%** | seconds | 마지막 데이터 수신 후 경과 시간 |
| `humidity` | **10%** | percent | 현장 습도 |
| `ai_event_rate` | **10%** | events/hour | AI 이상 감지 이벤트 발생 빈도 |
| `storage_pressure` | **10%** | percent | 스토리지 사용률 |
| `network_reachability` | **5%** | status | 네트워크 도달 가능 여부 |
| **합계** | **100%** | | |

> ⚠️ `camera_snapshot`, `audio_level`은 `display: true`이지만 `risk_enabled: false`로 설정되어 있어 Score 계산에는 포함되지 않는다. 관제 화면에는 표시되지만 위험도 산정에는 제외된다.

---

## 🚦 위험 판정 기준

계산된 Risk Score는 3단계로 분류된다.

| 상태 | 기준 | 설명 |
|---|---|---|
| 🟢 **안전** | 낮은 Risk Score | 모든 지표가 정상 범위 내 |
| 🟡 **주의** | 중간 Risk Score | 일부 지표에서 경계값 초과 |
| 🔴 **위험** | 높은 Risk Score | 다수 지표 이상 또는 핵심 지표 임계값 초과 |

---

## 🏭 공장 프로파일

각 공장은 운영 환경에 따라 별도 프로파일을 가진다.  
동일한 Risk Score 모델을 사용하지만, **임계값과 더미 데이터 기준**이 다르게 설정된다.

### factory-a (운영형 · Raspberry Pi)

```yaml
spoke_type: production-edge
input_module_type: real
dummy_data:
  enabled: false
```

실제 센서(BME280, 카메라, 마이크)에서 데이터를 수집한다.  
모든 지표가 실측값 기반으로 계산된다.

### factory-b (테스트베드 · Mac mini VM)

```yaml
spoke_type: testbed
environment_type: vm-mac
input_module_type: dummy
dummy_data:
  profile: stable-lab
  temperature_celsius:
    baseline: 24.5  # 안정적인 실내 환경 시뮬레이션
    warning_threshold: 32.0
    critical_threshold: 38.0
  ai_event_rate_per_hour:
    baseline: 2
    anomaly_probability: 0.03
```

안정적인 환경을 시뮬레이션하는 `stable-lab` 프로파일을 사용한다.  
낮은 이상 발생 확률로 **정상 운영 상태 검증**에 활용한다.

### factory-c (테스트베드 · Windows VM)

```yaml
spoke_type: testbed
environment_type: vm-windows
input_module_type: dummy
dummy_data:
  profile: noisy-vm
  temperature_celsius:
    baseline: 27.0  # 더 높은 기준 온도
    warning_threshold: 33.0
    critical_threshold: 39.0
  ai_event_rate_per_hour:
    baseline: 4           # factory-b보다 2배 높은 이벤트 빈도
    anomaly_probability: 0.06
  network_loss_probability: 0.03   # 네트워크 불안정 시뮬레이션
```

이상 발생 확률이 높은 `noisy-vm` 프로파일을 사용한다.  
**경계 상태 및 위험 판정 로직 검증**에 활용한다.

---

## 🔧 설정 구조

Risk Score 가중치와 공장 프로파일은 `configs/runtime/runtime-config.yaml`에서 중앙 관리한다.

```yaml
global:
  risk_score:
    max_total_weight: 100     # risk_enabled 지표 가중치 합은 100 이하
  fields:
    node_status:
      risk_enabled: true
      weight: 20
    camera_snapshot:
      risk_enabled: false     # 표시만 하고 Score에 미포함
      weight: 0

factories:
  factory-c:
    fields:
      network_reachability:
        weight: 10            # 공장별 가중치 오버라이드 가능
      storage_pressure:
        weight: 5
```

공장별로 특정 지표의 가중치를 오버라이드할 수 있어,  
운영 환경의 특성에 맞게 위험도 계산을 조정할 수 있다.

---

> **관련 문서**
> - [🧠 위험 관제 구조](concept-risk-monitoring)
> - [⚙️ Risk Score Engine](component-risk-score-engine)
> - [🖼️ 화면 구성](dashboard-screen-design)
