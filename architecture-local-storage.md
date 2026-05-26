# 💾 아키텍처 — 로컬 스토리지

> factory-a 엣지에서 데이터를 수집·보관하는 로컬 스토리지 구성이다. InfluxDB, AI snapshot, outbox, Longhorn PVC를 다룬다.

---

## 🗂️ 스토리지 구성 요약

```text
factory-a K3s (ai-apps namespace)

InfluxDB (Longhorn PVC, RWO)
  ← bme280-sensor (온습도 3초 write)
  ← safe-edge-integrated-ai (fire/fall/bend score)
  ← safe-edge-audio (acoustic_detection)
  → factory-a-log-adapter (HTTP query, 3s/20s 주기)

AI Snapshot (worker2 hostPath)
  ← safe-edge-integrated-ai (카메라 캡처 결과)

Outbox (Longhorn PVC, RWO)
  ← factory-a-log-adapter (atomic write)
  → edge-iot-publisher (scan → MQTT)
```

---

## 🧪 InfluxDB

| 항목 | 값 |
|---|---|
| DB 이름 | `safe_edge_db` |
| 데이터 형식 | InfluxDB 1.x line protocol |
| 보관 기간 | 기본 (무한, 엣지 용량 내) |
| 접근 방식 | HTTP query (`factory-a-log-adapter`) |

수집 측정값:

| 측정값 | 소스 워크로드 | 주기 |
|---|---|---|
| `temperature`, `humidity`, `pressure` | bme280-sensor | 3초 |
| `fire_score`, `fall_score`, `bend_score` | safe-edge-integrated-ai | AI 추론마다 |
| `acoustic_detection` | safe-edge-audio | 오디오 감지마다 |

`factory-a-log-adapter`는 최근 3초 window의 평균값을 계산해 `factory_state` payload로 만든다.

---

## 📸 AI Snapshot (hostPath)

safe-edge-integrated-ai가 카메라 캡처 결과를 저장하는 경로다.

```text
/data/ai-snapshot/  (worker2 hostPath)
```

초기 설계에서는 Longhorn RWO PVC를 사용했으나, worker2 장애 시 Longhorn Multi-Attach 오류로 worker1에서 스냅샷 마운트가 불가능했다. 현재는 worker2 로컬 hostPath를 사용하며, worker1 failover 시 스냅샷 접근은 포기하되 AI 추론 자체는 worker1에서 재개된다.

→ 상세 결정 근거: [🏛️ ADR — AI Snapshot: PVC → hostPath](adr-snapshot-to-hostpath)

---

## 📂 Outbox (Longhorn PVC)

`factory-a-log-adapter`와 `edge-iot-publisher`가 공유하는 파일 기반 버퍼다.

```text
/var/lib/aegis/outbox/           — publish 대기 (.json)
/var/lib/aegis/outbox/tmp/       — atomic write 임시 (.json.tmp)
/var/lib/aegis/outbox/quarantine/ — 스키마 오류 파일
```

원자적 쓰기 순서:

```text
1. outbox/tmp/{message_id}.json.tmp 에 기록
2. fsync
3. outbox/{message_id}.json 으로 atomic rename
4. edge-iot-publisher가 .json 파일만 pickup
```

factory-b/c는 PVC 없이 worker node hostPath를 사용한다.

---

## 🔄 Longhorn

factory-a의 InfluxDB PVC와 outbox PVC는 Longhorn으로 관리된다.

| 항목 | 값 |
|---|---|
| 복제본 수 | 2 (master + worker1 or worker2) |
| 마운트 방식 | RWO (ReadWriteOnce) |
| worker2 장애 시 | worker1에서 volume degraded 상태로 계속 동작 |
| worker2 복구 시 | Longhorn 자동 rebuild, failback 이후 재동기화 |

---

> **관련 문서**
> - [💾 클라우드 스토리지](architecture-cloud-storage)
> - [💾 데이터 생명주기](architecture-data-lifecycle)
> - [⚙️ Factory-A Log Adapter](component-factory-a-log-adapter)
> - [⚙️ Edge IoT Publisher](component-edge-iot-publisher)
> - [🏛️ ADR — AI Snapshot: PVC → hostPath](adr-snapshot-to-hostpath)
