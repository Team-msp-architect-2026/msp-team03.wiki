# 🏛️ ADR — AI Snapshot: Longhorn PVC → Node-local hostPath

> 결정일: 2026-04-29
> 상태: accepted
> 관련 범위: M0 factory-a, ai-apps, Failover/Failback

---

## 결정 요약

AI event snapshot 이미지를 Longhorn RWO PVC에서 **node-local hostPath**로 변경한다.

```text
변경 전: /app/snapshots → Longhorn RWO PVC (safe-edge-ai-snapshots)
변경 후: /app/snapshots → /var/lib/safe-edge/snapshots (node-local hostPath)
```

AI 추론 결과는 기존처럼 InfluxDB에 기록하고, InfluxDB PVC를 통해 Longhorn에 저장한다. Snapshot 이미지만 hostPath로 전환한다.

---

## 문제 배경

worker2 장애 시 Longhorn RWO PVC **Multi-Attach 문제**가 반복적으로 발생했다.

worker2가 NotReady 상태가 되어도 기존 AI Pod의 VolumeAttachment가 남아있으면, worker1에서 재스케줄된 AI Pod가 `ContainerCreating` 상태에 머물러 자동 failover가 실패했다.

### 재현한 장애 시나리오

| 테스트 | AI failover 결과 |
|---|---|
| test_03 k3s-agent 중지 | worker1 ContainerCreating, Multi-Attach 발생 |
| test_04 랜선 제거 | 5분 이상 worker1 Running 실패, `safe-edge-ai-snapshots` attaching/unknown |
| test_06 worker2 장기 격리 | 수동 stale Pod 정리 후에야 worker1 Running 가능 |

### 근본 원인

```text
Longhorn RWO PVC는 한 번에 하나의 노드에만 attach될 수 있다.
worker2가 격리되어도 VolumeAttachment 객체가 즉시 제거되지 않으면
worker1의 새 Pod가 같은 PVC를 attach하지 못한다.
```

---

## 결정 이유

AI snapshot 이미지는 장기 보존 핵심 데이터가 아니라 **임시 이벤트 이미지**다.

| 항목 | 판단 |
|---|---|
| Failover 안정성 | Snapshot PVC attach 대기로 인한 AI failover 차단을 제거해야 함 |
| 데이터 중요도 | Snapshot 이미지는 임시 이벤트 이미지. 영구 보존 필요 없음 |
| AI 추론 결과 | InfluxDB PVC 경로로 유지. 데이터 손실 없음 |
| 장기 보존 계획 | 후속 Edge data-plane 또는 cloud upload 계층에서 처리 |

---

## 검증 결과

hostPath로 전환 후 수행한 재검증:

| 테스트 | 결과 |
|---|---|
| test_07 k3s-agent 중지 | AI worker1 2/2 Running ✅, Multi-Attach 재발 없음 |
| test_08 k3s-agent 중지 재검증 | AI worker1 2/2 Running ✅, InfluxDB ai_detection write 지속 |
| test_09 랜선 제거 | AI worker1 2/2 Running ✅, Multi-Attach 재발 없음 |

### Failover 실측 타이밍 (test_09 기준)

```text
랜선 제거 → worker2 NotReady:   약 2분 3초
NotReady  → worker1 Running:    약 1분 30초
랜선 재연결 → worker2 Running:  약 2분 11초
```

### InfluxDB 데이터 공백 (랜선 제거 기준)

```text
1초 bucket 최대 연속 공백:
  ai_detection:       약 87초
  acoustic_detection: 약 90초
  environment_data:   약 83초

10초 bucket 운영 기준 공백 (더 신뢰성 높음):
  ai_detection:       약 80초
  acoustic_detection: 약 80초
  environment_data:   약 70초
```

> ⚠️ Failover 중 약 70~90초 InfluxDB 데이터 공백이 발생한다. 이 범위를 허용 가능한 공백으로 운영 기준에 반영한다.

---

## 영향 범위

| 항목 | 변화 |
|---|---|
| AI Pod failover | Longhorn RWO attach에 막히지 않음 |
| Snapshot 이미지 | 노드 로컬 임시 데이터. 노드 장애 시 해당 노드 snapshot 유실 가능 |
| AI 추론 결과 | InfluxDB PVC → Longhorn 경로 유지. 영향 없음 |
| failback 데이터 공백 | Failback은 약 2초 미만으로 영향 미미 |

---

## 현재 운영 구성

```text
AI Pod mount:   /app/snapshots → /var/lib/safe-edge/snapshots (hostPath)
Cleanup:        sidecar 컨테이너 24시간 초과 파일 삭제
Daily purge:    master OS cron 매일 03:00 KST, worker1/worker2 로컬 디렉터리 전체 정리
```

---

> **관련 문서**
> - [🔴 Failover & 복구](scenario-failover-recovery)
> - [📍 하드웨어 배치](architecture-hardware)
> - [💾 데이터 생명주기](architecture-data-lifecycle)
