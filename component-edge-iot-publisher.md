# ⚙️ 컴포넌트 — Edge IoT Publisher

> 로컬 outbox의 canonical JSON 파일을 scan해 AWS IoT Core로 MQTT publish하는 컴포넌트다.

---

## 🎯 역할

```
/var/lib/aegis/outbox/{message_id}.json
  → edge-iot-publisher   ← 이 컴포넌트
  → MQTT over TLS (QoS 0)
  → AWS IoT Core
  → IoT Rule → S3 raw / Lambda data-processor
```

adapter 또는 dummy generator가 outbox에 파일을 쓰면 publisher가 pickup해 IoT Core로 보낸다. 이 분리 구조 덕분에 publisher는 adapter/generator 종류를 모르고, adapter/generator는 IoT Core 연결을 신경 쓰지 않는다.

---

## 🔐 AWS IoT Core 연결

X.509 인증서 기반 TLS 연결을 사용한다. paho 같은 외부 MQTT 라이브러리 없이 순수 Python socket + ssl로 구현됐다.

```text
K3s Secret: aws-iot-{factory_id}-cert
  └── ca.pem       (Amazon Root CA)
  └── cert.pem     (IoT Thing 인증서)
  └── private.key  (개인키)
  └── endpoint     (IoT Core ATS endpoint)
```

연결 실패 시 exponential backoff(초기 1초, 최대 60초)로 재시도한다.

---

## 📤 Publish 토픽

```text
aegis/{factory_id}/{source_type}

예: aegis/factory-a/factory_state
    aegis/factory-b/infra_state
```

`published_at`과 `data_plane_instance_id`는 publisher가 실제 publish 시각에 envelope에 채워 보낸다.

---

## 📂 Outbox 처리 규칙

| 상황 | 처리 |
|---|---|
| publish 성공 | 원본 `.json` 파일 삭제 |
| 일시적 네트워크 실패 | 파일 유지, backoff 후 재시도 |
| IoT Core 인증 실패 | 파일 유지, 에러 로그 기록 |
| JSON parse 실패 / 필수 필드 누락 | `outbox/quarantine/` 이동 |

```text
/var/lib/aegis/outbox/           — publish 대기
/var/lib/aegis/outbox/tmp/       — atomic write 임시
/var/lib/aegis/outbox/quarantine/ — 스키마 오류 파일
```

---

## 🗂️ 배포

factory-a/b/c 모두 공통 이미지를 사용하고, 환경변수로 factory를 구분한다.

```text
모든 Spoke K3s (ai-apps namespace)
  → ArgoCD ApplicationSet (Hub ArgoCD)
  → aegis-spoke Helm chart (edgeIotPublisher.enabled: true)
  → outbox: factory-a는 Longhorn PVC, factory-b/c는 hostPath
```

---

> **관련 문서**
> - [⚙️ Factory-A Log Adapter](component-factory-a-log-adapter)
> - [⚙️ Dummy Sensor](component-dummy-sensor)
> - [📡 IoT 데이터 계약](architecture-iot-data-contract)
