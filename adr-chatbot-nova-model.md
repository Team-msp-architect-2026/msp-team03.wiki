# ADR - AI 채팅 Bedrock 모델 평가: Claude 2-tier → Amazon Nova

| 메타데이터 | 값 |
| --- | --- |
| 상태 | accepted |
| 결정일 | 2026-06-11 |
| 영향 범위 | M6, `apps/dashboard-backend`(/chat), `infra/data-dashboard`(ECS env/IAM), Bedrock 사용 비용 |
| 데이터 경로 | DDB/S3/RDS/IoT 무변경 |
| 근거 | `docs/changes/0035-chatbot-nova-model-evaluation.md`, `apps/dashboard-backend/scripts/evaluate_bedrock_chat_models.py` |
| 검증 근거 | 2026-06-11 `ap-south-1` 라이브 Bedrock 호출 평가 |

---

## 결정

AI 채팅([AI 채팅 어시스턴트](component-chat-assistant))의 Bedrock 모델 기본값을 기존 Claude 2-tier에서 **Amazon Nova 조합**으로 전환한다. 채팅은 3개 LLM 단계(질문 해석 Resolve, 빠른 설명 fast, 정밀 설명 precise)로 나뉜다.

| 단계 | 기존 | 신규 기본값 | 이유 |
| --- | --- | --- | --- |
| Resolve | Claude Haiku 4.5 | Amazon Nova Micro | intent/공장/시간 추출 정확도 충분, 지연 더 낮음, 최저 비용 |
| Explain fast | Claude Haiku 4.5 | Amazon Nova Pro | Micro/Lite는 센서 정상범위를 근거 없이 단정한 샘플이 있어 Pro 채택 |
| Explain precise | Claude Sonnet 4.6 | Amazon Nova Pro | 확인/추정 분리·데이터 한계 표기가 가장 안정적 |

`/chat/query` 응답은 계속 tier label(`fast`/`precise`)만 노출하고 raw model id는 노출하지 않는다.

## 이유

- 멘토 요청: "Bedrock을 쓸 거면 Amazon Nova도 테스트하고, 성능 저하가 크지 않으면 더 저렴한 모델을 선택"한다.
- Nova Micro는 Resolve(tool-use) 단계에서 충분히 정확했고 기존 Haiku 4.5보다 지연도 낮았다.
- Nova Lite/Micro는 explain 단계에서 더 저렴하지만, **Evidence에 없는 센서 정상범위 판단을 생성하는** 샘플이 있어 기본값으로는 위험하다.
- Nova Pro는 Sonnet보다 저렴하면서 본 샘플에서 근거 기반 답변 품질이 유지됐다.

## 평가 방법

2026-06-11 `ap-south-1`에서 읽기 전용/라이브 호출로 평가했다. 평가 스크립트는 `apps/dashboard-backend/scripts/evaluate_bedrock_chat_models.py`이며, preset별로 resolve/explain을 라이브 호출해 비교했다.

평가에 사용한 ACTIVE inference profile: Nova Micro · Nova Lite · Nova Pro · Nova 2 Lite(global).

## 평가 결과

### preset 비교 (resolve 5문항 + explain 품질)

| 후보 (resolve/fast/precise) | Resolve | Explain 품질 | 판정 |
| --- | --- | --- | --- |
| baseline (Claude Haiku/Sonnet) | 5/5 | 근거 보존, precise 지연 ~8.5s | 기준선 |
| nova-low-cost (Micro/Lite/Pro) | 5/5 | Nova Lite가 `온도 정상 범위` 단정 | fast tier 불합격 |
| nova-aggressive (Micro/Micro/Lite) | 5/5 | Lite cause가 원인을 다소 강하게 단정 | 데모 후보, 운영 기본값 비채택 |
| nova-2-lite (global) | 5/5 | 정상범위/조치 권고를 생성하는 경향 | 비채택 |
| **nova-quality (Micro/Pro/Pro)** | 5/5 | 온도 수치만 보고·정상범위 단정 없음, 확인/추정/한계 분리 | **채택** |

채택안 `nova-quality` 라이브 지연: resolve 0.67~1.09s, fast explain ~1.66s, precise explain ~1.94s. precise는 AI 탐지·온도 상승을 **추정으로 분리**하고 작업자 로그 부재를 `missing`으로 명시했다.

### Quick start 추천 문항 4개 (Nova Micro resolve)

Dashboard `/chat` 화면의 추천 질문 4개에 대한 intent/시간 해석 결과(모두 기대값 일치):

| 문항 | 기대 intent | Nova Micro 결과 | 지연 |
| --- | --- | --- | ---: |
| 09:35쯤 화재 점수 급등 + 증빙 사진 요약 | `spike_check` | 일치 (`anchor_kst=09:35:00`) | 1.38s |
| 일일 보고서 주요 이벤트 요약 | `report` | 일치 (`anchor_kst=00:00`) | 0.90s |
| 오후 3시 안전 점수 급락 원인 | `cause_analysis` | 일치 (`anchor_kst=15:00:00`) | 0.83s |
| 오후 2시~4시 안전 점수·AI 탐지 추이 비교 | `history_trend` | 일치 (`interval` 14:00~16:00) | 0.95s |

기준선 Claude Haiku 4.5도 4문항을 모두 맞췄으나 지연은 1.55~2.43s로, 이 샘플에서는 Nova Micro가 더 낮았다.

## 비용 영향

월 720회 질의 기준.

| 조합 | 추정 비용 |
| --- | ---: |
| 기존 Claude (Haiku/Sonnet) | ~$4.3/월 |
| 신규 nova-quality (Micro/Pro/Pro) | ~$1.5/월 |

- 절감률 약 65%. Bedrock은 요청 기반 과금이라 상시 리소스 비용 변화는 없다.
- `apac.` profile 중심이라 기존 `global.` 대비 data residency 측면도 개선된다.

## 영향

- Backend: `config.py` Bedrock 기본 model id 변경, `services/bedrock.py` 시스템 프롬프트에 "센서 정상범위/조치 권고 무근거 생성 금지" 규칙 추가, 평가 스크립트 추가.
- Terraform: `variables.tf` Bedrock 기본값·Nova IAM allowlist, `ecs.tf` resolve/chat routing env 주입.
- 운영: 현재는 코드 기준만 변경된 상태다. 운영 반영 시 backend image push 후 배포 스크립트 + Terraform apply가 필요하다.

## 후속

- 운영 인증 사용자로 `/chat/query` 실제 데이터 20~30문항 golden set 추가 실행.
- Nova Pro 비용을 더 낮춰야 하는 환경이면 `nova-aggressive`를 재검토하되, 원인 분석 단정 표현을 수동 평가한다.

## 관련 문서

* [AI 채팅 어시스턴트](component-chat-assistant)
* [Bedrock 일간 보고서](adr-bedrock-report)
* [비용 기준서](reference-cost-estimate)
* [ADR 인덱스](adr-index)
