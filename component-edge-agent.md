# ⚙️ 컴포넌트 — Edge Agent (개념)

> 엣지에서 데이터를 수집해 AWS IoT Core로 송신하는 계층의 총칭이다. factory-a는 실제 어댑터를, factory-b/c는 더미 생성기를 사용한다.

---

## 🎯 역할 개요

```
[factory-a]
InfluxDB (sensor/AI/audio)
Kubernetes API (node/pod/device)
  → factory-a-log-adapter
  → canonical JSON → outbox

[factory-b/c]
runtime-config.yaml profile
  → dummy generator (systemd)
  → canonical JSON → outbox

[공통]
outbox
  → edge-iot-publisher (K3s Pod)
  → MQTT/TLS → AWS IoT Core
```

Edge Agent는 단일 프로세스가 아니라 **어댑터/생성기 + 퍼블리셔** 두 역할이 분리된 구조다.

---

## 🏭 Factory별 구현

| Factory | 데이터 생산자 | 퍼블리셔 |
|---|---|---|
| factory-a | `factory-a-log-adapter` Pod | `edge-iot-publisher` Pod |
| factory-b | VM 로컬 dummy generator (systemd) | `edge-iot-publisher` Pod |
| factory-c | VM 로컬 dummy generator (systemd) | `edge-iot-publisher` Pod |

→ 어댑터 상세: [⚙️ Factory-A Log Adapter](component-factory-a-log-adapter)
→ 더미 생성기 상세: [⚙️ Dummy Sensor](component-dummy-sensor)
→ 퍼블리셔 상세: [⚙️ Edge IoT Publisher](component-edge-iot-publisher)

---

## 📡 송신 구조

```text
aegis/{factory_id}/{source_type}

source_type:
  factory_state  — 3초 주기, 센서/AI 집계 (Risk Score 입력)
  infra_state    — 20초 주기, 노드/워크로드/heartbeat 상태
```

→ 데이터 계약 상세: [📡 IoT 데이터 계약](architecture-iot-data-contract)

---

## 🔒 AWS IoT Core 연결

모든 factory는 X.509 Thing 인증서 기반 TLS 연결을 사용한다.

```text
K3s Secret: aws-iot-{factory_id}-cert
  └── ca.pem / cert.pem / private.key / endpoint
```

연결 실패 시 exponential backoff(초기 1초, 최대 60초)로 재시도한다.

---

## 🗂️ 분리 설계 이유

어댑터/생성기와 퍼블리셔를 분리해 두 가지를 독립시킨다.

- 퍼블리셔는 데이터 원본(센서 vs 더미)을 모른다 — outbox의 `.json` 파일만 본다
- 어댑터/생성기는 IoT Core 연결을 모른다 — outbox에 파일을 쓰기만 한다
- factory-a와 factory-b/c가 같은 퍼블리셔 이미지를 공유한다

---

> **관련 문서**
> - [⚙️ Factory-A Log Adapter](component-factory-a-log-adapter)
> - [⚙️ Dummy Sensor](component-dummy-sensor)
> - [⚙️ Edge IoT Publisher](component-edge-iot-publisher)
> - [🧩 Spoke 타입 비교](concept-spoke-types)
