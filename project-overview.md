# 🎯 프로젝트 개요

> Aegis-Pi의 문제 정의, 해결 방향, 대상 사용자, 핵심 기능, MVP 범위를 정리한 기준 문서다.

---

## 🔍 배경 & 문제 정의

Aegis-Pi의 전신인 **Safe-Edge**는 Raspberry Pi 3-node K3s 기반의 단일 공장 엣지 모니터링 시스템이다.  
이 기준선은 실제 센서 수집, AI 추론, Failover/Failback, GitOps 배포 등 의미 있는 성과를 냈다.

그러나 다음 **3가지 구조적 한계**가 있었다.

| # | 한계 | 설명 |
|---|---|---|
| 1️⃣ | **중앙 관제 없음** | 여러 공장을 한 화면에서 함께 볼 수 있는 운영 구조가 없다 |
| 2️⃣ | **위험 상태 미표준화** | 공장 단위 위험 수준을 정량화해 비교하는 상위 관제 계층이 없다 |
| 3️⃣ | **단일 공장 한계** | 로컬 엣지 기준선이 멀티 환경 Fleet 운영과 클라우드 데이터 플레인으로 확장되지 않는다 |

---

## 💡 해결 방향

Aegis-Pi는 Safe-Edge의 자산을 유지하면서 아래 방향으로 확장한다.

```
factory-a Safe-Edge 기준선 복구 및 검증
    ↓
AWS EKS Hub 구성 (중앙 배포 / 운영 관측)
    ↓
Tailscale Mesh VPN으로 Hub-Spoke 연결
    ↓
Edge Agent → IoT Core → latest status / S3 raw 데이터 수집 경로 구성
    ↓
Lambda/SQS 기반 latest status 반영 + S3 raw 보존
    ↓
Data / Dashboard VPC의 Risk Engine으로 공장별 위험 상태 계산
    ↓
Dashboard VPC에서 관리자 관제 화면과 일일 운영 리포트 제공
```

**핵심 원칙**
- 엣지 런타임(K3s)과 GitOps(ArgoCD)는 그대로 유지한다.
- 클라우드 수집 진입점은 AWS IoT Core로 표준화한다.
- 대시보드는 초저지연 제어 화면이 아니라 준실시간 관제 화면으로 정의한다.
- 관제 화면은 Tailscale/VPN 의존 없이 퍼블릭 인증 경로로 제공한다.
- 데이터 평면과 제어 평면은 고객의 역할/접근/보안 요구사항에 맞춰 분리한다.

---

## 📝 2026-05-13 멘토링 반영

### 기존 초안

기존 개요는 Safe-Edge를 멀티 공장 중앙 관제 구조로 확장하는 큰 흐름을 설명했다. 주요 흐름은 `factory-a` 기준선, AWS EKS Hub, Tailscale Hub-Spoke, IoT Core -> S3, Risk Score, Dashboard였다.

### 변경 이유

멘토링에서는 기술 구성 자체보다 고객 요구사항, 준실시간성 정의, 검증 지표, CI/CD 필요성을 설명해야 한다는 피드백이 있었다.

### 보강 방향

기존 초안은 유지하되, latest status 계층, 일일 운영 리포트 초안, 모델/설정 업데이트 피드백 루프를 MVP 최소 범위로 보강한다. Dual VPC는 정답이 아니라 고객 보안/역할 분리 요구를 고려한 목표 구조로 설명한다.

---

## 👥 대상 사용자

| 구분 | 대상 | 주요 니즈 |
|---|---|---|
| **1차** | 본사 관제 담당자 | 여러 공장의 위험 상태를 한 화면에서 빠르게 파악 |
| **2차** | 현장 운영자 | 자신이 담당하는 공장의 센서·시스템 상태 확인 |
| **2차** | 배포 담당 개발자 | GitOps 기반 배포 상태 및 롤아웃 결과 확인 |
| **참조** | 발표·검토·지도 이해관계자 | 시스템 구조와 설계 의도 파악 |

---

## ⚙️ 핵심 기능

**현재 구축된 기능 (factory-a)**
- Raspberry Pi 3-node K3s 기반 생존형 엣지 운영
- ArgoCD + Helm 기반 GitOps 배포
- Longhorn 기반 엣지 스토리지 복제
- InfluxDB + Grafana 기반 센서 / AI / 노드 상태 시각화
- worker2 장애 → worker1 Failover → Failback 자동화

**목표 확장 기능 (전체 MVP)**
- AWS EKS Hub 기반 멀티 공장 Fleet 중앙 관리
- IoT Core → latest status / S3 raw 기반 표준화된 데이터 수집
- Risk Score Engine 기반 공장별 위험 상태 정량화
- Dashboard VPC 기반 관리자 관제 화면
- S3에 적재된 이상 이벤트와 Risk 결과 기반 일일 운영 리포트 초안 생성

---

## 📦 MVP 범위

### ✅ 포함

| 항목 | 설명 |
|---|---|
| factory-a 운영형 Spoke | 실제 Raspberry Pi 기반, 실제 센서 입력 |
| factory-b 테스트베드 Spoke | Mac mini VM K3s, Dummy 시뮬레이션 입력 |
| factory-c 테스트베드 Spoke | Windows VM K3s, Dummy 시뮬레이션 입력 |
| AWS EKS Hub | 중앙 배포 / 운영 관측 |
| Data / Dashboard VPC | 데이터 처리 / Risk 계산 / 사용자 대시보드 |
| Tailscale Hub-Spoke 연결 | 메시 VPN 기반 제어망 |
| IoT Core → latest status / S3 raw 수집 경로 | 공장별 준실시간 상태 반영과 원본 데이터 적재 |
| latest status 처리 계층 | Lambda/SQS/SNS 등 얇은 이벤트 처리로 준실시간 상태 반영 |
| Risk Score 위험 판정 | 안전 / 주의 / 위험 3단계 |
| 메인 관제 화면 | 공장별 상태 카드, 센서 현황, 이상 목록, 로그 |
| 일일 운영 리포트 | S3 이벤트/이미지/Risk 결과 기반 LLM 요약 초안 |

### ❌ 제외 (후속 단계)

| 항목 | 이유 |
|---|---|
| 완전 자동 모델 재학습 | MVP 범위 초과 |
| 운영자 승인 없는 모델 자동 교체 | 운영 위험이 크므로 승인 기반 GitOps 배포로 제한 |
| 공장별 상세 커스텀 알람 정책 | MVP 이후 고도화 |
| 완전 자동화된 장애/복구 리허설 | 운영 자동화 고도화 단계 |
| 장기 이력 분석 계층 | 장기 저장소 설계 필요 |

---

## 🏁 MVP 완료 기준

MVP는 아래 조건을 모두 만족할 때 완료로 판정한다.

- `factory-a`, `factory-b`, `factory-c`가 Hub에서 독립 공장으로 식별된다.
- 운영형 `factory-a`는 실제 센서 입력 기반 상태를 Hub로 전송한다.
- 테스트베드형 `factory-b`, `factory-c`는 Dummy 시나리오 기반 상태를 전송한다.
- Hub 관제 화면에서 공장별 **안전 / 주의 / 위험** 상태가 표시된다.
- Dashboard는 정의된 준실시간 목표 안에서 latest status를 조회한다.
- 이상 이벤트와 Risk 결과를 바탕으로 하루 1회 운영 리포트 초안이 생성된다.
- 배포, 데이터 수집, 장애 시나리오 동작이 설계 문서와 일치한다.

---

> **관련 문서**
> - [🧠 위험 관제 구조](concept-risk-monitoring)
> - [📊 Risk Score 모델](concept-risk-score)
> - [🚀 roadmap](roadmap)
