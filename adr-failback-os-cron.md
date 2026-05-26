# 🏛️ ADR — Failback 제어: K8s CronJob → Master OS Cron

> 결정일: 2026-04-29
> 상태: accepted
> 관련 범위: M0 factory-a, failover/failback

---

## 결정 요약

worker2 복구 후 워크로드를 재배치하는 Failback 제어를 Kubernetes CronJob 대신 **master OS cron에서 실행하는 kubectl 스크립트**로 구현한다.

```
변경 전: K8s CronJob → Pod 삭제 → 재스케줄
변경 후: master OS cron → safe-edge-failback.sh (kubectl only)
```

---

## 배경

factory-a의 AI, audio, BME280 워크로드는 카메라, 마이크, I2C 장치를 직접 점유하는 하드웨어 의존 Pod다. worker2가 복구된 뒤 이 Pod들을 worker2로 되돌리려면 worker1에 남아 있는 Pod를 삭제해야 한다.

초기에는 K8s CronJob으로 이 삭제를 자동화하는 방안을 검토했다.

---

## 결정 이유

K8s CronJob 방식에는 다음 위험이 있었다.

| 위험 | 내용 |
|---|---|
| 잘못된 삭제 | worker2가 아직 준비되지 않은 상태에서 worker1 Pod를 삭제하면 워크로드가 일시적으로 사라짐 |
| stale 상태 판단 오류 | CronJob은 Pod가 실제로 worker2에 있는지 확인하기 어렵고, worker2에 이미 Running 중인 Pod를 다시 삭제할 수 있음 |
| CronJob 자체 장애 | CronJob이 CrashLoop 또는 schedule miss 상태가 되면 Failback이 영원히 실행되지 않음 |

master OS cron + kubectl 방식은 이 문제를 단순하게 해결한다.

- control-plane에서 Kubernetes API 기준으로만 판단한다.
- 대상 Pod가 이미 worker2에 있으면 `SKIP` 처리한다.
- SSH나 노드 비밀번호를 사용하지 않는다.
- K8s workload 의존성이 없으므로 Failover 중 CronJob 자체가 영향받지 않는다.

---

## 대안

| 대안 | 보류 이유 |
|---|---|
| K8s CronJob | 하드웨어 의존 Pod의 stale 상태를 정확히 판단하기 어려움. CronJob 자체 장애 위험 |
| 수동 Failback | 운영자가 직접 실행해야 하므로 야간/무인 복구 불가 |
| Operator / controller | 구현 복잡도가 MVP 범위를 벗어남 |

---

## 현재 구성

```text
master OS cron → /usr/local/sbin/safe-edge-failback.sh

동작:
  worker2 Ready 확인
  → bme280-sensor, safe-edge-integrated-ai, safe-edge-audio 순차 확인
  → 해당 Pod가 이미 worker2에 있으면 SKIP
  → worker1에 있으면 Pod 삭제 (재스케줄 트리거)
  → /var/log/safe-edge-failback.log 기록
```

---

## 영향

- 정상 동작 중인 worker2 Pod를 불필요하게 삭제하지 않는다.
- master OS cron 상태도 운영 점검 항목에 포함한다 (`/var/log/safe-edge-failback.log` 확인).
- Failback 타이밍은 cron 주기와 worker2 Ready 판정 시간에 의존한다.

---

## 검증

- worker2 k3s-agent 중지 → 복구 후 AI/audio/BME가 worker2로 돌아오는 것 확인
- failback log에서 대상 Pod가 worker2에 있을 때 `SKIP` 처리 확인
- Longhorn healthy 복귀 후 InfluxDB write 재개 확인

---

> **관련 문서**
> - [🔴 Failover & 복구](scenario-failover-recovery)
> - [🏛️ ADR — AI Snapshot: PVC → hostPath](adr-snapshot-to-hostpath)
> - [📍 하드웨어 배치](architecture-hardware)
