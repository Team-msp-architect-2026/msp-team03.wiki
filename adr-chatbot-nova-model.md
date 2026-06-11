# ADR - AI 채팅 Bedrock 모델 평가: Claude 2-tier → Amazon Nova / 데모 품질 조합

| 메타데이터 | 값 |
| --- | --- |
| 상태 | accepted |
| 결정일 | 2026-06-11 (v0.2) |
| 영향 범위 | M6, `apps/dashboard-backend`(/chat), `infra/data-dashboard`(ECS env/IAM), Bedrock 사용 비용 |
| 데이터 경로 | DDB/S3/RDS/IoT 무변경 |
| 근거 | `docs/changes/0035-chatbot-nova-model-evaluation.md`, `apps/dashboard-backend/scripts/evaluate_bedrock_chat_models.py` |
| 검증 근거 | 2026-06-11 `ap-south-1` 라이브 Bedrock 호출 평가 |

---

## 결정

AI 채팅([AI 채팅 어시스턴트](component-chat-assistant))의 Bedrock 모델은 3개 LLM 단계 — 질문 해석(Resolve), 빠른 응답(fast), 정밀 분석(precise) — 로 분리한다.

- **Resolve = Amazon Nova Micro**: 질문에서 공장·시간 범위·의도를 구조화하는 용도라 비용·지연이 낮은 모델로 고정한다.
- **Fast/Precise = 운영 목적에 따라 조합을 선택한다.** 본 데모는 발표 중 잘못된 단정, 원인 분석 누락, 증빙 해석 오류를 줄이는 것이 비용 절감보다 중요하므로 **품질 최우선 조합**을 기준으로 한다.

| 단계 | 기존 | 데모 기준 | 이유 |
| --- | --- | --- | --- |
| Resolve | Claude Haiku 4.5 | Amazon Nova Micro | resolve 5/5 샘플 intent/공장/시간 일치, 지연 더 낮음, 최저 비용 |
| Explain fast | Claude Haiku 4.5 | Amazon Nova Pro | 일반 질의도 데모에서는 답변 안정성 우선. Nova Lite는 근거 없는 정상범위 단정 샘플이 있어 제외 |
| Explain precise | Claude Sonnet 4.6 | Claude Sonnet 4.6 | 원인 분석·보고서 요약·증빙 해석은 신뢰도가 최우선이라 기준선 고품질 모델 유지 |

`/chat/query` 응답은 계속 tier label(`fast`/`precise`)만 노출하고 raw model id는 노출하지 않는다.

## Fast/Precise tier 선택 정책

운영 목적에 따라 세 가지 조합 중 선택한다(Resolve는 항상 Nova Micro).

| 정책 | Fast | Precise | 선정 이유 |
| --- | --- | --- | --- |
| 비용 최적화 | Nova Lite | Nova Pro | 상태 조회·단순 추이는 저비용으로, 원인 분석·증빙 해석만 Nova Pro로 보강 |
| 균형형 운영 | Nova Pro | Nova Pro | 두 tier 모두 안정적 품질. 모델 차이 없이 라우팅·프롬프트·응답 정책으로 운용 |
| **품질 최우선(데모)** | Nova Pro | Claude Sonnet 4.6 | 일반 질의도 안정성 우선, 원인·보고서·증빙은 더 강한 추론 모델. 비용 최고 |

- 트래픽·비용 요구가 커지면 `Fast=Nova Lite, Precise=Nova Pro`로 낮춘다. 상태 조회·최근 추이·단순 요약은 저비용, 위험 원인 분석·이미지/보고서 설명은 Nova Pro가 담당해 품질 저하 범위를 제한한다.
- 사고 분석·보고서 자동화·대외 발표처럼 신뢰도가 최우선이면 `Fast=Nova Pro, Precise=Claude Sonnet` 조합을 유지한다.

## 이유

- 멘토 요청: "Bedrock을 쓸 거면 Amazon Nova도 테스트하고, 성능 저하가 크지 않으면 더 저렴한 모델을 선택"한다.
- Nova Micro는 Resolve(tool-use)에서 충분히 정확했고 기존 Haiku 4.5보다 지연도 낮았다.
- Nova Lite/Micro는 explain에서 더 저렴하지만 **Evidence에 없는 센서 정상범위 판단을 생성하는** 샘플이 있어 데모 기본값으로는 위험하다.
- Nova Pro는 Sonnet보다 저렴하면서 본 샘플에서 근거 기반 품질이 유지돼 fast tier에 적합하다.
- Fast와 Precise가 같은 모델이면 사용자에게 노출되는 tier 차이가 약해진다. 데모 기준에서는 fast=Nova Pro, precise=Claude Sonnet으로 분리해 "빠른 안정 응답"과 "정밀 고신뢰 분석"의 의미를 명확히 한다.

## 평가 방법

2026-06-11 `ap-south-1`에서 읽기 전용/라이브 호출로 평가했다. 평가 스크립트는 `apps/dashboard-backend/scripts/evaluate_bedrock_chat_models.py`이며, preset별로 resolve/explain을 라이브 호출해 비교했다.

평가에 사용한 ACTIVE inference profile: Nova Micro · Nova Lite · Nova Pro · Nova 2 Lite(global). Precise 데모안은 Claude Sonnet 4.6 inference profile을 사용한다.

## 평가 결과

### preset 비교 (resolve 5문항 + explain 품질)

| 후보 (resolve/fast/precise) | Resolve | Explain 품질 | 판정 |
| --- | --- | --- | --- |
| baseline (Claude Haiku/Sonnet) | 5/5 | 근거 보존, precise 지연 ~8.5s | 기준선 |
| nova-low-cost (Micro/Lite/Pro) | 5/5 | Nova Lite가 `온도 정상 범위` 단정 | fast tier 불합격 |
| nova-aggressive (Micro/Micro/Lite) | 5/5 | Lite cause가 원인을 다소 강하게 단정 | 비용 후보, 운영 기본값 비채택 |
| nova-2-lite (global) | 5/5 | 정상범위/조치 권고 생성 경향 | 비채택 |
| nova-quality (Micro/Pro/Pro) | 5/5 | 온도 수치만 보고·정상범위 단정 없음, 확인/추정/한계 분리 | 균형형 운영 후보 |
| **demo-quality (Micro/Pro/Sonnet)** | 5/5 기준선 유지 | Nova Pro로 일반 질의 안정성 확보, precise는 Sonnet 품질 유지 | **데모 채택** |

라이브 지연: resolve(Nova Micro) 0.67~1.09s, fast explain(Nova Pro) ~1.66s, precise explain(Nova Pro) ~1.94s. 기준선 precise(Claude Sonnet)는 품질이 우수하나 지연 ~8.5s로, 데모에서는 비용·지연보다 안정성을 우선해 precise tier 기준으로 유지한다. precise는 AI 탐지·온도 상승을 **추정으로 분리**하고 작업자 로그 부재를 `missing`으로 명시했다.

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

월 720회 질의 기준. 기존 Claude(Haiku/Sonnet) 조합은 약 `$4.3/월`이다.

| 조합 | Fast / Precise | 추정 비용 | 기존 대비 절감 |
| --- | --- | ---: | ---: |
| 비용 최적화 | Nova Lite / Nova Pro | ~$0.42/월 | ~90% |
| 균형형 운영 | Nova Pro / Nova Pro | ~$1.5/월 | ~65% |
| 품질 최우선(데모) | Nova Pro / Claude Sonnet | ~$2.5/월 | ~42% |

- 상시 리소스 비용 변화 없음. Bedrock은 요청 기반 과금이다.
- 비용 최적화·균형형은 `apac.` profile 중심이라 기존 `global.` 대비 data residency도 개선된다.
- 품질 최우선 데모안은 precise tier에서 `global.` Claude Sonnet을 사용하므로, data residency보다 응답 안정성을 우선하는 선택이다.

## 영향

- Backend: `config.py` Bedrock 기본 model id 변경, `services/bedrock.py` 시스템 프롬프트에 "센서 정상범위/조치 권고 무근거 생성 금지" 규칙 추가, 평가 스크립트 추가.
- Terraform: `variables.tf` Bedrock 기본값·Nova/Claude IAM allowlist, `ecs.tf` resolve/chat routing env 주입.
- 운영: 현재는 코드 기준만 변경된 상태다. 운영 반영 시 backend image push 후 배포 스크립트 + Terraform apply가 필요하다.

## 후속

- 운영 인증 사용자로 `/chat/query` 실제 데이터 20~30문항 golden set 추가 실행.
- 비용을 더 낮춰야 하는 운영 환경이면 `Fast=Nova Lite, Precise=Nova Pro`를 우선 재검토한다.
- 비용이 최우선이고 원인 분석 품질 저하를 감수할 수 있으면 `nova-aggressive`를 후보로 재검토하되, 원인 분석 단정 표현을 수동 평가한다.

## 관련 문서

* [AI 채팅 어시스턴트](component-chat-assistant)
* [Bedrock 일간 보고서](adr-bedrock-report)
* [비용 기준서](reference-cost-estimate)
* [ADR 인덱스](adr-index)
