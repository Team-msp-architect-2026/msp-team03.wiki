# 🛡️ Aegis-Pi Wiki

> **msp-team03의 Aegis-Pi Risk Twin 설계 Wiki**

공장 엣지 시스템은 장애가 나도 즉시 멈추면 안 되고,  
중앙 관리자는 각 공장의 위험 상태와 원인을 빠르게 알아야 한다.

Aegis-Pi는 Raspberry Pi K3s 엣지에서 장애와 데이터 공백을 측정하고,  
이를 표준 상태 이벤트와 **Risk Score**로 변환해 중앙에서 비교 가능하게 만드는 플랫폼이다.

---

## 🧭 현재 기준

이 Wiki의 최신 기준은 `msp-team03/docs`와 구현 저장소 `git_clone/Aegis-pi`의 내용을 함께 반영한다.

| 기준 | 내용 |
|---|---|
| 최신 아키텍처 | `msp-team03/docs/planning/15_cloud_architecture_final.md` |
| 진행 상태 | `msp-team03/docs/issues/MASTER_CHECKLIST.md` |
| 런타임 설정 | `git_clone/Aegis-pi/configs/runtime/runtime-config.yaml` |
| 구현 근거 | `git_clone/Aegis-pi/apps`, `infra`, `charts`, `envs`, `scripts` |

---

## 📝 2026-05-13 멘토링 반영

기존 Wiki는 Aegis-Pi의 목표 구조와 문서 링크를 빠르게 보여주는 인덱스 역할에 집중했다. 멘토링 이후에는 최신 구조만 나열하는 것이 아니라, Dual VPC, latest status, VM Spoke, CI/CD, 일일 운영 리포트가 왜 추가·보강됐는지 각 상세 문서에서 설명하도록 정리한다.

---

## 📋 프로젝트 현황

| 항목 | 내용 |
|---|---|
| **프로젝트명** | Aegis-Pi |
| **엣지 플랫폼** | Raspberry Pi 3-node K3s (factory-a) |
| **클라우드 Hub** | AWS EKS (ap-south-1, AEGIS-EKS) |
| **데이터 수집** | AWS IoT Core → latest status / S3 raw |
| **위험도 판정** | Risk Score Engine (8개 지표 가중 합산) |
| **관제 화면** | Grafana + Dashboard VPC Web |
| **배포 방식** | ArgoCD GitOps + GitHub Actions + ECR |

| 마일스톤 | 상태 |
|---|---|
| M0 factory-a Safe-Edge 기준선 | 완료. NFS Cold Storage와 일부 Hot/Cold 자동화는 보류 |
| M1 Hub 클라우드 기반 | Issue 0~10, 12 완료. 운영 보안 강화는 백로그 |
| M2 Mesh VPN + Hub-Spoke | 완료 |
| M3 배포 파이프라인 | 설계/착수 단계 |
| M4 데이터 플레인 | 대기 |
| M5 VM Spoke 확장 | 대기 |
| M6 Risk Twin + Dashboard + 일일 운영 리포트 | 대기 |
| M7 통합 검증 | 대기 |

현재 비용 관점에서는 AWS Hub/foundation 리소스가 삭제된 상태를 기준으로 하며, 재생성은 `build-all.sh`/`build-hub.sh` 계열 스크립트와 Terraform/Ansible 기준을 따른다.

---

## 🗺️ 시스템 구성 한눈에 보기

```
factory-a / factory-b / factory-c
    │
    ├── Control path
    │     GitHub Actions → ECR → Hub ArgoCD
    │     → Tailscale Mesh VPN → 각 K3s Spoke rollout
    │
    └── Data path
          Edge Agent → AWS IoT Core
          → latest status store
          → S3 raw / Event Processor / Risk Engine
          → Dashboard Web/API
```

```text
2번 VPC: Control / Management VPC
  - EKS Hub
  - Hub ArgoCD
  - Tailscale Operator / Connector
  - Prometheus Agent / AMP / Grafana

1번 VPC: Data / Dashboard VPC
  - Dashboard Web / API
  - Event Processor
  - Risk Engine
  - RDS / Redis / OpenSearch
```

---

## 📚 문서 구조

### 🎯 프로젝트 이해

| 문서 | 설명 |
|---|---|
| [🎯 프로젝트 개요](project-overview) | 문제 정의, 해결 방향, 대상 사용자, MVP 범위 |
| [🧠 위험 관제 구조](concept-risk-monitoring) | Aegis-Pi 위험 관제 개념과 Safe-Edge에서의 확장 배경 |
| [📊 Risk Score 모델](concept-risk-score) | 8개 지표 가중치, 판정 기준, 공장 프로파일 |

### 🏗️ 아키텍처

| 문서 | 설명 |
|---|---|
| [🖥️ 시스템 아키텍처](architecture-system) | 현재 → 목표 구조 다이어그램 |
| [🔀 제어 플레인 & 데이터 플레인](architecture-control-data-plane) | 두 플레인 분리 설계 |
| [📍 하드웨어 배치](architecture-hardware) | 물리 노드 구성, Hub AWS 구성 |
| [💾 데이터 생명주기](architecture-data-lifecycle) | Hot/Cold 저장, IoT topic 구조 |
| [🛡️ Dashboard VPC 설계](architecture-dashboard-vpc) | 관제 접근 보안 설계 |

### 🧱 기술 & 컴포넌트

| 문서 | 설명 |
|---|---|
| [🧱 기술 스택](tech-stack) | 레이어별 기술 정리 |
| [⚙️ Edge Agent](component-edge-agent) | 엣지 데이터 수집 및 IoT Core 송신 |
| [⚙️ Risk Normalizer](component-risk-normalizer) | S3 raw 데이터 정규화 |
| [⚙️ Risk Score Engine](component-risk-score-engine) | 공장별 위험도 계산 |
| [⚙️ Pipeline Status Aggregator](component-pipeline-status-aggregator) | 수집 파이프라인 상태 집계 |

### 📺 관제 화면 설계

| 문서 | 설명 |
|---|---|
| [👤 사용자 플로우](dashboard-user-flow) | 관제 담당자의 화면 탐색 흐름 |
| [🖼️ 화면 구성](dashboard-screen-design) | 패널 구성 및 상태 표현 방식 |
| [🗄️ 데이터 모델](dashboard-data-model) | InfluxDB 스키마 및 Hub API 설계 |

### 🏛️ 설계 결정 기록 (ADR)

| 문서 | 설명 |
|---|---|
| [K3s vs Greengrass](adr-k3s-vs-greengrass) | 엣지 런타임 선택 근거 |
| [Foundation / Hub 분리](adr-foundation-hub-split) | Terraform 구조 분리 이유 |
| [IoT Core 채택](adr-iot-core) | 클라우드 수집 진입점 선택 근거 |
| [Dashboard VPC 독립 설계](adr-dashboard-vpc) | 관제 접근 보안 설계 이유 |

### 🎬 운영 시나리오

| 문서 | 설명 |
|---|---|
| [🟢 평시 운영](scenario-normal-operation) | 정상 상태 데이터 흐름 |
| [🟠 이상 감지](scenario-anomaly-detection) | 위험도 상승 및 관제 반영 흐름 |
| [🔴 Failover & 복구](scenario-failover-recovery) | 노드 장애 → 자동 승계 → 복구 흐름 |

### 🚀 로드맵

| 문서 | 설명 |
|---|---|
| [🚀 로드맵](roadmap) | M0~M7 단계별 목표 및 완료 기준 |

---

> 📝 이 Wiki는 코드 구현 상세를 그대로 옮기는 문서가 아니라, msp-team03 제출/공유용으로 설계 의도와 최신 구조를 설명하는 문서입니다.
