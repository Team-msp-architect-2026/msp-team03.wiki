# 🚀 로드맵

> Aegis-Pi의 M0~M7 구현 흐름과 현재 상태를 정리한다.

---

## 전체 단계

| 단계 | 목표 | 상태 |
|---|---|---|
| M0 | `factory-a` Safe-Edge 기준선 구축 | ✅ 완료. 일부 보류 항목 존재 |
| M1 | AWS EKS Hub 기준선 구성 | ✅ Issue 0~10, 12 완료 |
| M2 | Tailscale Mesh VPN + Hub-Spoke 연결 | ✅ 완료 |
| M3 | GitHub Actions / ECR / ArgoCD 배포 파이프라인 | ✅ 완료 — GitHub Actions matrix build, ECR push, Spoke 등록 자동화 완료 |
| M4 | Edge Agent + IoT Core + DynamoDB/S3 데이터 플레인 | 🔄 S3 raw 적재 검증 완료. Lambda 배포 및 DynamoDB LATEST 검증 대기 |
| M5 | factory-b/c VM Spoke 확장 | ✅ 완료 — factory-b/c S3 prefix 분리 적재 검증 완료 (2026-05-20) |
| M6 | Risk Twin + Data / Dashboard VPC 관제 화면 + 일일 운영 리포트 | ⏳ 대기 |
| M7 | 3 factory 통합 검증 | ⏳ 대기 |

---

## M0 — factory-a 기준선

완료된 핵심 범위:

- Raspberry Pi 3-node K3s
- Longhorn PVC 복제
- ArgoCD + GitOps 배포
- InfluxDB + Grafana + Prometheus
- BME280 / Vision AI / Audio 워크로드
- worker2 장애 Failover/Failback 검증

보류:

- Host PC NFS Cold Storage
- Hot/Cold tiering 전체 자동화

---

## M1 — Hub 클라우드

완료된 핵심 범위:

- AWS MFA/Terraform 접근
- EKS Hub/VPC 기준선
- Hub namespace
- ArgoCD bootstrap
- S3/AMP/IoT Rule foundation
- factory-a IoT Thing/certificate/secret
- Prometheus Agent → AMP
- Grafana AMP datasource
- AWS Load Balancer Controller
- Admin UI HTTPS Ingress

백로그:

- Admin UI 운영 보안 강화

---

## M2 — Hub-Spoke 연결

완료된 핵심 범위:

- `factory-a-master` Tailnet 참여
- EKS Hub Tailscale Operator 구성
- ArgoCD → factory-a K3s API 접근
- `factory-a` cluster 등록
- smoke Application Sync/Healthy 검증

---

## M3~M7 개발 방향

| 단계 | 완료 기준 |
|---|---|
| M3 | push → build → ECR → values update → ArgoCD sync → factory-a rollout 검증. 리포트 기반 모델/설정 업데이트 후보를 승인 후 GitOps로 배포하는 흐름의 기반 마련 |
| M4 | Edge Agent real mode가 factory-a 데이터를 IoT Core, latest status store, S3 raw로 송신하고 정규화 경로가 동작 |
| M5 | factory-b/c가 dummy mode로 Hub에 연결되고 ApplicationSet 대상에 포함. 수신 성공률/지연시간/topic-prefix 분리 검증 |
| M6 | Risk Score와 Dashboard Web/API가 공장별 안전/주의/위험 상태를 표시하고 일일 운영 리포트 초안을 생성 |
| M7 | 운영형/테스트베드/Failover/배포 롤백/문서 기준 통합 검증 완료 |

---

## 📝 2026-05-13 멘토링 반영

### 기존 초안

기존 로드맵은 M3 배포 파이프라인, M4 데이터 플레인, M5 VM Spoke, M6 Risk Twin/Dashboard, M7 통합 검증을 순서대로 나열했다.

### 변경 이유

멘토링 이후 각 단계가 따로 존재하는 것이 아니라, 데이터 수집 -> Risk 계산 -> 일일 운영 리포트 -> 모델/설정 업데이트 후보 -> GitOps 배포라는 피드백 루프로 연결되어야 한다는 방향이 생겼다.

### 보강 방향

M3는 단순 배포 자동화가 아니라 승인된 모델/설정 변경을 각 factory에 배포하는 기반으로 설명한다. M4는 latest status/S3 raw 이중 경로, M5는 수신 성공률/지연시간 검증, M6는 일일 운영 리포트 초안, M7은 전체 루프 검증을 포함한다.

---

## 현재 개발 초점

M3/M4/M5 코드·인프라가 완료되어 end-to-end 검증 단계에 진입해 있다.

```text
apps/data-processor/         — Lambda 처리 로직 완성
apps/factory-a-log-adapter/  — InfluxDB/K8s API → outbox 변환 완성
apps/edge-iot-publisher/     — outbox → IoT Core MQTT 송신 완성
apps/dummy-sensor/           — factory-b/c VM 더미 생성기 완성
infra/data-pipeline/         — IoT Rule × 3, Lambda, DynamoDB 완성
charts/aegis-spoke/          — Helm chart v0.1.0 완성
```

다음 실작업은 IoT Core → Lambda → DynamoDB/S3 end-to-end 검증 후 Hub ArgoCD ApplicationSet으로 factory-b/c Spoke를 편입하는 것이다.

M3의 CI/CD는 단순 배포 자동화가 아니라, M6 일일 운영 리포트가 제안하는 모델/설정 업데이트 후보를 운영자 승인 후 각 factory에 일관되게 반영하기 위한 기반이다.

---

## ArgoCD 운영 모델 전환 (M3 병행)

M3 배포 파이프라인과 함께 ArgoCD 운영 모델을 Hub 중심으로 전환한다.

| | 현재 | 목표 |
|---|---|---|
| factory-a | local ArgoCD → monitoring, ai-apps | Hub ArgoCD → ApplicationSet |
| factory-b/c | 해당 없음 (미구성) | Hub ArgoCD → ApplicationSet |
| 신규 workload | Hub ArgoCD | Hub ArgoCD |

**전환 방식**: factory-a local ArgoCD는 즉시 제거하지 않는다. edge-agent 같은 신규 workload를 Hub ArgoCD로 먼저 관리한 뒤, 이관 검증을 거쳐 기존 Safe-Edge baseline까지 단계적으로 Hub 중심으로 옮긴다.

**안전 조건**: 이관 중 Longhorn PVC, InfluxDB PVC, MetalLB IP, Kubernetes Secret은 재생성되지 않도록 보호한다. factory-a는 초기 manual sync, prune 비활성으로 시작한다.

**트레이드오프**: Hub/Tailscale 장애 중에는 신규 배포·롤백이 중단된다. 단, K3s runtime·Longhorn·기존 Pod는 계속 동작하며, factory-a는 안정화 후 자주 CD하지 않는 대상이므로 MVP에서는 수용 가능하다고 판단한다.

---

## 운영 피드백 루프

M4~M6에서 수집한 데이터는 Dashboard 표시로 끝나지 않고, Edge AI와 설정 개선 후보를 찾는 피드백 루프로 이어진다.

```text
Edge Agent / Dummy Sensor
  -> IoT Core / latest status / S3 raw
  -> Risk Score
  -> 일일 운영 리포트
  -> 모델/설정 업데이트 후보
  -> 운영자 승인
  -> GitHub Actions / ECR / ArgoCD
  -> factory-a/b/c rollout
```

MVP에서는 자동 재학습이나 자동 교체를 하지 않는다. 리포트는 후보를 제안하고, 실제 변경은 운영자 승인 후 GitOps 변경으로 남긴다.

---

> **관련 문서**
> - [프로젝트 개요](project-overview)
> - [제어 플레인 & 데이터 플레인](architecture-control-data-plane)
> - [기술 스택](tech-stack)
