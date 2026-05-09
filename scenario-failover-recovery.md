# 🔴 Failover & 복구

> factory-a에서 worker2 장애가 발생했을 때의 자동 승계와 복구 흐름을 정리한다.

---

## 기준 구조

factory-a는 Raspberry Pi 3-node K3s 클러스터다.

```text
master   10.10.10.10  K3s control-plane
worker1  10.10.10.11  failover standby
worker2  10.10.10.12  sensor / AI / audio preferred
```

AI, audio, BME280, Edge Agent 계열 워크로드는 worker2를 선호하지만, worker2 장애 시 worker1에서 실행될 수 있어야 한다.

---

## 장애 발생 흐름

```text
worker2 장애
  → Kubernetes Node NotReady
  → tolerationSeconds 30초 경과
  → 대상 Pod가 worker1로 재스케줄
  → Longhorn PVC 복제본으로 데이터 유지
  → Edge Agent가 시스템 이상 상태를 송신
  → Dashboard에 node_status / pod_health / data_freshness 변화 반영
```

---

## 복구 흐름

```text
worker2 복구
  → master OS cron이 worker2 Ready 확인
  → 대상 Pod가 worker2에 이미 있으면 skip
  → 없으면 순차 재배치
  → worker2 preferred 상태로 원복
```

failback은 Kubernetes CronJob이 아니라 master OS cron 기준으로 실행한다. 이 방식은 이전 CronJob 기반 방식에서 발생할 수 있는 의존성/CrashLoop 문제를 줄이기 위한 결정이다.

---

## 검증된 결과

| 테스트 | 결과 |
|---|---|
| worker2 LAN 제거 | Failover/Failback 성공 |
| worker2 `k3s-agent` 중지 | Failover/Failback 성공 |
| Longhorn Multi-Attach 재발 | 없음 |
| 10초 bucket 기준 데이터 공백 | AI/audio 약 80초, BME 약 70초 |

---

## 관제 반영

Dashboard에서는 장애를 두 축으로 보여준다.

| 축 | 표시 |
|---|---|
| 시스템 | worker2 NotReady, Pod 재배치 |
| 데이터 | freshness 지연, heartbeat miss 가능성 |

이렇게 분리하면 현장 이상과 시스템 장애를 같은 Risk Score 안에 반영하되, 원인은 별도로 추적할 수 있다.

---

> **관련 문서**
> - [하드웨어 배치](architecture-hardware)
> - [데이터 생명주기](architecture-data-lifecycle)
> - [ADR — Foundation / Hub 분리](adr-foundation-hub-split)
