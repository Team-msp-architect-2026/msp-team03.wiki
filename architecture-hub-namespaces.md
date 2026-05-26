# 🏗️ 아키텍처 — Hub EKS 네임스페이스

> Hub AEGIS-EKS 클러스터의 네임스페이스 구성과 각 네임스페이스에 배포되는 컴포넌트를 정리한다.

---

## 🗂️ 네임스페이스 구성

```text
AEGIS-EKS (ap-south-1)
├── argocd         — GitOps 배포 제어
├── observability  — 모니터링
├── risk           — 위험도 처리 (Lambda, M6 대기)
└── ops-support    — 운영 지원
```

---

## argocd

Hub ArgoCD가 모든 factory의 ApplicationSet을 관리한다.

```text
argocd
├── ArgoCD Server
├── ApplicationSet Controller
└── Application
    ├── aegis-spoke-factory-a  → factory-a K3s (ai-apps namespace)
    ├── aegis-spoke-factory-b  → factory-b K3s (ai-apps namespace)
    └── aegis-spoke-factory-c  → factory-c K3s (ai-apps namespace)
```

ApplicationSet은 factory별 values.yaml을 읽어 공통 `charts/aegis-spoke`를 각 Spoke에 배포한다.

---

## observability

Prometheus Agent가 각 Spoke에서 메트릭을 수집해 AMP로 원격 전송하고, Grafana가 AMP를 조회한다.

```text
observability
├── Prometheus Agent (각 Spoke 메트릭 수집)
├── Grafana (AMP query, IRSA)
└── AWS Load Balancer Controller
```

Grafana ALB는 `minsoo-tech.cloud` DNS를 통해 접근하며, Gabia NS 위임 및 ACM certificate ISSUED 상태에 의존한다.

---

## risk

Risk 계산 컴포넌트 네임스페이스다. M4 Lambda 구현이 완료됐으며, M6 Dashboard 조회 연동을 대기 중이다.

```text
risk
└── (Lambda data-processor는 AWS Lambda로 운영,
     K3s 내부 컴포넌트는 M6 단계에서 배포)
```

---

## ops-support

운영 지원 네임스페이스다. Admin UI Ingress 등 운영 접근 도구를 포함한다.

```text
ops-support
└── Admin UI Ingress
    → ALB → minsoo-tech.cloud (HTTPS)
```

---

## 🔐 IRSA (IAM Role for Service Accounts)

각 ServiceAccount에 필요한 AWS 권한을 IRSA로 바인딩한다.

| ServiceAccount | 권한 범위 |
|---|---|
| Grafana | AMP Query |
| Prometheus Agent | AMP Remote Write |
| Risk Normalizer | S3 read (raw/), DynamoDB write |
| AWS Load Balancer Controller | ELB 관리 |

---

## 🔗 VPC 구성

Hub는 Control / Management VPC(2번) 위에서 동작한다.

```text
Control / Management VPC
  public subnet × 2  — ALB, NAT Gateway
  private subnet × 2 — EKS node group
```

Dashboard/Risk 처리는 별도 1번 Data / Dashboard VPC에 위치할 예정이다(M6 대기).

→ 상세 설계: [🛡️ Dashboard VPC 설계](architecture-dashboard-vpc)

---

> **관련 문서**
> - [🖥️ 시스템 아키텍처](architecture-system)
> - [🔀 제어 플레인 & 데이터 플레인](architecture-control-data-plane)
> - [🌐 Tailscale Mesh VPN](architecture-tailscale-mesh)
> - [🚀 운영 — Hub 재시작](operations-hub-rebuild)
