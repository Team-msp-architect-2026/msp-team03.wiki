# 🧠 핵심 개념 — 위험 관제 구조

> 물리 공장의 위험 상태를 디지털 지표로 복제해 중앙에서 비교·관제하는 Aegis-Pi의 핵심 개념을 정리한다.

---

## 🏭 위험 관제란

Aegis-Pi의 핵심은 **물리 공장의 현재 위험 상태를 디지털 지표(Risk Score)로 실시간 복제하고,  
여러 공장을 하나의 관제 화면에서 비교**할 수 있게 만드는 것이다.

```
물리 공장 (factory-a)          디지털 복제
──────────────────────         ─────────────────────────────
센서 온도 38°C          →      temperature score: 높음
worker2 노드 다운       →      node_status score: 위험
AI 이상 이벤트 급증     →      ai_event_rate score: 주의
데이터 수집 지연 발생   →      data_freshness score: 경고
                        →      ▶ 공장 종합 Risk Score: 위험
```

단순히 "센서 값을 보여주는" 모니터링 대시보드와 달리,  
Aegis-Pi는 **장애·이상·공백을 위험도로 추상화**해 비전문가도 즉각 상황을 판단할 수 있게 한다.

---

## 📌 Safe-Edge에서 Aegis-Pi로 — 확장 배경

### Safe-Edge (이전)

```
단일 공장 (factory-a)
    │
    ├── Raspberry Pi K3s 3-node
    ├── InfluxDB (센서 / AI 결과 저장)
    ├── Grafana (현장 대시보드)
    └── 폐쇄망 운영
```

Safe-Edge는 단일 공장의 현장 운영을 위한 시스템이었다.  
Grafana 대시보드로 센서와 AI 결과를 확인하고, 노드 장애 시 Failover하는 구조는 검증됐다.

그러나 **"이 공장이 지금 얼마나 위험한가?"** 를 숫자로 표현하거나,  
**"세 공장 중 어디가 가장 위험한가?"** 를 한 화면에서 볼 방법이 없었다.

### Aegis-Pi (현재 → 목표)

```
factory-a (운영형)   factory-b (테스트베드)   factory-c (테스트베드)
      │                     │                        │
      └─────────────────────┼────────────────────────┘
                            │ Tailscale Mesh VPN
               2번 VPC: Control / Management VPC
                     AWS EKS Hub / ArgoCD
                            │
                            └── 데이터는 IoT Core/S3로 분리
                                   ↓
               1번 VPC: Data / Dashboard VPC
                    Risk Engine / Dashboard
                            │
                   공장별 위험 상태 카드
                   (안전 / 주의 / 위험)
```

Aegis-Pi는 Safe-Edge의 자산(K3s, ArgoCD, Longhorn, Grafana)을 유지하면서  
Hub-Spoke 구조로 확장해 **멀티 공장 위험도 비교 관제**를 목표로 한다.

---

## 🏭 운영형 Spoke vs 테스트베드형 Spoke

Aegis-Pi는 공장 유형을 두 가지로 구분해 설계한다.

| 구분 | 대상 | 입력 방식 | 목적 |
|---|---|---|---|
| **운영형 (Production)** | factory-a | 실제 센서 · AI · 음성 수집 | 실제 현장 운영 기준선 |
| **테스트베드 (Testbed)** | factory-b, factory-c | Dummy 시나리오 시뮬레이션 | 멀티 팩토리 플로우 검증 |

테스트베드형 Spoke는 실제 하드웨어 없이도 **다양한 위험 시나리오를 시뮬레이션**할 수 있어,  
Risk Score 계산 로직과 관제 화면을 검증하는 데 활용한다.

---

## 🆚 단순 모니터링과의 차이

| 항목 | 일반 모니터링 대시보드 | Aegis-Pi 위험 관제 |
|---|---|---|
| **표현 단위** | 센서 원시값 (38°C, 72%) | 위험도 수치 (0~100) + 상태 레이블 |
| **판단 주체** | 운영자가 직접 해석 | 시스템이 위험 수준을 계산 |
| **비교 범위** | 단일 공장 | 여러 공장 간 상대 비교 |
| **이상 원인** | 센서 패널에서 직접 찾아야 함 | 원인 지표(node / sensor / pipeline)로 구분 제공 |
| **데이터 공백** | 그래프 빈 구간으로만 표시 | `data_freshness` 지표로 위험도에 반영 |
| **시스템 장애** | 별도 알람 설정 필요 | `node_status`, `pipeline_heartbeat`가 Score에 직접 반영 |

---

## 🔗 Risk Score와의 관계

Aegis-Pi 위험 관제의 핵심은 **Risk Score**다.  
각 공장에서 수집된 센서값, 시스템 상태, 데이터 파이프라인 건강도를 8개 지표로 정규화하고,  
가중치를 적용해 0~100 범위의 단일 위험 수치로 표현한다.

자세한 계산 방식은 **[📊 Risk Score 모델](concept-risk-score)** 에서 확인할 수 있다.

---

> **관련 문서**
> - [📊 Risk Score 모델](concept-risk-score)
> - [🖥️ 시스템 아키텍처](architecture-system)
> - [👤 사용자 플로우](dashboard-user-flow)
