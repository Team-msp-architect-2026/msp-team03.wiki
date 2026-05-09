# 🟠 이상 감지

> 센서, AI, 시스템, 파이프라인 이상이 Risk Score와 Dashboard에 반영되는 흐름을 정리한다.

---

## 이상 유형

| 유형 | 예시 | 주요 지표 |
|---|---|---|
| 센서 이상 | 온도/습도 임계값 초과 | `temperature`, `humidity` |
| AI 이상 | 화재/넘어짐/굽힘/이상 소음 감지 | `ai_event_rate` |
| 시스템 이상 | 노드 NotReady, Pod CrashLoop | `node_status`, `pod_health` |
| 파이프라인 이상 | heartbeat miss, S3 적재 지연 | `data_freshness`, `network_reachability` |

---

## 처리 흐름

```text
이상 입력 발생
  → Edge Agent 표준 payload 발행
  → IoT Core / S3 raw 적재
  → Normalizer가 source_type별 정규화
  → Risk Engine이 필드별 위험 기여도 계산
  → latest status 갱신
  → Dashboard 카드/이상 목록/최근 로그 반영
```

---

## 관제 판단

Dashboard는 단순히 값만 보여주지 않고, 원인 축을 나눠 보여준다.

| 화면 영역 | 판단 목적 |
|---|---|
| 공장별 위험 카드 | 어느 공장을 먼저 봐야 하는지 결정 |
| 센서 현황 | 현장 물리 이상 여부 확인 |
| 이상 시스템 목록 | 수집/클러스터 장애 여부 확인 |
| 최근 로그 | 이상 시작 시각과 상태 전환 파악 |

데이터가 없는 상태는 정상으로 해석하지 않는다. heartbeat miss나 freshness 이상은 pipeline_status로 별도 표시한다.

---

## 상태 전환 예시

```text
factory-a
  temperature warning
  + worker2 NotReady
  + heartbeat delay
  → Risk Score 상승
  → status: warning 또는 danger
```

`top_causes`에는 점수 상승에 가장 크게 기여한 필드를 우선 표시한다.

---

> **관련 문서**
> - [Risk Score 모델](concept-risk-score)
> - [Pipeline Status Aggregator](component-pipeline-status-aggregator)
> - [화면 구성](dashboard-screen-design)
