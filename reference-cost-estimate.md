# 비용 기준서 (AWS 월 추정 비용)

기준일: 2026-06-14<br>
상태: 구현 기준 비용 산정 (온디맨드, ap-south-1)<br>
근거: `docs/ops/15_aws_cost_baseline.md`, `docs/ops/25_daily_factory_report_cost.md`

이 문서는 Aegis-Pi를 구성하는 AWS 리소스의 월 추정 비용을 산출물(비용 기준서)로 정리한다.
모든 수치는 세금·크레딧·Free Tier·Savings Plans·환율을 반영하지 않은 **온디맨드 기준**이며,
기본 운영 리전은 `ap-south-1`(CloudFront/ACM은 us-east-1 예외)이다. 실제 청구액은 리전 가격과
Free Tier 적용 여부에 따라 달라질 수 있다.

## 비용 구조 요약

Aegis-Pi는 독립 생명주기를 갖는 세 비용 계층으로 나뉜다. 이 프로젝트는 상시 가동이 아니라
**작업 시에만 스택을 build하고 사용 후 destroy하는 데모 운영 패턴**을 기준으로 하며, 이것이 실비를
좌우하는 가장 큰 변수다.

| 계층 | 상시 가동 시 | 데모 운영 시 | 비고 |
| --- | ---: | ---: | --- |
| Control / Management VPC (Hub) | ~$188 / 월 | 가동 시간 비례 | EKS·EC2·NAT 중심 고정비용 |
| Data / Dashboard VPC | ~$178 / 월 | ~$8 / 월 (16h) | ECS·NAT·ALB·RDS·Redis 중심 |
| Reporting (on-demand) | — | ~$11 ~ 16 / 월 | 필요 시 배포·검증 후 destroy |

두 VPC는 별도 스택이므로 동시에 상시 가동하면 비용이 합산된다. 실제 운영은 필요한 계층만 켜고
검증 후 내리는 방식으로 대부분의 고정비용을 회피한다.

---

## 1. Control / Management VPC (Hub)

기본 target 상태(Admin UI ALB 없음, AMP 없음, NAT Gateway 1개, EKS Container Insights disabled)
기준 상시 가동(730h) 고정비용이다.

| 비용 항목 | 수량 | 시간당 | 월(730h) |
| --- | ---: | ---: | ---: |
| EKS standard cluster | 1 | $0.1000 | $73.0 |
| EC2 `t3.medium` | 2 | $0.0896 | $65.4 |
| NAT Gateway (hourly) | 1 | $0.0560 | $40.9 |
| NAT Elastic IP | 1 | $0.0050 | $3.65 |
| EBS gp3 (40 GiB) | 40 GiB | $0.0050 | $3.65 |
| KMS customer managed key | 1 | $0.0014 | $1.0 |
| Route53 public hosted zone | 1 | $0.0007 | $0.5 |
| **고정 합계 (ALB 없음)** | | **$0.2577** | **~$188.1** |

비용 비중은 EKS control plane ~39%, EC2 ~35%, NAT Gateway ~22%로 세 항목이 전체의 약 96%다.

### 추가/선택 비용

| 옵션 | 추가 비용 | 비고 |
| --- | ---: | --- |
| Admin UI Ingress(Public ALB) 활성화 | +$0.0419 / 시간 (~$30.5 / 월) | 기본은 비활성, Tailscale로 접근 |
| CloudWatch Container Insights(EKS observability) | +$65~75 / 월 | 기본 OFF. 2-node 현재 규모 기준 |

CloudInfra Fast/Slow collector는 Container Insights를 켜지 않고 EKS/ECS 상태를 DynamoDB/S3 read
model로 요약 저장하는 비용 절감 경로다. 비용 동인은 CloudWatch `GetMetricData`(사용률 metric
개수 × 수집 주기)이며, **상시 가동 기준 ~$11~17/월**(Container Insights 전체 상시 ON은 ~$65~75/월).
데모 build/destroy 패턴에서는 stack 가동 시간만 과금되어 ~$1~3 수준으로 떨어진다. 수집 원칙과
비용 레버는 [Cloud Infra Collector](component-cloud-infra-collector)를 참조한다.

### 사용 시간 패턴별 (Hub 기본)

| 사용 패턴 | 월 가동 시간 | 기본 비용 | Observability 포함 |
| --- | ---: | ---: | ---: |
| 하루 4시간 × 20일 | 80시간 | ~$20.6 | ~$28~29 |
| 하루 8시간 × 20일 | 160시간 | ~$41.2 | ~$55~57 |
| 하루 8시간 × 30일 | 240시간 | ~$61.8 | ~$83~87 |
| 상시 운영 | 730시간 | ~$188.1 | ~$253~263 |

---

## 2. Data / Dashboard VPC

상시 가동(730h) 고정비용이다. ECS backend는 1 vCPU / 2 GB task를 min 2개로 고정한 right-sizing
구성(ADR 0030) 기준이다.

| 비용 항목 | 사양 | 월(730h) |
| --- | --- | ---: |
| ECS Fargate backend | 1 vCPU / 2 GB × 2 task | $72.08 |
| NAT Gateway + Elastic IP | 단일 AZ | $44.53 |
| ALB + LCU + Public IPv4 | HTTPS | $29.57 |
| RDS PostgreSQL `db.t4g.micro` + gp3 20 GiB | Single-AZ | $17.95 |
| ElastiCache Redis `cache.t4g.micro` | 단일 노드 | $11.68 |
| Secrets Manager | 4 secret | $1.60 |
| Route53 hosted zone | Dashboard 도메인 | $0.50 |
| CloudWatch alarms | 4 (대부분 Free Tier) | ~$0.40 |
| ECR backend image storage | ~0.5 GB | ~$0.05 |
| **고정 합계 (상시 가동)** | | **~$178.35** |

> 참고: ECS right-sizing(ADR 0030) 적용 전 추정치는 상시 ~$125/월이었다. ECS task를 0.5 vCPU
> 단일에서 1 vCPU 2개 고정으로 올리면서 고정비용이 ~$178로 상향됐고, 대신 부하 상황의 CPU 포화·
> 5xx 응답 문제가 해소됐다.

### 데모 운영 패턴 (월 2회 × 8h = 16h/월)

| 운영 패턴 | 고정 | 사용량(factory-a) | 합계 |
| --- | ---: | ---: | ---: |
| 상시 가동 (24/7) | ~$178.35 / 월 | ~$1.9 / 월 | **~$180 / 월** |
| 데모 운영 (16h/월) | ~$7.73 / 월 | ~$1.9 / 월 | **~$8~10 / 월** |

데모 운영 패턴은 상시 가동 대비 90% 이상을 절감하는 핵심 수단이다. factory-b/c를 추가하면
IoT 메시지 수에 비례해 사용량(S3 PUT, DynamoDB write, Bedrock token)이 증가한다.

### 사용량 기반 비용 (factory-a 단독, 관제 트래픽 가정)

CloudFront, Lambda(data processor / notifier / collector), DynamoDB read/write/Streams, S3
request, Route53 query 등을 합산한 사용량은 월 **~$1.9** 수준이며 대부분 Free Tier 내에 든다.

---

## 3. Reporting (Daily Factory Report)

Reporting은 상시 리소스가 아니라 EventBridge → Step Functions → Lambda → Bedrock으로 구성된
on-demand 스택이다. 필요할 때 배포하고 검증 후 destroy한다.

| 실행 범위 | 비용 추정 |
| --- | ---: |
| factory 1개 보고서 1회 | $0.12 ~ $0.18 |
| factory 3개 일일 1일 | $0.36 ~ $0.54 |
| factory 3개 일일 30일 | **$10.8 ~ $16.2 / 월** |

주요 변수는 Bedrock token, Lambda billed duration, S3 `GetObject` request count다. 비용 통제를
위해 Bedrock에는 전체 raw가 아니라 요약 context(`report-context.json`)만 전달하고, context event
수와 byte를 상한으로 제한한다. 상세 실측 근거는 `docs/ops/25_daily_factory_report_cost.md`를 따른다.

---

## 4. Destroy 이후 잔여 비용

| 상태 | 잔여 비용 | 내용 |
| --- | ---: | --- |
| Hub + data-pipeline destroy (foundation 유지) | ~$0.07 / 월 | 사실상 ECR 이미지 스토리지뿐 |
| Data/Dashboard 일시 root destroy (permanent 유지) | ~$0.55 / 월 | Route53 zone $0.50 + ECR ~$0.05 |
| destroy-all (foundation 포함) | $0.00 / 시간 | active fixed-cost 리소스 0개 |

영구 리소스(S3, ECR, DynamoDB, Route53 zone, Cognito 등)는 Hub/Dashboard 생명주기와 분리돼
스택을 내려도 유지된다. 전체 비용 제거가 필요하면 `scripts/destroy/destroy-all.sh`로 IoT·Hub·
foundation을 모두 내린다. 삭제 예약된 KMS key는 대기 기간 동안 별도 storage charge가 없다.

---

## 5. 적용된 절감 수단

| 수단 | 효과 |
| --- | --- |
| 데모 운영 패턴 (build/destroy 사이클) | 상시 ~$125~188 → ~$8~10/월 (90%+ 절감) |
| NAT Gateway 단일 AZ (2 → 1) | NAT 고정비용 약 50% 절감 |
| RDS PostgreSQL Single-AZ | Multi-AZ 대비 인스턴스 1개만 사용 |
| Redis 단일 노드 | cluster mode 대비 ~30% 절감 |
| CloudInfra collector + Container Insights OFF | 관측 비용 월 ~$65~75(상시 ON) → 상시 ~$11~17, 데모 패턴 ~$1~3 |
| Reporting on-demand 배포 | 검증 시에만 비용 발생 |

후속 검토 후보로는 Fargate Spot(stateless task ~70% 절감), Bedrock 모델 다운그레이드, VPC
Interface Endpoint(NAT data processing 우회) 등이 있다. 이는 [로드맵](roadmap)의 비용 항목과
연계한다.

---

## 6. 갱신 규칙

다음 변경이 생기면 비용을 재산정한다.

- `infra/hub`, `infra/foundation`, `infra/data-dashboard*`에 리소스가 추가·삭제·크기 변경됨
- NAT Gateway 수, node/task/DB instance type, RDS storage, EKS support tier가 바뀜
- ALB/WAF/Cognito/CloudFront/Route53 같은 외부 접근 경로가 추가됨
- ECS task desired count, Fargate Spot, RDS Multi-AZ 활성화 여부가 바뀜
- Bedrock 모델 변경 또는 일간 보고서 빈도가 늘어남
- 관측 계층(CloudWatch Logs, Container Insights 등)의 수집·저장량 기준이 바뀜

가격 출처는 AWS 공식 pricing 문서(EKS, EC2, NAT Gateway, EBS, S3, KMS, ELB, Route53, ACM,
ECS Fargate, RDS, ElastiCache, Bedrock, Lambda, DynamoDB, CloudWatch)이며, 단가 확인 시점과
리전을 함께 기록한다.

## 공개 문서 기준

이 문서에는 계정 번호, 리소스 ARN/식별자, KMS key ID, 실제 도메인, 이미지 태그 같은 민감값을
싣지 않는다. 비용은 사양과 단가만으로 일반화해 설명한다.

## 관련 문서

* [현재 구현 상태](project-current-status)
* [로드맵](roadmap)
* [Daily Report 운영](operations-daily-report)
* [통합 Build/Destroy](operations-integrated-build-destroy)
* [인수 기준 및 산출물](srs-acceptance)
