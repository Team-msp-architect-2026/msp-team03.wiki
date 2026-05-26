# ⚙️ 컴포넌트 — Factory-A Log Adapter

> factory-a의 InfluxDB 및 Kubernetes API 데이터를 canonical JSON으로 변환해 로컬 outbox에 저장하는 컴포넌트다.

---

## 🎯 역할

```
InfluxDB (센서/AI/소리 결과)
Kubernetes API (노드/Pod/장치 상태)
  → factory-a-log-adapter   ← 이 컴포넌트
  → canonical JSON 생성
  → /var/lib/aegis/outbox/{message_id}.json
  → edge-iot-publisher가 pickup → IoT Core
```

factory-a-log-adapter는 Aegis-Pi 데이터 플레인의 첫 번째 단계다. 실제 물리 장치에서 데이터를 수집하지 않고, InfluxDB와 Kubernetes API라는 이미 존재하는 인터페이스를 통해 데이터를 집약한다.

---

## 📥 입력

| 소스 | 방식 | 수집 데이터 |
|---|---|---|
| InfluxDB `safe_edge_db` | HTTP query | temperature, humidity, pressure (최근 3초 평균), AI fire/fall/bend score, acoustic_detection |
| Kubernetes API | HTTPS (kubeconfig) | 노드 Ready 상태, CPU/메모리/디스크, Pod 상태, Deployment, restart count |

직접 `/dev/i2c-1`, 카메라, 마이크에 접근하지 않는다. 기존 워크로드(bme280-sensor, safe-edge-integrated-ai, safe-edge-audio)가 InfluxDB에 결과를 쓰면, adapter는 그것을 읽는다.

---

## 📤 출력

### factory_state (3초 주기)

Risk Score 계산용 데이터. 최근 3초 window의 평균값을 보낸다.

```json
{
  "source_type": "factory_state",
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

### infra_state (20초 주기)

클러스터·노드·워크로드·장치·heartbeat 상태.

```json
{
  "source_type": "infra_state",
  "payload": {
    "heartbeat": { "agent_status": "alive", "publish_sequence": 12345 },
    "cluster": { "cluster_name": "factory-a", "kubernetes_version": "v1.34.6+k3s1" },
    "nodes": [ { "node_id": "worker2", "ready": true, "cpu_usage_percent": 44.8 } ],
    "workloads": [ { "name": "safe-edge-integrated-ai", "status": "Running" } ],
    "devices": { "bme280": { "available": true }, "camera": { "available": true } }
  }
}
```

---

## 🔄 실행 모드

| 옵션 | 동작 |
|---|---|
| `--once factory_state` | factory_state 1건 생성 후 종료 |
| `--once infra_state` | infra_state 1건 생성 후 종료 |
| `--once all` | 두 타입 각 1건 생성 후 종료 |
| `--loop` | factory_state 3초, infra_state 20초 주기로 반복 |

---

## 📁 Outbox 파일 계약

원자적 쓰기로 outbox에 저장한다.

```text
1. outbox/tmp/{message_id}.json.tmp 에 임시 저장
2. fsync 후 outbox/{message_id}.json 으로 atomic rename
3. edge-iot-publisher가 .json 파일만 pickup
```

---

## 🗂️ 배포

```
factory-a K3s (ai-apps namespace)
  → ArgoCD ApplicationSet (Hub ArgoCD)
  → aegis-spoke Helm chart (factoryALogAdapter.enabled: true)
  → outbox: Longhorn PVC
```

---

> **관련 문서**
> - [⚙️ Edge Agent](component-edge-agent)
> - [⚙️ Edge IoT Publisher](component-edge-iot-publisher)
> - [📡 IoT 데이터 계약](architecture-iot-data-contract)
