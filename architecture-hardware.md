# 📍 하드웨어 배치 & 인프라 구성

> Aegis-Pi를 구성하는 물리 노드, VM, 클라우드 리소스의 배치와 스펙을 정리한다.

---

## 🏭 factory-a — 운영형 Spoke

실제 공장 환경을 대표하는 Raspberry Pi K3s 3-node 클러스터다.

### 노드 구성

```
factory-a 클러스터
├── master   10.10.10.10  ── K3s Control Plane
├── worker1  10.10.10.11  ── Failover Standby
└── worker2  10.10.10.12  ── 센서 / AI / Audio 우선 배치
```

| 노드 | IP | 역할 | 특이사항 |
|---|---|---|---|
| `master` | 10.10.10.10 | K3s Control Plane | OS cron 기반 failback 실행 |
| `worker1` | 10.10.10.11 | Failover Standby | worker2 장애 시 워크로드 승계 |
| `worker2` | 10.10.10.12 | 센서·AI·Audio 우선 | Preferred Affinity 설정 |

### 워크로드 배치 정책

```yaml
# worker2를 선호하되, 불가 시 worker1으로 스케줄
affinity:
  nodeAffinity:
    preferred: worker2
tolerationSeconds: 30   # worker2 NotReady 후 30초 뒤 worker1으로 이동
```

- **Failover**: worker2가 NotReady가 되면 30초 후 worker1에서 자동 기동
- **Failback**: master의 OS cron이 worker2 Ready 상태를 확인 후 순차 재배치
- **조건부 Failback**: worker2에 대상 Pod가 이미 Running이면 skip

### 관리 UI 주소

| 서비스 | 주소 | 비고 |
|---|---|---|
| ArgoCD | `http://10.10.10.200` | MetalLB LoadBalancer IP |
| Longhorn | `http://10.10.10.201` | MetalLB LoadBalancer IP |
| Grafana | `http://10.10.10.202` | MetalLB LoadBalancer IP |

---

## ☁️ 2번 VPC — Control / Management VPC

중앙 배포와 운영 관측을 담당하는 AWS EKS Hub 영역이다.

### 클러스터 기본값

| 항목 | 값 |
|---|---|
| **Region** | ap-south-1 (Mumbai) |
| **Cluster** | AEGIS-EKS |
| **Kubernetes** | 1.34 |
| **Node Group** | AEGIS-EKS-node |
| **Instance** | t3.medium × 2 (ON_DEMAND) |
| **AZ** | ap-south-1a, ap-south-1c |
| **VPC CIDR** | 10.0.0.0/16 |

### 네트워크 구성

```
VPC (10.0.0.0/16)
├── Public Subnet (ap-south-1a)   ── NAT Gateway, ALB
├── Public Subnet (ap-south-1c)   ── NAT Gateway, ALB
├── Private Subnet (ap-south-1a)  ── EKS Node
└── Private Subnet (ap-south-1c)  ── EKS Node

Internet Gateway
NAT Gateway (AZ별 1개)
```

### Admin UI (HTTPS)

| 서비스 | 주소 |
|---|---|
| ArgoCD | `https://argocd.minsoo-tech.cloud` |
| Grafana | `https://grafana.minsoo-tech.cloud` |

> Route53 → ACM → 공유 Public ALB → Ingress 경로로 제공된다.

## 📊 1번 VPC — Data / Dashboard VPC

사용자 대시보드와 데이터 처리를 담당하는 후속 VPC다. Control / Management VPC와 직접 네트워크 연결하지 않고, S3 processed/latest와 latest status store를 read-only IAM 권한으로 조회한다.

| 영역 | 역할 |
|---|---|
| Public Subnet | ALB, WAF, ACM |
| Private App Subnet | Dashboard Web/API, Event Processor, Risk Engine |
| Private Data Subnet | RDS/PostgreSQL, Redis/ElastiCache, OpenSearch |

---

## 📝 2026-05-13 멘토링 반영

### 기존 초안

기존 하드웨어/인프라 문서는 `factory-a`를 실제 Raspberry Pi 운영형 Spoke로 두고, `factory-b/c`를 Mac/Windows VM 테스트베드 Spoke로 구성하는 계획을 설명했다.

### 변경 이유

멘토링에서는 VM Spoke가 실제 공장 환경을 완전히 대체한다는 식으로 보이지 않도록, 무엇을 검증하기 위한 테스트베드인지 명확히 해야 한다는 피드백이 있었다.

### 보강 방향

`factory-b/c`는 실센서 정확도 검증이 아니라 멀티 Spoke 배포, topic/prefix 분리, 수신 성공률, 지연시간, Risk Score 분리 계산, Dashboard 카드 분리 표시를 검증하는 환경으로 설명한다.

---

## 🖥️ factory-b — 테스트베드 Spoke (Mac mini)

Mac mini 위에 UTM VM을 올려 K3s 단일 노드 클러스터를 구성한다.
`factory-b`는 실제 센서 정확도를 검증하는 환경이 아니라, 멀티 factory 확장 시 중앙 배포, topic/prefix 분리, 데이터 수신 성공률, 지연시간, Risk Score 분리 계산을 검증하는 테스트베드다.

| 항목 | 값 |
|---|---|
| **Host** | Mac mini |
| **VM Tool** | UTM |
| **Guest OS** | Ubuntu Server LTS |
| **CPU** | 2 vCPU |
| **Memory** | 4 GiB |
| **Disk** | 40 GiB |
| **Network** | Shared 또는 Bridged |
| **K3s 구성** | Single-node |
| **입력 방식** | Dummy Sensor (stable-lab 프로파일) |

---

## 🖥️ factory-c — 테스트베드 Spoke (Windows)

Windows PC 위에 VirtualBox VM을 올려 K3s 단일 노드 클러스터를 구성한다.
`factory-c`는 Windows 호스트 기반 VM에서도 동일한 Spoke 패턴이 적용되는지 확인하고, noisy-vm 프로파일로 더 불안정한 dummy anomaly 시나리오를 검증한다.

| 항목 | 값 |
|---|---|
| **Host** | Windows PC |
| **VM Tool** | VirtualBox |
| **Guest OS** | Ubuntu Server LTS |
| **CPU** | 2 vCPU |
| **Memory** | 4 GiB |
| **Disk** | 40 GiB |
| **Network** | NAT 또는 Bridged |
| **K3s 구성** | Single-node |
| **입력 방식** | Dummy Sensor (noisy-vm 프로파일) |

---

## ✅ VM Spoke 검증 목표

`factory-b/c`의 목적은 실제 공장 설비를 완전히 대체하는 것이 아니라, 멀티 Spoke 관제 흐름이 공장별로 분리되어 동작하는지 증명하는 것이다.

| 검증 항목 | 기준 |
|---|---|
| 클러스터 식별 | Hub에서 `factory-a/b/c`가 독립 Spoke로 구분됨 |
| 배포 분리 | ApplicationSet이 factory별 values를 적용함 |
| topic 분리 | `aegis/factory-b/*`, `aegis/factory-c/*`로 분리 송신 |
| S3 prefix 분리 | `raw/factory-b/`, `raw/factory-c/` 경로에 분리 적재 |
| payload 기준 | 실제 센서/상태 메시지와 유사한 크기와 주기 사용 |
| 수신 성공률 | 정해진 기간 동안 factory별 성공률/실패율 측정 |
| 지연시간 | IoT Core 수신부터 latest status 반영까지 측정 |
| Risk Score | factory별 위험도가 독립 계산됨 |
| Dashboard 표시 | 공장별 카드와 상태 변화가 분리 표시됨 |

MVP 문서에서는 VM Spoke를 "실제 센서 검증"이 아니라 "멀티 공장 데이터/배포 흐름 검증"으로 설명한다.

---

## 🔑 리소스 명명 규칙

모든 AWS 리소스는 아래 패턴을 따른다.

```
AEGIS-[resource]-[feature]-[zone]

예시:
  AEGIS-EKS              → EKS 클러스터
  AEGIS-EKS-node         → Node Group
  AEGIS-VPC              → VPC
  AEGIS-NAT-public-a     → NAT Gateway (ap-south-1a)
  AEGIS-AMP-hub          → AMP Workspace
  AEGIS-IoTThing-factory-a → IoT Thing
```

---

> **관련 문서**
> - [🖥️ 시스템 아키텍처](architecture-system)
> - [💾 데이터 생명주기](architecture-data-lifecycle)
> - [🔴 Failover & 복구](scenario-failover-recovery)
