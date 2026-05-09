# 🟢 평시 운영

> 세 factory가 정상 상태일 때 데이터, 배포, 관제 흐름이 어떻게 움직이는지 정리한다.

---

## 정상 상태 정의

| 영역 | 정상 기준 |
|---|---|
| Spoke | K3s 노드 Ready, 핵심 Pod Running |
| Edge Agent | heartbeat 정상 송신 |
| 데이터 수집 | IoT Core 수신 및 S3 raw 적재 지연 정상 |
| Risk | `safe` 또는 낮은 `warning` 범위 |
| Dashboard | 공장별 latest status 갱신 |

---

## 데이터 흐름

```text
factory-a real input
  → InfluxDB
  → Edge Agent
  → IoT Core
  → S3 raw
  → Event Processor / Risk Engine
  → processed/latest
  → Dashboard

factory-b/c dummy input
  → Edge Agent dummy mode
  → 같은 클라우드 수집 경로
```

---

## 운영자가 보는 화면

관제 담당자는 Dashboard 메인 화면에서 공장별 위험 카드를 먼저 확인한다.

| 카드 | 기대 상태 |
|---|---|
| factory-a | 실제 센서 기반 최신 상태 |
| factory-b | stable-lab dummy profile 기반 정상 상태 |
| factory-c | noisy-vm dummy profile 기반 경계/변동 상태 |

평시에는 이상 시스템 목록이 비어 있거나 낮은 우선순위 이벤트만 표시된다.

---

## 배포 흐름

M3 이후 정상 배포는 아래 흐름을 따른다.

```text
git push
  → GitHub Actions build/test
  → ECR push
  → values/manifest update
  → Hub ArgoCD sync
  → Tailscale 경유 Spoke rollout
```

GitHub Actions는 운영 클러스터에 직접 apply하지 않는다.

---

> **관련 문서**
> - [제어 플레인 & 데이터 플레인](architecture-control-data-plane)
> - [사용자 플로우](dashboard-user-flow)
> - [로드맵](roadmap)
