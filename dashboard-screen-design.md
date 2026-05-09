# 📺 관제 화면 — 화면 구성 계획

> 현재 factory-a Grafana 화면과 MVP 목표 관제 화면의 구성을 정리한다.

---

## 🖥️ 현재 화면 — factory-a Grafana

현재 화면은 단일 공장(`factory-a`) 운영자를 위한 로컬 Grafana 관제 화면이다.

접근 주소: `http://10.10.10.202`

### 영역 구성

**영역 1 · 환경 센서**

```
[ 현장 온도 ]   [ 현장 습도 ]   [ 현장 기압 ]
  Time series     Time series     Time series
```

- BME280 센서 수집 데이터를 시계열로 표시한다.
- 장애 전후 데이터 공백을 시각적으로 확인하는 데 사용한다.

**영역 2 · AI 결과**

```
[ 화재 감지 ]   [ 넘어짐 감지 ]   [ 굽힘 감지 ]   [ 이상 소음 감지 ]
    Stat              Stat              Stat              Stat
```

- 최근 N개(기본 10개) 값의 평균으로 상태를 판정한다.
- 원본 0/1 값 대신 `안전 / 주의 / 위험 레이블`로 표시한다.

**영역 3 · 노드 상태**

```
[ Node Exporter Full — Dashboard ID 1860 ]
  master / worker1 / worker2
  CPU · Memory · Disk · Network
```

- 표준 Grafana 커뮤니티 대시보드(ID 1860)를 재사용한다.
- 장애 테스트 중 worker2 상태 변화를 확인한다.

---

## 🎯 MVP 목표 화면 — 멀티 팩토리 관제

MVP 목표 화면은 **본사 관제 담당자**가 여러 공장을 한 화면에서 비교하고 우선 대응 대상을 식별하는 구조다.

Dashboard VPC의 Route53/ALB/WAF/Auth를 통해 제공한다. Tailscale/VPN 없이 접근 가능하다.

### 영역 구성

**영역 1 · 공장별 위험 카드**

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  factory-a   │  │  factory-b   │  │  factory-c   │
│  🔴 위험     │  │  🟡 주의     │  │  🟢 안전     │
│  Score: 78   │  │  Score: 42   │  │  Score: 15   │
│  ↑ 상승 중   │  │  → 안정      │  │  → 안정      │
└──────────────┘  └──────────────┘  └──────────────┘
```

각 카드에서 확인하는 정보:
- 공장명과 현재 위험 상태 (안전/주의/위험)
- Risk Score 수치
- 최근 10분 추세 (상승/하락/안정)

**영역 2 · 센서 현황**

선택한 공장의 센서 필드별 현재 값과 상태를 표시한다.

```
온도    28.3°C   🟡 주의
습도    71.2%    🟡 주의
AI 이벤트율  6/hr   🟢 안전
스토리지   62%    🟢 안전
```

**영역 3 · 이상 시스템 목록**

```
[ 이상 시스템 ]
  worker2  NotReady  since 14:32
  edge-agent  heartbeat miss  since 14:33
```

- 시스템 축 이상 항목을 목록으로 표시한다.
- pipeline_status 이상도 이 영역에 함께 표시한다.

**영역 4 · 최근 로그**

```
[ 최근 이벤트 ]
  14:35  factory-a  위험 → 주의 전환
  14:33  factory-a  edge-agent heartbeat miss
  14:30  factory-b  배포 완료 (ArgoCD sync)
```

---

## 📊 AI 상태 해석 매핑

현재 factory-a Grafana와 후속 MVP 화면 모두 동일한 매핑을 사용한다.

| 값 범위 | 상태 |
|---|---|
| 0.0 ~ 0.2 | 🟢 안전 |
| 0.3 ~ 0.7 | 🟡 주의 |
| 0.8 ~ 1.0 | 🔴 위험 레이블 |

위험 레이블 상세:

| 필드 | 위험 레이블 |
|---|---|
| `fire_detected` | 화재 |
| `fallen_detected` | 넘어짐 |
| `bending_detected` | 굽힘 |
| `is_danger` | 이상 소음 |

---

## 🔄 현재 → 목표 화면 차이

| 항목 | 현재 (factory-a Grafana) | 목표 (MVP Dashboard) |
|---|---|---|
| 대상 사용자 | 현장 운영자 | 본사 관제 담당자 |
| 공장 수 | 단일 (factory-a) | 멀티 (factory-a/b/c) |
| 접근 방식 | 로컬 IP (Tailscale) | Route53/ALB/WAF/Auth |
| 데이터 소스 | InfluxDB + Prometheus 직접 쿼리 | latest status store (read-only) |
| 위험도 표현 | 없음 (센서값 직접 표시) | Risk Score 카드 |
| 시스템 상태 | Node Exporter 1860 | 이상 시스템 목록 |
| 파이프라인 상태 | 없음 | pipeline_status 통합 표시 |

---

> **관련 문서**
> - [📺 관제 화면 — 사용자 플로우](dashboard-user-flow)
> - [📺 관제 화면 — 데이터 모델](dashboard-data-model)
> - [🛡️ Dashboard VPC 설계](architecture-dashboard-vpc)
