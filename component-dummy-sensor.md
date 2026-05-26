# ⚙️ 컴포넌트 — Dummy Sensor (factory-b/c 더미 생성기)

> factory-b(Mac UTM)와 factory-c(Windows VirtualBox) 테스트베드 Spoke에서 fake 센서·인프라 데이터를 생성해 local outbox에 저장하는 컴포넌트다.

---

## 🎯 역할

```
runtime-config.yaml (factory profile)
  → factory_b_dummy_generator.py
  → factory_c_dummy_generator.py
  → canonical JSON 생성
  → /var/lib/aegis/outbox/{message_id}.json

edge-iot-publisher (K3s, ArgoCD 배포)
  → outbox scan → MQTT publish → IoT Core → S3 raw
```

factory-a의 `factory-a-log-adapter`가 실제 InfluxDB와 Kubernetes API를 읽는 것과 달리, dummy sensor는 `runtime-config.yaml`에 정의된 factory profile 기반으로 값을 시뮬레이션한다.

---

## 🏭 Factory 프로파일

| Factory | 호스트 | 프로파일 | 값 특성 |
|---|---|---|---|
| `factory-b` | Mac mini (UTM) | `stable-lab` | 낮은 anomaly 확률(3%), 낮은 온습도 기준선 |
| `factory-c` | Windows (VirtualBox) | `noisy-vm` | 높은 anomaly 확률(6%), 높은 온습도 jitter |

### factory-b (stable-lab)

```yaml
temperature_celsius:
  baseline: 24.5 / jitter: 3.0
humidity_percent:
  baseline: 45.0 / jitter: 8.0
ai_event_rate_per_hour:
  baseline: 2 / anomaly_probability: 0.03
network_loss_probability: 0.01
pod_restart_probability: 0.01
```

### factory-c (noisy-vm)

```yaml
temperature_celsius:
  baseline: 27.0 / jitter: 4.0
humidity_percent:
  baseline: 52.0 / jitter: 10.0
ai_event_rate_per_hour:
  baseline: 4 / anomaly_probability: 0.06
network_loss_probability: 0.03
pod_restart_probability: 0.02
```

factory-c는 전역 기본값과 다른 Risk 가중치를 사용한다.

```yaml
fields:
  network_reachability:
    weight: 10   # global 기본: 5
  storage_pressure:
    weight: 5    # global 기본: 10
```

---

## 📤 출력 source_type

| source_type | 주기 | 내용 |
|---|---|---|
| `factory_state` | 3초 | profile 기반 sensor/AI 시뮬레이션 데이터 |
| `infra_state` | 20초 | K3s node/workload 상태 (실제 조회 또는 fallback) |

`infra_state`의 K3s 상태는 `AEGIS_CLUSTER_STATE_MODE=auto`이면 실제 kubeconfig로 조회하고, 조회 실패 시 dummy로 fallback한다.

---

## 🔄 실행 모드

```bash
# local preview (outbox 미기록)
python3 apps/dummy-sensor/factory_b_dummy_generator.py --once all --no-write --pretty

# outbox에 1회 생성
AEGIS_OUTBOX_DIR=/tmp/aegis-factory-b-outbox \
  python3 apps/dummy-sensor/factory_b_dummy_generator.py --once all

# loop 모드
python3 apps/dummy-sensor/factory_b_dummy_generator.py --loop
```

factory-c는 파일명(`factory_c_dummy_generator.py`)과 `AEGIS_OUTBOX_DIR`만 다르다.

---

## 🗂️ 배포

dummy generator는 Kubernetes Deployment가 아니라 **VM 로컬 systemd service**로 운영한다.

```text
factory-b worker1 / factory-c worker
  systemd service: dummy-generator
  → /var/lib/aegis/outbox/

K3s ai-apps namespace
  → edge-iot-publisher Pod (ArgoCD)
  → hostPath /var/lib/aegis/outbox (worker node)
  → AWS IoT Core
```

outbox를 worker node hostPath로 공유하므로, publisher Pod는 반드시 더미 생성기가 실행되는 동일 worker node에 있어야 한다.

```bash
# manage-dummy-generators.sh
scripts/ops/manage-dummy-generators.sh start factory-b
scripts/ops/manage-dummy-generators.sh start factory-c
```

Hub 재시작 후 Spoke 등록이 완료된 다음 이 명령을 실행한다.

---

## 🔑 환경변수

| 환경변수 | 기본값 |
|---|---|
| `AEGIS_OUTBOX_DIR` | `/var/lib/aegis/outbox` |
| `AEGIS_CLUSTER_STATE_MODE` | `auto` |
| `KUBECONFIG` | 선택 (특정 kubeconfig 지정 시 사용) |

---

> **관련 문서**
> - [⚙️ Edge IoT Publisher](component-edge-iot-publisher)
> - [🧩 Spoke 타입 비교](concept-spoke-types)
> - [🚀 운영 — factory-b/c 테스트베드](operations-factory-bc-testbed)
> - [📡 IoT 데이터 계약](architecture-iot-data-contract)
