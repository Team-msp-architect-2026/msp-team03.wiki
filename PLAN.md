# 📋 Aegis-Pi Wiki 작성 계획

> 이 문서는 GitHub Wiki 전체 구성 계획과 페이지별 작성 가이드를 정의한다.
> 기준 저장소는 `msp-team03/`이고, 구현 상세 확인은 `git_clone/Aegis-pi/`를 보조 근거로 사용한다.

---

## 1. Wiki 목적 & 원칙

**목적**
- Aegis-Pi 프로젝트의 설계 철학, 아이디어, 아키텍처를 외부 독자가 이해할 수 있도록 문서화한다.
- `msp-team03` README와 `docs/`가 가진 내용을 GitHub Wiki에서 탐색 가능한 형태로 재구성한다.
- 구현 저장소의 앱/인프라 구조를 반영하되, Wiki는 설계·개념·아키텍처 중심으로 유지한다.

**작성 원칙**
- 처음 보는 사람이 5분 안에 이 프로젝트가 무엇인지 이해할 수 있어야 한다.
- 각 페이지는 독립적으로 읽혀도 이해되어야 한다.
- 이모지는 섹션 헤더와 강조 포인트에만 사용하고 남발하지 않는다.
- 표(Table)와 코드블록을 적극 활용해 가독성을 높인다.
- "이렇게 만들었다"가 아니라 "이런 문제를 이런 구조로 풀겠다"는 설득형 어조로 작성한다.
- 진행 상태는 실제 체크리스트와 맞춘다. 완료되지 않은 기능을 완료로 쓰지 않는다.
- 2026-05-13 멘토링 이후 수정은 기존 초안을 삭제하지 않고, `기존 초안`, `변경 이유`, `보강 방향`을 남기는 방식으로 진행한다.

**Source of truth**

| 구분 | 기준 |
|---|---|
| 공개 설명 | `msp-team03/README.md` |
| 최신 클라우드 아키텍처 | `msp-team03/docs/planning/15_cloud_architecture_final.md` |
| 책임 경계 | `msp-team03/docs/planning/11_delivery_ownership_flow.md` |
| 마일스톤 상태 | `msp-team03/docs/issues/MASTER_CHECKLIST.md` |
| 런타임 필드/공장 프로파일 | `git_clone/Aegis-pi/configs/runtime/runtime-config.yaml` |
| 컴포넌트 구현 위치 | `git_clone/Aegis-pi/apps/*` |

---

## 2. GitHub Wiki 파일 구조

GitHub Wiki는 별도 git repo(`<repo>.wiki.git`)로 관리된다.
`wiki/` 폴더를 그대로 해당 repo에 push하면 된다.

```
wiki/
├── PLAN.md                                      # 이 파일 (작성 계획)
├── Home.md                                      # 메인 인덱스 (필수)
├── _Sidebar.md                                  # 좌측 네비게이션 (필수)
│
├── project-overview.md
├── concept-risk-monitoring.md
├── concept-risk-score.md
│
├── architecture-system.md
├── architecture-control-data-plane.md
├── architecture-hardware.md
├── architecture-data-lifecycle.md
├── architecture-dashboard-vpc.md
│
├── tech-stack.md
│
├── component-edge-agent.md
├── component-risk-normalizer.md
├── component-risk-score-engine.md
├── component-pipeline-status-aggregator.md
│
├── dashboard-user-flow.md
├── dashboard-screen-design.md
├── dashboard-data-model.md
│
├── adr-k3s-vs-greengrass.md
├── adr-foundation-hub-split.md
├── adr-iot-core.md
├── adr-dashboard-vpc.md
│
├── scenario-normal-operation.md
├── scenario-anomaly-detection.md
├── scenario-failover-recovery.md
│
└── roadmap.md
```

**총 페이지 수**: Home + _Sidebar + PLAN 포함 **27개**

현재 보강 우선순위는 다음과 같다.

| 우선순위 | 작업 | 이유 |
|---|---|---|
| 1 | `Home.md`, `_Sidebar.md`, `roadmap.md` 정리 | Wiki 진입점과 링크 깨짐 해결 |
| 2 | 아키텍처 페이지 최신화 | 1번/2번 VPC, Hub-Spoke, Risk 처리 위치를 최신 기준으로 통일 |
| 3 | 컴포넌트 페이지 최신화 | Edge Agent, Risk Normalizer, Risk Engine, Pipeline Aggregator 책임 분리 |
| 4 | ADR/시나리오 페이지 추가 | README에서 안내하는 문서 링크 완성 |
| 5 | 용어 점검 | `Control / Management VPC`, `Data / Dashboard VPC` 기준으로 표현 통일 |

---

## 3. 페이지별 작성 계획

### 📌 Home.md
- **목적**: 프로젝트 한 눈에 보기, 전체 문서 링크 인덱스
- **주요 내용**
  - 프로젝트 한 줄 소개
  - 현재 구성 요약 (factory-a / Hub / 목표 구조) 표
  - 섹션별 링크 카드
- **참조 파일**: `docs/planning/00_project_overview.md`, `README.md`

---

### 📌 _Sidebar.md
- **목적**: GitHub Wiki 좌측 네비게이션 메뉴
- **주요 내용**
  - 섹션 헤더 + 각 페이지 링크 계층 구조
- **참조 파일**: 없음 (Home.md 목차 기반으로 작성)

---

### 📌 project-overview.md
- **제목**: 🎯 프로젝트 개요
- **주요 내용**
  1. 배경 & 문제 정의 (Safe-Edge의 3가지 한계)
  2. 해결 방향 (멀티 팩토리 Hub-Spoke 구조)
  3. 대상 사용자 (1차: 본사 관제 담당자, 2차: 현장 운영자, 배포 개발자)
  4. 핵심 기능 목록
  5. MVP 포함/제외 범위 표
- **참조 파일**
  - `docs/planning/00_project_overview.md`
  - `docs/product/00_mvp_scope.md`
  - `docs/planning/10_portfolio_idea_assessment.md`

---

### 📌 concept-risk-monitoring.md
- **제목**: 🧠 핵심 개념 — 위험 관제 구조
- **주요 내용**
  1. 위험 관제 개념 (물리 공장 상태를 디지털 지표로 복제)
  2. Safe-Edge에서 Aegis-Pi로 확장하게 된 배경
  3. 운영형 Spoke(factory-a)와 테스트베드형 Spoke(factory-b/c)의 차이
  4. 단순 모니터링 대시보드와의 차이
- **참조 파일**
  - `docs/planning/00_project_overview.md`
  - `docs/planning/01_safe_edge_transition.md`
  - `docs/planning/10_portfolio_idea_assessment.md`

---

### 📌 concept-risk-score.md
- **제목**: 📊 핵심 개념 — Risk Score 모델
- **주요 내용**
  1. Risk Score란 무엇인가 (가중 합산 기반 공장 위험도 수치)
  2. 8개 입력 지표 & 가중치 표
     - temperature (15%), humidity (10%), node_status (20%), pod_health (15%)
     - data_freshness (15%), ai_event_rate (10%), storage_pressure (10%), network_reachability (5%)
  3. 판정 기준 (안전 / 주의 / 위험)
  4. 공장 프로파일별 설정 차이 (factory-a vs factory-b/c 더미 설정)
  5. risk_enabled / display 분리 개념
- **참조 파일**
  - `configs/runtime/runtime-config.yaml`
  - `docs/planning/10_portfolio_idea_assessment.md`

---

### 📌 architecture-system.md
- **제목**: 🏗️ 시스템 아키텍처
- **주요 내용**
  1. 현재 구조 다이어그램 (factory-a K3s 3노드 + Hub EKS)
  2. 목표 구조 다이어그램 (멀티 팩토리 Hub-Spoke 전체)
  3. Hub vs Spoke 역할 분리
  4. Hub 네임스페이스 구성 (argocd / observability / risk / ops-support)
  5. Spoke 네임스페이스 구성 (argocd / longhorn-system / monitoring / ai-apps)
- **참조 파일**
  - `docs/architecture/00_current_architecture.md`
  - `docs/architecture/01_target_architecture.md`
  - `README.md`

---

### 📌 architecture-control-data-plane.md
- **제목**: 🔀 제어 플레인 & 데이터 플레인
- **주요 내용**
  1. 왜 두 플레인을 분리했는가
  2. 제어 플레인 흐름: GitHub Push → Actions → ECR → ArgoCD → Spoke rollout
  3. 데이터 플레인 흐름: 센서 → Edge Agent → IoT Core → latest status / S3 raw → Risk → Dashboard
  4. 인프라 책임 경계 표 (Terraform / Ansible / GitHub Actions / ArgoCD 역할)
- **참조 파일**
  - `docs/architecture/01_target_architecture.md`
  - `docs/planning/11_delivery_ownership_flow.md`

---

### 📌 architecture-hardware.md
- **제목**: 📍 하드웨어 배치 & 인프라 구성
- **주요 내용**
  1. factory-a 물리 노드 구성 표 (master/worker1/worker2 역할, IP)
  2. worker2 preferred affinity & worker1 failover standby 정책
  3. Hub AWS 구성 (Region: ap-south-1, EKS AEGIS-EKS, t3.medium×2, AZ)
  4. factory-b (Mac mini UTM) / factory-c (Windows VirtualBox) VM 스펙
  5. 관리 UI 주소 정리 (ArgoCD / Longhorn / Grafana)
- **참조 파일**
  - `docs/architecture/00_current_architecture.md`
  - `configs/runtime/runtime-config.yaml` (factory 프로파일)
  - `docs/ops/18_factory_b_mac_utm_k3s.md`
  - `docs/ops/19_factory_c_windows_virtualbox_k3s.md`

---

### 📌 architecture-data-lifecycle.md
- **제목**: 💾 데이터 생명주기
- **주요 내용**
  1. 로컬 Hot 저장 (InfluxDB 1일 retention, Longhorn PVC)
  2. AI 스냅샷 정책 (24시간 cleanup sidecar + 매일 03:00 KST master OS cron 기준 정리)
  3. 클라우드 S3 계층 (raw → processed → latest prefix)
  4. IoT topic 구조 (`aegis/{factory_id}/{source_type}`)
  5. InfluxDB measurement 구조 (environment_data / ai_detection / acoustic_detection)
- **참조 파일**
  - `docs/architecture/00_current_architecture.md`
  - `docs/ops/08_data_retention.md`
  - `docs/specs/monitoring_dashboard/03_data_model.md`
  - `configs/runtime/runtime-config.yaml`

---

### 📌 architecture-dashboard-vpc.md
- **제목**: 🛡️ Dashboard VPC 설계
- **주요 내용**
  1. 핵심 결정: Data / Dashboard VPC와 Control / Management VPC의 네트워크 직접 연결 금지
  2. 보안 요구와 설계 대응 표
  3. 목표 접근 구조: Route53 → ALB → WAF → Auth → Dashboard API
  4. 명시적 금지 경로 목록
  5. Dashboard API IAM role 최소 권한 원칙
- **참조 파일**
  - `docs/planning/07_dashboard_vpc_extension_plan.md`
  - `docs/architecture/01_target_architecture.md`

---

### 📌 tech-stack.md
- **제목**: 🧱 기술 스택
- **주요 내용**
  1. 레이어별 기술 표 (엣지 / 클라우드 / 네트워크 / 인프라 자동화 / 관측)
  2. 각 기술의 선택 이유 한 줄 요약
  3. 현재 구축 완료 / 후속 예정 구분
- **참조 파일**
  - `docs/planning/05_decision_rationale.md`
  - `docs/planning/00_project_overview.md`

---

### 📌 component-edge-agent.md
- **제목**: ⚙️ 컴포넌트 — Edge Agent
- **주요 내용**
  1. 역할: 로컬 데이터·상태를 표준 스키마로 변환 후 IoT Core 송신
  2. 입력: InfluxDB query (센서/AI 결과) + Kubernetes API (노드/워크로드 상태)
  3. 출력: MQTT publish → IoT Core → S3 raw
  4. real mode (factory-a) vs dummy mode (factory-b/c) 구분
  5. 송신 topic 구조 및 payload 개요
  6. 기존 워크로드와의 관계 (대체가 아닌 추가 컴포넌트)
- **참조 파일**
  - `apps/edge-agent/README.md`
  - `docs/planning/06_edge_agent_deployment_plan.md`
  - `docs/architecture/01_target_architecture.md`

---

### 📌 component-risk-normalizer.md
- **제목**: ⚙️ 컴포넌트 — Risk Normalizer
- **주요 내용**
  1. 역할: S3 raw 데이터를 Risk Score Engine 입력 포맷으로 정규화
  2. 입력/출력 데이터 경로 (S3 raw → 정규화 → Risk Engine)
  3. source_type별 정규화 기준
  4. Hub 네임스페이스 위치 (`risk`)
- **참조 파일**
  - `apps/risk-normalizer/README.md`
  - `docs/architecture/01_target_architecture.md`

---

### 📌 component-risk-score-engine.md
- **제목**: ⚙️ 컴포넌트 — Risk Score Engine
- **주요 내용**
  1. 역할: 공장별 Risk Score 계산 및 latest status store 갱신
  2. 입력: 정규화된 페이로드
  3. 출력: S3 processed, latest status store 또는 S3 latest
  4. 가중치 적용 방식 개요 (`runtime-config.yaml` 참조)
  5. AMP/Grafana용 Prometheus metric 노출 계획
- **참조 파일**
  - `apps/risk-score-engine/README.md`
  - `configs/runtime/runtime-config.yaml`

---

### 📌 component-pipeline-status-aggregator.md
- **제목**: ⚙️ 컴포넌트 — Pipeline Status Aggregator
- **주요 내용**
  1. 역할: IoT/S3 수신 상태를 집계해 pipeline_status 계산
  2. 왜 별도 컴포넌트가 필요한가 (데이터 미수신과 이상 데이터 구분)
  3. pipeline_status 항목 (heartbeat miss, S3 적재 지연 등)
  4. Hub 네임스페이스 위치 (`ops-support`)
- **참조 파일**
  - `apps/pipeline-status-aggregator/README.md`
  - `docs/product/01_user_flow.md`

---

### 📌 dashboard-user-flow.md
- **제목**: 📺 관제 화면 — 사용자 플로우
- **주요 내용**
  1. 주요 사용자 (본사 관제 담당자)
  2. MVP 기본 흐름 (6단계: 진입 → 스캔 → 식별 → 원인 → 로그 → 대응)
  3. 원인 축 분리 (센서/AI 축 vs 시스템 축)
  4. 우선 대응 대상 식별 기준 (위험 > 상승 중 > 이상 시스템 수)
  5. 예외 흐름 (데이터 미수신, 배포 실패, 센서 null 처리)
- **참조 파일**
  - `docs/product/01_user_flow.md`

---

### 📌 dashboard-screen-design.md
- **제목**: 📺 관제 화면 — 화면 구성 계획
- **주요 내용**
  1. 현재 factory-a Grafana 화면 구성 (환경 센서 / AI 결과 / 노드 상태 영역)
  2. MVP 목표 화면 구성 (공장별 위험 카드 / 센서 현황 / 이상 시스템 목록 / 로그)
  3. AI 상태 해석 매핑 표 (0.0~0.2: 안전 / 0.3~0.7: 주의 / 0.8~1.0: 위험)
  4. 현재 화면과 목표 화면의 차이 (단일 공장 → 멀티 공장 관제)
- **참조 파일**
  - `docs/specs/monitoring_dashboard/00_requirements.md`
  - `docs/specs/monitoring_dashboard/01_screen_plan.md`

---

### 📌 dashboard-data-model.md
- **제목**: 📺 관제 화면 — 데이터 모델
- **주요 내용**
  1. 현재 factory-a 모델: InfluxDB measurement/field 정의 표
  2. 후속 Hub 모델: FactorySummary / SensorObservation / DeviceStatus / PipelineStatus / RiskState / RecentLog
  3. Grafana query 패턴 예시
  4. 후속 Dashboard API 후보 엔드포인트 (`/api/factories/summary` 등)
  5. 목표 반영 지연 기준 (일반 상태: 10~35초, 장애 판정: 40~60초)
- **참조 파일**
  - `docs/specs/monitoring_dashboard/03_data_model.md`
  - `docs/specs/monitoring_dashboard/02_api_spec.md`

---

### 📌 adr-k3s-vs-greengrass.md
- **제목**: 🏛️ ADR — K3s + Edge Agent vs AWS Greengrass
- **주요 내용**
  1. 결정 요약
  2. 대안 (Greengrass Core + Component)
  3. 트레이드오프 비교 표 (7개 기준)
  4. 선택 이유 (K3s 기준선 연속성, ArgoCD 정합성, failover 설계 재사용)
  5. Greengrass가 더 나은 상황 (오프라인 버퍼링 기본 제공 등)
- **참조 파일**
  - `docs/planning/05_decision_rationale.md`

---

### 📌 adr-foundation-hub-split.md
- **제목**: 🏛️ ADR — Foundation / Hub Terraform 분리
- **주요 내용**
  1. 결정 요약
  2. 분리 이유 (EKS destroy가 S3/AMP/IoT 데이터를 날리지 않아야 함)
  3. Foundation 포함 리소스 (S3, AMP, IoT Rule)
  4. Hub 포함 리소스 (VPC, EKS, IRSA, Route53/ACM)
  5. remote_state 참조 패턴
- **참조 파일**
  - `docs/planning/09_m1_eks_vpc_decision_record.md`
  - `infra/` 구조

---

### 📌 adr-iot-core.md
- **제목**: 🏛️ ADR — AWS IoT Core 수집 채택
- **주요 내용**
  1. 결정 요약 (K3s Edge Agent → MQTT → IoT Core → S3)
  2. 대안 (직접 S3 업로드, Kinesis, API Gateway)
  3. 선택 이유 (인증서 기반 보안, IoT Rule → S3 라우팅, 엣지 표준)
  4. topic 구조 설계 (`aegis/{factory_id}/{source_type}`)
- **참조 파일**
  - `docs/planning/05_decision_rationale.md`
  - `docs/architecture/01_target_architecture.md`

---

### 📌 adr-dashboard-vpc.md
- **제목**: 🏛️ ADR — Dashboard VPC 독립 설계
- **주요 내용**
  1. 결정 요약 (Data / Dashboard VPC와 Control / Management VPC의 네트워크 비연결)
  2. 대안 (VPC Peering, Transit Gateway)
  3. 선택 이유 (침해 범위 축소, lateral movement 방지, 최소 권한)
  4. 데이터 계약 방식 (S3 processed/latest + latest status store read-only IAM)
- **참조 파일**
  - `docs/planning/07_dashboard_vpc_extension_plan.md`

---

### 📌 scenario-normal-operation.md
- **제목**: 🟢 운영 시나리오 — 평시 운영
- **주요 내용**
  1. factory-a 정상 상태 구성 (센서 수집 → InfluxDB → Grafana)
  2. GitOps 배포 흐름 (GitHub repo → ArgoCD sync → K3s)
  3. Hub 관측 흐름 (Prometheus Agent → AMP → Grafana AMP datasource)
  4. 데이터 보존 정책 (InfluxDB 1일 retention, AI 스냅샷 24시간)
- **참조 파일**
  - `docs/demo/01_demo_scenario.md`
  - `docs/architecture/00_current_architecture.md`

---

### 📌 scenario-anomaly-detection.md
- **제목**: 🟠 운영 시나리오 — 이상 감지 & 위험도 상승
- **주요 내용**
  1. 이상 감지 트리거 종류 (센서 임계값 초과, AI 이벤트 급증, 데이터 freshness 저하)
  2. Risk Score 상승 흐름 (Edge Agent → IoT Core → latest status / S3 raw → Risk Engine → latest store)
  3. 관제 화면 반영 시간 기준 (10~35초)
  4. 원인 축 분리 (센서/AI 이상 vs 시스템/파이프라인 이상)
- **참조 파일**
  - `docs/product/01_user_flow.md`
  - `docs/specs/monitoring_dashboard/02_api_spec.md`

---

### 📌 scenario-failover-recovery.md
- **제목**: 🔴 운영 시나리오 — Failover & 자동 복구
- **주요 내용**
  1. 장애 유형 (LAN 제거, k3s-agent 중지, 전원 제거)
  2. Failover 흐름 (worker2 NotReady → worker1 자동 승계)
  3. 조건부 Failback 원칙 (worker2 Ready 확인 후 순차 삭제)
  4. 핵심 수치 (전원 제거 → worker1 Running: 약 74초, Failback 데이터 공백: 약 2초)
  5. Longhorn Multi-Attach 방지 설계
- **참조 파일**
  - `docs/ops/09_failover_failback_test_results.md`
  - `docs/ops/10_edge_workload_placement.md`
  - `docs/demo/01_demo_scenario.md`

---

### 📌 roadmap.md
- **제목**: 🚀 roadmap
- **주요 내용**
  1. 전체 마일스톤 표 (M0~M7, 각 단계 목표)
  2. 각 단계 완료 판정 기준 (수치 없이 조건 기준)
  3. MVP 완료 조건
- **참조 파일**
  - `docs/planning/02_implementation_plan.md`
  - `docs/planning/03_evaluation_plan.md`
  - `docs/product/00_mvp_scope.md`

---

## 4. 작성 가이드

### 이모지 사용 기준

| 용도 | 이모지 예시 |
|---|---|
| 섹션 H2/H3 헤더 | `## 🎯 목적`, `## 🏗️ 구조` |
| 상태 표시 | ✅ 완료, 🔄 진행 중, ⏳ 대기 |
| 주의/경고 | ⚠️ 주의, 🚫 금지 |
| 흐름 연결 | → (이모지 아닌 화살표 선호) |
| 과도한 사용 | ❌ 금지 (문장 중간 삽입 지양) |

### 마크다운 스타일

- 표는 반드시 헤더 행 포함
- 코드블록은 언어 지정 (`yaml`, `text`, `bash` 등)
- 흐름도는 코드블록 text로 표현 (Mermaid 미지원 시 대비)
- 페이지 최상단: `제목 + 한 줄 설명`
- 페이지 최하단: `> 관련 문서` 링크 섹션

### 어조

- "~한다" 형태의 설명체
- "현재 구현 중", "아직 완료되지 않음" 같은 진행 상황 표현 ❌
- "설계했다", "채택했다", "목표로 한다" 형태 ✅

---

## 5. 작성 순서 (권장)

```
1단계 (뼈대)
  [x] Home.md
  [x] _Sidebar.md

2단계 (개요 & 개념)
  [x] project-overview.md
  [x] concept-risk-monitoring.md
  [x] concept-risk-score.md

3단계 (아키텍처)
  [x] architecture-system.md
  [x] architecture-control-data-plane.md
  [x] architecture-hardware.md
  [x] architecture-data-lifecycle.md
  [x] architecture-dashboard-vpc.md

4단계 (기술 & 컴포넌트)
  [x] tech-stack.md
  [x] component-edge-agent.md
  [x] component-risk-normalizer.md
  [x] component-risk-score-engine.md
  [x] component-pipeline-status-aggregator.md

5단계 (관제 화면)
  [x] dashboard-user-flow.md
  [x] dashboard-screen-design.md
  [x] dashboard-data-model.md

6단계 (ADR)
  [x] adr-k3s-vs-greengrass.md
  [x] adr-foundation-hub-split.md
  [x] adr-iot-core.md
  [x] adr-dashboard-vpc.md

7단계 (시나리오 & roadmap)
  [x] scenario-normal-operation.md
  [x] scenario-anomaly-detection.md
  [x] scenario-failover-recovery.md
  [x] roadmap.md
```

---

## 6. GitHub Wiki Push 방법

```bash
# wiki/ 폴더를 GitHub Wiki repo로 push
cd /home/vicbear/Aegis/wiki
git init
git add .
git commit -m "init: Aegis-Pi Wiki 초기 구성"
git remote add origin https://github.com/<org>/<repo>.wiki.git
git push -u origin master
```

> GitHub Wiki repo URL은 일반 repo URL 뒤에 `.wiki.git`을 붙인 형태다.
> 예: `https://github.com/aegis-pi/Aegis-pi.wiki.git`
