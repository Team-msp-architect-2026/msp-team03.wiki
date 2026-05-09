# ⚙️ 컴포넌트 — Edge Agent

> 엣지 로컬 데이터와 상태를 표준 스키마로 변환해 Hub로 송신하는 컴포넌트다.

---

## 🎯 역할

Edge Agent는 기존 Safe-Edge 워크로드를 **대체하지 않고 옆에 추가**되는 클라우드 송신 컴포넌트다.

```
기존 워크로드 (유지)
  bme280-sensor     → InfluxDB
  safe-edge-integrated-ai  → InfluxDB / snapshot
  safe-edge-audio   → InfluxDB

Edge Agent (추가)
  → InfluxDB query + Kubernetes API 조회
  → 표준 payload 생성
  → AWS IoT Core MQTT publish
```

대시보드는 Spoke 내부 API를 직접 조회하지 않는다. Edge Agent가 센서값뿐 아니라 노드·장치·워크로드·heartbeat 상태도 표준 payload로 송신하기 때문에, Dashboard VPC는 이 데이터가 반영된 latest status store만 읽으면 된다.

---

## 📥 입력

| 소스 | 수집 데이터 |
|---|---|
| InfluxDB query | 환경 센서(temperature, humidity), AI 이벤트, 소리 감지 결과 |
| Kubernetes API | 노드 Ready 상태, Pod 상태, Deployment 상태 |

직접 `/dev/i2c-1`, camera, mic 장치에 접근하지 않는다. 수집 책임은 기존 워크로드에 있고, Edge Agent는 InfluxDB와 Kubernetes API를 통해 집약된 결과를 읽는다. worker2 장애로 worker1에 재스케줄되어도 동일한 접근 방식을 유지할 수 있다.

---

## 📤 출력

```
Edge Agent
  → MQTT publish (QoS 1)
  → AWS IoT Core
  → IoT Rule
  → S3 raw (s3://aegis-bucket-data/raw/{factory_id}/{source_type}/...)
```

S3 object key에는 `message_id`를 포함해 중복 수신 시에도 덮어쓰기 처리가 가능하다.

---

## 🏭 real mode / dummy mode

| 모드 | 대상 | 동작 |
|---|---|---|
| real | factory-a (Raspberry Pi) | InfluxDB query + Kubernetes API로 실제 데이터 수집·송신 |
| dummy | factory-b (Mac mini VM), factory-c (Windows VM) | `runtime-config.yaml` dummy profile 기반 시뮬레이션 데이터 생성·송신 |

하나의 이미지로 두 모드를 분리한다. 공장별 환경변수(`EDGE_AGENT_MODE`, `INPUT_MODULE_TYPE`)로 동작을 결정한다.

---

## 📡 송신 토픽 구조

```text
aegis/{factory_id}/{source_type}
```

source_type 목록:

| source_type | 내용 |
|---|---|
| `sensor` | 환경 센서 값 (temperature, humidity) |
| `system_status` | 노드 Ready 상태, 클러스터 전반 상태 |
| `device_status` | 센서·카메라·마이크 장치 상태 |
| `workload_status` | Pod·Deployment 상태 |
| `heartbeat` | Edge Agent 생존 신호 |

권장 전송 주기:

| source_type | 주기 |
|---|---|
| heartbeat | 10~15초 |
| system_status (전체) | 30~60초 |
| 상태 변화 이벤트 | 즉시 |

---

## 📦 Payload 핵심 필드

```json
{
  "message_id": "factory-a:environment_data:2026-04-29T03:00:00.000Z",
  "factory_id": "factory-a",
  "node_id": "worker2",
  "source_type": "sensor",
  "source_timestamp": "2026-04-29T03:00:00.000Z",
  "published_at": "2026-04-29T03:00:01.234Z"
}
```

`message_id`는 `factory_id + source_type + source_timestamp` 조합으로 고정 생성된다. 같은 원본 데이터를 재전송해도 동일한 key가 나오므로 수신 측에서 중복 제거가 가능하다.

---

## 🔒 AWS IoT Core 연결

인증은 AWS IoT Thing 단위 X.509 인증서를 사용한다. 인증서는 Kubernetes Secret으로 주입하고 Pod 내부에서 volume mount로 참조한다.

```text
AWS IoT Core Thing 등록:
  AEGIS-IoTThing-factory-a
  AEGIS-IoTThing-factory-b
  AEGIS-IoTThing-factory-c

K3s Secret (수동 주입):
  aws-iot-factory-a-cert (certificate, private key, root CA, endpoint)
```

연결이 끊기면 즉시 재시도하지 않고 exponential backoff(초기 1초, 최대 60초)로 재연결한다.

---

## 🗂️ 노드 배치 (factory-a)

```
평상시:
  worker2 (preferred) — bme280-sensor, integrated-ai, audio, edge-agent

장애 시:
  worker2 NotReady
  → edge-agent worker1 재스케줄
  → InfluxDB / Kubernetes API 기반 상태 송신 유지
```

tolerationSeconds 30, worker2 preferred affinity를 사용해 기존 AI/audio 워크로드와 동일한 failover 철학을 따른다.

---

> **관련 문서**
> - [🏗️ 시스템 아키텍처](architecture-system)
> - [🔀 제어 플레인 & 데이터 플레인](architecture-control-data-plane)
> - [⚙️ Risk Normalizer](component-risk-normalizer)
