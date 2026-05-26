# 🏛️ ADR — DynamoDB: data-pipeline → foundation 영구 리소스

> 결정일: 2026-05-21
> 상태: accepted
> 관련 범위: M4, infra/foundation, infra/data-pipeline

---

## 결정 요약

`AEGIS-DynamoDB-FactoryStatus` 테이블을 `infra/data-pipeline` Terraform에서 **`infra/foundation` 영구 리소스로 이관**한다.

```
변경 전: infra/data-pipeline/dynamodb.tf → resource "aws_dynamodb_table"
변경 후: infra/foundation/dynamodb.tf    → resource "aws_dynamodb_table"
         infra/data-pipeline/dynamodb.tf → data "aws_dynamodb_table" (조회만)
```

---

## 배경

초기에는 DynamoDB 테이블을 IoT Rule, Lambda와 함께 `infra/data-pipeline`에서 관리했다. `destroy-data-pipe.sh`를 실행하면 Lambda·IoT Rule과 함께 테이블도 삭제됐다.

---

## 결정 이유

| 이유 | 설명 |
|---|---|
| **상태 저장소** | DynamoDB는 IoT Rule·Lambda와 달리 LATEST/HISTORY 누적 데이터를 보관한다. data-pipeline destroy 시 48시간 이내 HISTORY 항목이 전부 삭제되면 디버깅 맥락을 잃는다 |
| **DynamoDB Streams 대비** | 향후 Streams 기반 Lambda Notifier를 추가할 때 테이블 ARN이 안정적으로 유지되어야 Streams event source mapping 설정이 단순해진다 |
| **비용** | DynamoDB PAY_PER_REQUEST 기준 대기 비용이 사실상 $0이므로 foundation에 유지해도 추가 비용 없음 |

---

## 대안

| 대안 | 보류 이유 |
|---|---|
| data-pipeline에 유지, destroy 시 백업 후 삭제 | 백업/복원 자동화 복잡도 증가. 백업 누락 위험 |
| S3로 latest 상태 관리 | 준실시간 단건 조회에 DynamoDB보다 지연이 크고, 부분 갱신 원자성이 없음 |

---

## ⚠️ Destroy 순서 제약

`data "aws_dynamodb_table"`은 `terraform destroy` 계획 단계에서도 테이블이 실제로 존재해야 한다. 따라서 **반드시 아래 순서를 지켜야 한다.**

```text
destroy-data-pipe.sh   먼저 실행  (data-pipeline 제거)
destroy-foundation.sh  나중 실행  (DynamoDB 포함 영구 리소스 제거)
```

역순으로 실행하면 `terraform destroy`가 data source lookup 실패로 중단된다.

### Build 순서

```text
build-foundation.sh   먼저 실행  (DynamoDB 생성 포함)
build-data-pipe.sh    나중 실행  (data source로 테이블 참조)
```

`build-all.sh`는 foundation → hub → data-pipe 순서로 실행하므로 자동으로 준수된다.

---

## 변경된 인프라 파일

| 파일 | 변경 내용 |
|---|---|
| `infra/foundation/dynamodb.tf` | resource 추가 |
| `infra/foundation/outputs.tf` | `dynamodb_table_name`, `dynamodb_table_arn` output 추가 |
| `infra/data-pipeline/dynamodb.tf` | resource → data source 전환 |
| `infra/data-pipeline/lambda.tf` | `data.aws_dynamodb_table.factory_status.*` 참조로 변경 |

---

> **관련 문서**
> - [Foundation / Hub 분리](adr-foundation-hub-split)
> - [⚙️ Lambda Data Processor](component-data-processor)
> - [💾 데이터 생명주기](architecture-data-lifecycle)
