# 🔀 제어 플레인 & 데이터 플레인

> Aegis-Pi는 배포·운영 경로(제어 플레인)와 데이터 수집·처리 경로(데이터 플레인)를 명확히 분리해 설계한다.

---

## 🤔 왜 두 플레인을 분리하는가

단일 경로로 배포와 데이터 수집을 함께 처리하면 아래 문제가 생긴다.

- 배포 실패 시 데이터 수집도 함께 중단될 위험
- 관제 화면이 배포 파이프라인 상태에 의존
- 침해 발생 시 배포 권한과 데이터 접근 권한이 함께 노출

Aegis-Pi는 두 플레인을 **책임·기술·경로** 모두 분리한다.

| 구분 | 제어 플레인 | 데이터 플레인 |
|---|---|---|
| **목적** | 워크로드 배포 및 운영 | 센서·상태 데이터 수집 및 처리 |
| **주체** | 개발자 / 운영자 | 자동화된 에이전트 |
| **경로** | GitHub → ECR → Hub ArgoCD → K3s | Edge Agent → IoT Core → S3 → Risk Engine |
| **장애 격리** | 배포 실패가 데이터에 영향 없음 | 데이터 이상이 배포에 영향 없음 |

---

## ⚙️ 제어 플레인

배포와 운영 설정을 관리하는 경로다.

```
개발자 / 운영자
    │
    │  git push
    ▼
GitHub Repository
    │
    │  CI: 이미지 빌드 & 테스트
    ▼
GitHub Actions
    │
    │  이미지 push
    ▼
Amazon ECR
    │
    │  이미지 태그 변경 감지
    ▼
ArgoCD (Hub)
    │
    │  Tailscale Mesh VPN
    ├──────────────────────── factory-a K3s rollout
    ├──────────────────────── factory-b K3s rollout
    └──────────────────────── factory-c K3s rollout
```

### 운영형 vs 테스트베드형 배포 정책 차이

| 항목 | factory-a (운영형) | factory-b/c (테스트베드) |
|---|---|---|
| **배포 실패 시** | 수동 확인 후 대응 | 자동 롤백 허용 |
| **sync 정책** | 보수적 (manual sync 우선) | 자동 sync 허용 |
| **ArgoCD 접근** | tag: aegis-spoke-prod | tag: aegis-spoke-testbed |

---

## 📡 데이터 플레인

센서·상태 데이터를 수집·정규화·판단하는 경로다.

```
factory-a                 factory-b / factory-c
──────────────────        ──────────────────────────
BME280 센서               Dummy Sensor 시뮬레이션
Vision AI                 (runtime-config.yaml 기반)
Audio AI
    │                              │
    ▼                              ▼
InfluxDB (로컬 1일 보존)      InfluxDB (로컬 1일 보존)
    │                              │
    └──────────┬────────────────────┘
               ▼
          Edge Agent
    (센서·시스템·파이프라인 상태
     표준 schema 변환)
               │  MQTT (TLS + 인증서)
               ▼
        AWS IoT Core
               │  IoT Rule
               ▼
           S3 Bucket
          raw/ prefix
               │
               ▼
       Event Processor / Risk Normalizer
    (source_type별 정규화)
               │
               ▼
     Risk Score Engine
    (가중 합산 위험도 계산)
               │
       ┌───────┴───────┐
       ▼               ▼
  S3 processed/   latest status store
                 (latest object/table)
                        │
                        ▼
                 Dashboard VPC
               관리자 관제 화면
```

### Edge Agent가 송신하는 데이터 유형

| 데이터 유형 | 설명 | IoT Topic |
|---|---|---|
| `sensor` | 온도·습도·기압·AI·소리 결과 | `aegis/{factory_id}/sensor` |
| `system_status` | 클러스터 노드 상태 | `aegis/{factory_id}/system_status` |
| `device_status` | 카메라·마이크·센서 장치 상태 | `aegis/{factory_id}/device_status` |
| `workload_status` | 핵심 Pod 상태 | `aegis/{factory_id}/workload_status` |
| `heartbeat` | 에이전트 생존 신호 | `aegis/{factory_id}/heartbeat` |

---

## 🏗️ 인프라 책임 경계

Aegis-Pi는 인프라 구성 요소의 책임을 도구별로 명확히 분리한다.

| 도구 | 역할 | 관리 대상 |
|---|---|---|
| **Terraform** | AWS 인프라 선언 | VPC, EKS, S3, AMP, IoT Rule, IRSA, Route53/ACM, ECR |
| **Ansible** | 소프트웨어 bootstrap | ArgoCD, Prometheus Agent, Grafana, LBC, Admin UI Ingress |
| **GitHub Actions** | CI 자동화 | 이미지 빌드, 테스트, ECR push, values/manifest 갱신 |
| **GitHub + ArgoCD** | CD 자동화 | Helm chart sync, ApplicationSet 기반 멀티 Spoke 롤아웃 |

> ⚠️ 이 경계는 고정 원칙이다. GitHub Actions는 운영 클러스터에 직접 `kubectl apply`하지 않고, Terraform은 장기 운영 애플리케이션 Helm release의 source of truth가 되지 않는다.

---

> **관련 문서**
> - [🖥️ 시스템 아키텍처](architecture-system)
> - [⚙️ Edge Agent](component-edge-agent)
> - [🛡️ Dashboard VPC 설계](architecture-dashboard-vpc)
