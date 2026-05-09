# 🚀 로드맵

> Aegis-Pi의 M0~M7 구현 흐름과 현재 상태를 정리한다.

---

## 전체 단계

| 단계 | 목표 | 상태 |
|---|---|---|
| M0 | `factory-a` Safe-Edge 기준선 구축 | 완료. 일부 보류 항목 존재 |
| M1 | AWS EKS Hub 기준선 구성 | Issue 0~10, 12 완료 |
| M2 | Tailscale Mesh VPN + Hub-Spoke 연결 | 완료 |
| M3 | GitHub Actions / ECR / ArgoCD 배포 파이프라인 | 설계/착수 |
| M4 | Edge Agent + IoT Core + S3 데이터 플레인 | 대기 |
| M5 | factory-b/c VM Spoke 확장 | 대기 |
| M6 | Risk Twin + Data / Dashboard VPC 관제 화면 | 대기 |
| M7 | 3 factory 통합 검증 | 대기 |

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
| M3 | push → build → ECR → values update → ArgoCD sync → factory-a rollout 검증 |
| M4 | Edge Agent real mode가 factory-a 데이터를 IoT Core/S3로 송신하고 정규화 경로가 동작 |
| M5 | factory-b/c가 dummy mode로 Hub에 연결되고 ApplicationSet 대상에 포함 |
| M6 | Risk Score와 Dashboard Web/API가 공장별 안전/주의/위험 상태를 표시 |
| M7 | 운영형/테스트베드/Failover/배포 롤백/문서 기준 통합 검증 완료 |

---

## 현재 개발 초점

현재 다음 실작업은 M3 Issue 1이다.

```text
charts/aegis-spoke
envs/factory-a/values.yaml
envs/factory-b/values.yaml
envs/factory-c/values.yaml
.github/workflows
```

공통 Helm chart와 공장별 values 경계를 먼저 정해야 GitHub Actions, ECR, ApplicationSet, M4 Edge Agent 배포가 같은 구조를 공유할 수 있다.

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

> **관련 문서**
> - [프로젝트 개요](project-overview)
> - [제어 플레인 & 데이터 플레인](architecture-control-data-plane)
> - [기술 스택](tech-stack)
