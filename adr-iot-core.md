# 🏛️ ADR — IoT Core 채택

> Edge Agent의 클라우드 수신 진입점을 AWS IoT Core로 정한 결정 기록이다.

---

## 결정

Factory Spoke에서 클라우드로 올라오는 telemetry는 **AWS IoT Core → IoT Rule → S3 raw** 경로로 수집한다.

```text
Edge Agent
  → MQTT over TLS
  → AWS IoT Core
  → IoT Rule
  → S3 raw/{factory_id}/{source_type}/...
```

---

## 배경

Aegis-Pi는 factory-a/b/c를 독립 Spoke로 운영한다. 각 Spoke가 직접 Dashboard API나 EKS 내부 API를 호출하게 만들면 인증, 네트워크, 장애 격리 문제가 복잡해진다.

IoT Core를 수신 진입점으로 두면 공장별 인증서, Thing, Policy를 분리할 수 있고, 수신된 메시지를 S3 raw에 자동 적재할 수 있다.

---

## 대안 비교

| 대안 | 장점 | 한계 |
|---|---|---|
| IoT Core | 인증서 기반 디바이스 격리, MQTT, IoT Rule → S3 | Thing/인증서 관리 필요 |
| 직접 REST API | 구현 단순 | 공장별 네트워크/API 노출 부담 |
| Kafka/MSK | 확장성 높음 | MVP 대비 운영 복잡도 큼 |
| Greengrass | AWS IoT 통합 강함 | K3s 기준선 재설계 필요 |

---

## 결과

- Edge Agent는 MQTT publish를 수행한다.
- IoT Topic은 `aegis/{factory_id}/{source_type}` 형식을 따른다.
- S3 raw 데이터는 Risk Normalizer/Event Processor의 입력이 된다.
- Dashboard는 IoT Core나 Spoke를 직접 조회하지 않고 processed/latest 결과만 읽는다.

---

> **관련 문서**
> - [데이터 생명주기](architecture-data-lifecycle)
> - [Edge Agent](component-edge-agent)
> - [Risk Normalizer](component-risk-normalizer)
