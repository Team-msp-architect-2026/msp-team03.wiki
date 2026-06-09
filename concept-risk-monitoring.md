# 🧠 핵심 개념 — 위험 관제 구조

> 물리 공장의 안전 상태를 디지털 지표로 복제해 중앙에서 비교·관제하는 Aegis-Pi의 핵심 개념을 정리한다.

---

## 🏭 위험 관제란

Aegis-Pi의 핵심은 **물리 공장의 현재 안전 상태를 Safety Score로 실시간 복제하고, 여러 공장을 하나의 관제 화면에서 비교**할 수 있게 만드는 것이다.

현재 데이터 계약의 필드명은 `risk.score`지만, 점수 의미는 **높을수록 안전**이다.

| 상태 | Score 범위 |
|---|---:|
| `safe` | 85~100 |
| `warning` | 50~84 |
| `danger` | 0~49 |

```text
물리 공장 상태                         디지털 복제
──────────────────────                 ─────────────────────────────
온도 38도 이상                  ->      temperature_critical gate
worker node 전체 NotReady       ->      nodes_all_not_ready gate
AI 이상 score 급증              ->      ai_score_critical gate
infra_state 수신 300초 초과      ->      pipeline_status_outage gate
                                       -> 공장 Safety Score: danger
```

단순히 센서 값을 보여주는 모니터링과 달리, Aegis-Pi는 **센서 이상, 인프라 장애, 데이터 단절을 하나의 상태 판정으로 추상화**한다. 관제 담당자는 각 공장의 현재 상태와 상위 원인(`top_causes`)을 동시에 확인할 수 있다.

---

## 📌 Safe-Edge에서 Aegis-Pi로

Safe-Edge는 단일 factory-a의 현장 운영을 위한 시스템이었다.

```text
factory-a
  ├── Raspberry Pi K3s
  ├── 현장 센서 / AI workload
  ├── InfluxDB / Grafana
  └── 폐쇄망 중심 운영
```

Aegis-Pi는 이 구조를 멀티 공장 관제로 확장한다.

```text
factory-a         factory-b          factory-c
운영형 spoke       테스트베드 spoke     테스트베드 spoke
    │                 │                  │
    └────────────── AWS IoT Core ────────┘
                      │
                 Data Processor
                      │
        DynamoDB LATEST / HISTORY#STATE
                      │
              GraphAggregator5m
                      │
              GRAPH#5M / processed_agg
                      │
                Dashboard API/Web
```

Hub/Spoke 제어 평면과 데이터/대시보드 평면은 역할을 분리한다. Dashboard는 제어 평면 API를 직접 호출하지 않고, Data Processor와 GraphAggregator가 만든 read model을 조회한다.

---

## 🏭 운영형 Spoke vs 테스트베드형 Spoke

| 구분 | 대상 | 입력 방식 | 목적 |
|---|---|---|---|
| 운영형 | `factory-a` | 실제 센서, 카메라, 마이크, K3s 상태 | 실제 현장 기준선 |
| 테스트베드 | `factory-b`, `factory-c` | dummy 시나리오와 VM/K3s 상태 | 멀티 팩토리 플로우와 위험 시나리오 검증 |

테스트베드형 Spoke는 실제 하드웨어 전체가 없어도 온도, AI score, 장치 unavailable, node/pod 이상, 데이터 단절 상황을 재현하는 데 사용한다.

---

## 🆚 단순 모니터링과의 차이

| 항목 | 일반 모니터링 | Aegis-Pi 위험 관제 |
|---|---|---|
| 표현 단위 | 센서 원시값, 로그, 개별 그래프 | Safety Score + 상태 + 원인 |
| 판단 주체 | 운영자가 직접 해석 | 시스템이 기준에 따라 계산 |
| 비교 범위 | 보통 단일 시스템 | factory-a/b/c 비교 |
| 데이터 공백 | 그래프 빈 구간 | `pipeline_status`, `data_freshness`, `pipeline_status_outage` |
| 장애 원인 | 여러 패널에서 탐색 | `top_causes`로 상위 원인 제공 |
| 그래프 이력 | 원시 시계열 중심 | `GRAPH#5M` 5분 집계 read model |

---

## 🔗 구성 요소 관계

```text
Data Processor
  ├── Risk Normalizer            # 내부 모듈
  ├── Risk Score Engine          # 내부 모듈
  └── Pipeline Status Aggregator # 내부 모듈

GraphAggregator5m                # 별도 Lambda
```

Data Processor는 현재 상태와 이벤트별 처리 결과를 만든다. GraphAggregator5m은 `HISTORY#STATE`를 읽어 완료된 직전 5분 bucket의 avg/min/max 그래프 데이터를 만든다.

---

> **관련 문서**
> - [📊 Safety Score 모델](concept-risk-score)
> - [⚙️ Data Processor](component-data-processor)
> - [⚙️ Graph Aggregator](component-graph-aggregator)
