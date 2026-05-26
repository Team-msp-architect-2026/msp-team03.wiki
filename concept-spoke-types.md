# 🧩 개념 — Spoke 타입 비교

> Aegis-Pi는 두 종류의 Spoke를 운영한다. production-edge는 실제 공장 엣지 시스템이고, testbed는 멀티 factory 배포/수집/분리 흐름 검증용이다.

---

## 🏭 Spoke 타입 정의

| 항목 | production-edge | testbed |
|---|---|---|
| 대표 factory | `factory-a` | `factory-b`, `factory-c` |
| 물리 환경 | Raspberry Pi 3-node K3s | Mac UTM VM / Windows VirtualBox VM |
| 데이터 생산자 | `factory-a-log-adapter` Pod | VM 로컬 dummy generator (systemd) |
| 데이터 원본 | 실제 InfluxDB + Kubernetes API | `runtime-config.yaml` profile 기반 시뮬레이션 |
| outbox 저장소 | Longhorn PVC (RWO, replicated) | worker node hostPath |
| publisher | `edge-iot-publisher` Pod (ArgoCD) | `edge-iot-publisher` Pod (ArgoCD) |
| node topology | 3-node (master + worker1 + worker2) | 2-node (master + worker) |
| failover 지원 | 있음 (worker2 → worker1) | 없음 (failover_node: null) |
| 목적 | 실제 엣지 데이터 수집 | 멀티 factory 흐름 검증 |

---

## 🔑 factory-a (production-edge) 특성

- **하드웨어 의존**: bme280-sensor(I2C), safe-edge-integrated-ai(카메라), safe-edge-audio(마이크)
- **AI Snapshot hostPath**: Longhorn Multi-Attach 문제로 AI snapshot은 worker2 local hostPath 사용
- **Failover**: worker2 NotReady 시 worker1으로 Pod 재스케줄, `safe-edge-failback.sh`로 복구
- **InfluxDB Longhorn**: 3s 센서/AI/오디오 데이터를 InfluxDB에 적재, adapter가 읽어 canonical JSON 변환

---

## 🔑 factory-b/c (testbed) 특성

- **더미 생성기**: `factory_b/c_dummy_generator.py`가 VM 로컬에서 systemd로 동작
- **hostPath outbox**: publisher Pod가 동일 worker node의 `/var/lib/aegis/outbox`를 직접 공유
- **factory-b**: Mac UTM, `stable-lab` profile (낮은 이상 발생률)
- **factory-c**: VirtualBox NAT 중복 IP 문제 해소 위해 `enp0s8` flannel 고정, `noisy-vm` profile (높은 이상 발생률)
- **Helm values**: `factoryALogAdapter.enabled: false`, `outbox.type: hostPath`

---

## 📡 공통 데이터 경로

모든 Spoke는 publisher → IoT Core → S3 raw 경로를 공유한다.

```text
(모든 factory)
  edge-iot-publisher
  → MQTT: aegis/{factory_id}/{source_type}
  → AWS IoT Core
  → IoT Rule
  → S3: raw/{factory_id}/{source_type}/yyyy=.../mm=.../dd=.../
  → Lambda data-processor
  → DynamoDB: aegis-factory-status (LATEST)
  → S3: processed/{factory_id}/{dataset}/...
```

---

## ⚙️ runtime-config.yaml 기준

```yaml
factories:
  factory-a:
    spoke_type: production-edge
    environment_type: physical-rpi
    input_module_type: sensor
    dummy_data:
      enabled: false

  factory-b:
    spoke_type: testbed
    environment_type: vm-mac
    input_module_type: dummy
    dummy_data:
      enabled: true
      profile: stable-lab

  factory-c:
    spoke_type: testbed
    environment_type: vm-windows
    input_module_type: dummy
    dummy_data:
      enabled: true
      profile: noisy-vm
```

---

> **관련 문서**
> - [⚙️ Factory-A Log Adapter](component-factory-a-log-adapter)
> - [⚙️ Dummy Sensor](component-dummy-sensor)
> - [📍 하드웨어 배치](architecture-hardware)
> - [📋 런타임 설정 참조](reference-runtime-config)
