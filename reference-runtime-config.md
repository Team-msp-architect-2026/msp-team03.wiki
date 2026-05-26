# 📋 참조 — runtime-config.yaml

> `configs/runtime/runtime-config.yaml`은 Aegis-Pi의 런타임 동작을 결정하는 단일 설정 파일이다. Risk Score 가중치, factory 프로파일, dummy data 설정을 포함한다.

---

## 📁 파일 위치

```text
Aegis-pi/configs/runtime/runtime-config.yaml
```

---

## 🗂️ 최상위 구조

```yaml
metadata:
  schema_version: 0.1.0
  owner: aegis-pi
  updated_at: "2026-05-20"

global:
  risk_score:   # Risk Score 전역 기준
  fields:       # 측정 필드 정의 (risk_enabled, weight, unit)
  telemetry:    # AWS 리소스 식별자
  dummy_data_defaults:  # dummy data 전역 기본값

factories:
  factory-a: ...
  factory-b: ...
  factory-c: ...
```

---

## ⚖️ Global Risk Score 가중치

| 필드 | 가중치 | MVP 활성 |
|---|---|---|
| `node_status` | 20 | M6 대기 |
| `temperature` | 15 | ✅ 활성 |
| `pod_health` | 15 | M6 대기 |
| `data_freshness` | 15 | M6 대기 |
| `humidity` | 10 | ✅ 활성 |
| `ai_event_rate` | 10 | ✅ 활성 |
| `storage_pressure` | 10 | M6 대기 |
| `network_reachability` | 5 | M6 대기 |

총합 100. 높은 점수가 더 안전한 상태다 (safe ≥ 85, warning 50~84, danger < 50).

---

## 🏭 Factory 프로파일

### factory-a (production-edge)

```yaml
spoke_type: production-edge
environment_type: physical-rpi
input_module_type: sensor
cluster:
  topology: three-node
  nodes:
    - master (10.10.10.10)
    - worker1 / failover-standby (10.10.10.11)
    - worker2 / sensor-ai-audio-preferred (10.10.10.12)
workload_placement:
  preferred_node: worker2
  failover_node: worker1
dummy_data:
  enabled: false
```

### factory-b (testbed, stable-lab)

```yaml
spoke_type: testbed
environment_type: vm-mac
input_module_type: dummy
cluster:
  topology: two-node
  vm: { host: mac-mini, tool: UTM }
  nodes: [master, worker1]
dummy_data:
  enabled: true
  profile: stable-lab
  temperature_celsius: { baseline: 24.5, jitter: 3.0 }
  humidity_percent:    { baseline: 45.0, jitter: 8.0 }
  ai_event_rate_per_hour: { baseline: 2, anomaly_probability: 0.03 }
  network_loss_probability: 0.01
```

### factory-c (testbed, noisy-vm)

```yaml
spoke_type: testbed
environment_type: vm-windows
input_module_type: dummy
cluster:
  topology: two-node
  vm: { host: windows, tool: VirtualBox }
  nodes:
    - factory-c-master (192.168.56.10)
    - factory-c-worker (192.168.56.20)
# factory-c는 전역 기본 가중치를 오버라이드
fields:
  network_reachability: { weight: 10 }  # global: 5
  storage_pressure:     { weight: 5  }  # global: 10
dummy_data:
  enabled: true
  profile: noisy-vm
  temperature_celsius: { baseline: 27.0, jitter: 4.0 }
  humidity_percent:    { baseline: 52.0, jitter: 10.0 }
  ai_event_rate_per_hour: { baseline: 4, anomaly_probability: 0.06 }
  network_loss_probability: 0.03
```

---

## 📡 Telemetry 설정

```yaml
global:
  telemetry:
    cloud_region: ap-south-1
    s3_bucket: aegis-bucket-data
    s3_prefixes:
      raw: raw
      processed: processed
    iot_topic_root: aegis
    amp_workspace_alias: AEGIS-AMP-hub
    prometheus_cluster_label: AEGIS-EKS
```

---

> **관련 문서**
> - [🧩 Spoke 타입 비교](concept-spoke-types)
> - [📊 Risk Score 모델](concept-risk-score)
> - [📋 S3 구조 참조](reference-s3-structure)
