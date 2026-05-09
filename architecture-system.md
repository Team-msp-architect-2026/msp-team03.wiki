# 🖥️ 시스템 아키텍처

> Aegis-Pi의 현재 구축 구조와 목표 확장 구조를 다이어그램으로 정리한다.

---

## 📐 현재 검증 구조

현재 검증된 구조는 **운영형 Spoke 1개(factory-a) + AWS EKS Hub + Tailscale Hub-Spoke 연결** 기준선이다. 비용 절감을 위해 AWS 리소스는 삭제된 상태를 기준으로 하며, 동일 구조는 Terraform/Ansible/build script로 재생성한다.

```
┌─────────────────────────────────────────────────────────────┐
│                     AWS EKS Hub                             │
│  Region: ap-south-1  /  Cluster: AEGIS-EKS                  │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   argocd     │  │ observability│  │      risk        │  │
│  │              │  │              │  │  (후속)           │  │
│  │  ArgoCD      │  │  Prometheus  │  │                  │  │
│  │  GitOps      │  │  Agent       │  └──────────────────┘  │
│  │  제어         │  │  Grafana     │  ┌──────────────────┐  │
│  └──────────────┘  │  (AMP 연동)  │  │   ops-support    │  │
│                    └──────────────┘  │  (후속)           │  │
│                                      └──────────────────┘  │
│  Admin UI: https://argocd.minsoo-tech.cloud                 │
│            https://grafana.minsoo-tech.cloud                │
└─────────────────────────────┬───────────────────────────────┘
                              │ Tailscale Mesh VPN
              ┌───────────────▼───────────────┐
              │        factory-a              │
              │  Raspberry Pi K3s 3-node      │
              │                               │
              │  master  10.10.10.10          │
              │  worker1 10.10.10.11          │
              │  worker2 10.10.10.12          │
              │                               │
              │  ┌──────────┐ ┌───────────┐   │
              │  │monitoring│ │ ai-apps   │   │
              │  │InfluxDB  │ │ BME280    │   │
              │  │Prometheus│ │ Vision AI │   │
              │  │Grafana   │ │ Audio AI  │   │
              │  └──────────┘ └───────────┘   │
              └───────────────────────────────┘
```

---

## 🎯 목표 구조

전체 MVP 완성 시 목표하는 Hub-Spoke 멀티 팩토리 구조다. 최신 기준은 1번 VPC를 Data / Dashboard VPC, 2번 VPC를 Control / Management VPC로 분리한다.

```
factory-a / factory-b / factory-c
  ├── 제어 경로
  │     → 2번 VPC: Control / Management VPC
  │     → EKS Hub / ArgoCD / Tailscale / Prometheus Agent / Grafana
  │
  └── 데이터 경로
        → AWS IoT Core
        → S3 raw
        → 1번 VPC: Data / Dashboard VPC
        → Event Processor / Risk Engine / Dashboard Web/API
```

---

## 🗂️ 네임스페이스 구성

### Hub 네임스페이스

| 네임스페이스 | 역할 | 주요 워크로드 |
|---|---|---|
| `argocd` | 멀티 Spoke 배포 제어 | ArgoCD, ApplicationSet |
| `observability` | 메트릭 수집·쿼리 | Prometheus Agent, Grafana |
| `risk` | 후속 위험 처리 검증 또는 공통 risk workload | Risk 관련 초기 워크로드 |
| `ops-support` | 파이프라인 상태 집계 | Pipeline Status Aggregator |

최신 목표 구조에서 사용자 대시보드와 Risk 계산의 주 실행 위치는 1번 Data / Dashboard VPC다. Hub EKS의 `risk` namespace는 전환/검증 단계의 배치 후보로 유지한다.

### Spoke 네임스페이스 (factory-a 기준)

| 네임스페이스 | 역할 | 주요 워크로드 |
|---|---|---|
| `argocd` | 로컬 GitOps 배포 제어 | ArgoCD |
| `longhorn-system` | 분산 스토리지 | Longhorn |
| `monitoring` | 로컬 관측 | InfluxDB, Prometheus, Grafana |
| `ai-apps` | 센서·AI 워크로드 | BME280, Vision AI, Audio AI, Image Prepull |

---

## 🔗 Hub-Spoke 연결 방식

Hub와 Spoke는 **Tailscale Mesh VPN**으로 연결한다.

```
Hub EKS (Tailscale Kubernetes Operator)
    ↔  Tailnet (메시 네트워크)
    ↔  factory-a-master (tag: aegis-spoke-prod, factory-a)
    ↔  factory-b-node  (tag: aegis-spoke-testbed, factory-b)
    ↔  factory-c-node  (tag: aegis-spoke-testbed, factory-c)
```

Hub의 ArgoCD는 Tailscale IP를 통해 각 Spoke의 K3s API에 접근하고,  
ApplicationSet으로 공장별 워크로드를 선언적으로 배포·관리한다.

현재 M2 기준으로 `factory-a-master` Tailnet 참여, EKS Hub Tailscale Operator, ArgoCD `factory-a` cluster 등록과 smoke Application Sync/Healthy까지 검증했다.

---

## 🔄 ArgoCD 운영 모델 전환

현재 factory-a는 local ArgoCD가 Safe-Edge baseline을 관리한다. M3 배포 파이프라인과 함께 Hub ArgoCD 중심 구조로 단계적으로 전환한다.

### 현재 구조

```
factory-a local ArgoCD
  → monitoring  (InfluxDB, Prometheus, Grafana)
  → ai-apps     (BME280, Vision AI, Audio AI)

Hub ArgoCD
  → 신규 workload만 담당 (edge-agent 등)
```

### 목표 구조

```
Hub ArgoCD (ApplicationSet)
  → factory-a Safe-Edge baseline + edge-agent
  → factory-b testbed workload
  → factory-c testbed workload
```

### 전환 전략

```
1단계: 병행 준비
  factory-a local ArgoCD 기존 baseline 유지
  Hub ArgoCD는 edge-agent 등 신규 workload만 관리

2단계: Hub 관리 범위 확대
  Hub ArgoCD에서 factory-a workload diff 확인
  manual sync / prune 비활성으로 부분 이관

3단계: local ArgoCD 비활성화
  Hub ArgoCD Sync/Healthy 확인 후 local auto-sync 중지

4단계: local ArgoCD 제거 또는 보관
  안정 확인 후 argocd namespace cleanup
```

Hub 연결 장애(EKS / Tailscale / 인터넷) 중에는 신규 배포·롤백이 중단되지만, K3s runtime, Longhorn, 기존 Pod는 계속 동작한다. factory-a는 안정화 후 자주 CD하지 않는 대상이므로 이 트레이드오프는 MVP에서 수용 가능하다고 판단한다.

---

> **관련 문서**
> - [🔀 제어 플레인 & 데이터 플레인](architecture-control-data-plane)
> - [📍 하드웨어 배치](architecture-hardware)
> - [🧱 기술 스택](tech-stack)
