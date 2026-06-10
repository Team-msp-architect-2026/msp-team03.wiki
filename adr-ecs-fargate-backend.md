# ADR - Dashboard Backend 런타임: ECS Fargate

| 메타데이터 | 값 |
| --- | --- |
| 상태 | accepted |
| 결정일 | 2026-05-18 |
| 현재 유효 여부 | 유효 |
| Superseded 관계 | ADR 0007의 Dashboard API(Lambda+API Gateway) 부분과 ADR 0011(NAT Gateway 제거)을 대체. Lambda data processor 부분은 유지 |
| 구현 근거 | `infra/data-dashboard`(ECS Cluster/Service/TaskDef, ALB, NAT), `apps/dashboard-backend` |
| 검증 근거 | ALB target healthy, `/healthz` 200, ECS task Running 안정 |

---

## 결정

Dashboard API를 Lambda + API Gateway가 아니라 **ECS Fargate 컨테이너(FastAPI)**로 운영한다.
IoT Rule trigger인 Lambda data processor는 종전 결정(ADR 0007)을 그대로 유지한다.

```text
[변경] Dashboard API  : Lambda + API Gateway → ECS Fargate (FastAPI)
[유지] Data processor : Lambda (IoT Rule trigger)
```

- 언어/런타임: Python + FastAPI + Uvicorn
- 배치: Data/Dashboard VPC Private App Subnet에 Fargate task, Public Subnet에 ALB(HTTPS/ACM)
- egress용 NAT Gateway 1개(단일 AZ)를 재도입 — ECR pull, Bedrock, Secrets Manager 접근용

## 이유

- **실시간 푸시**: WebSocket([adr-websocket-streams](adr-websocket-streams))은 연결 상태 유지가
  필요해 Lambda/API Gateway WebSocket보다 컨테이너가 자연스럽다.
- **다중 데이터소스 조합**: DynamoDB + S3 + RDS + Redis를 함께 조회하며 connection pool을
  재사용해야 한다. 특히 RDS는 Lambda에서 connection 폭주 위험이 있어 컨테이너가 유리하다.
- **비용 균형**: 상시 운영 시 부담이 크지만, build/destroy 데모 운영 패턴으로 실비를 낮춘다.

## 영향

- 신규 `infra/data-dashboard` 모듈(3-tier subnet, NAT×1, ALB, ECS Cluster/Service/TaskDef,
  ECR `dashboard-backend`, 보안그룹, IAM task role/execution role) 활성화.
- ADR 0011(NAT 제거)을 대체해 NAT Gateway 1개를 단일 AZ로 재도입.
- Frontend는 호출 대상이 ALB로 바뀌지만 API path·JWT Bearer는 호환되어 클라이언트 변경이 없고,
  WebSocket endpoint(`/ws/*`)가 추가된다.
- 합류 지점(워크스트림 A EKS Hub, IoT Rule) 영향 없음.

이후 ECS task는 right-sizing(1 vCPU / 2 GB, min 2 task)으로 조정됐다(ADR 0030).

## 관련 문서

* [Dashboard VPC 설계](architecture-dashboard-vpc)
* [Dashboard Backend](component-dashboard-backend)
* [API 명세](reference-api)
* [비용 기준서](reference-cost-estimate)
* [ADR 인덱스](adr-index)
