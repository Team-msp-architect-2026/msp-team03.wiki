# 🚀 운영 — Data Dashboard

> Dashboard는 DNS, permanent, runtime 세 Terraform root로 분리한다. 일반적인 비용 절감 삭제는 runtime만 대상으로 한다.

## Root와 소유권

| Root | Backend key | 주요 리소스 | 일반 삭제 |
|---|---|---|---|
| `infra/data-dashboard-dns` | `data-dashboard-dns/terraform.tfstate` | Route53 hosted zone | 금지 |
| `infra/data-dashboard-permanent` | `data-dashboard-permanent/terraform.tfstate` | Cognito, ECR, web S3, CloudFront, report DDB, OIDC roles | 금지 |
| `infra/data-dashboard` | `data-dashboard/terraform.tfstate` | VPC, ALB, ECS, RDS, Redis, notifier, runtime secrets/API DNS | 허용 |

세 root 모두 `kjw-aegis-terraform-state` S3 backend와 lockfile을 사용한다. DNS와 permanent 주요 리소스에는 `prevent_destroy`가 설정돼 있다.

각 root에서 `terraform init`, `terraform state list`, refresh-only/normal plan으로 소유권과 예상 변경을 확인하기 전에는 apply/destroy하지 않는다.

## 최초 Build 순서

`build-all.sh --data-dashboard`는 runtime만 만든다. 최초 구축 또는 영구 계층 복구는 다음 순서를 지킨다.

```bash
terraform -chdir=infra/data-dashboard-dns init
terraform -chdir=infra/data-dashboard-dns plan
terraform -chdir=infra/data-dashboard-dns apply

# Registrar에서 출력된 NS를 위임하고 전파를 확인한다.

terraform -chdir=infra/data-dashboard-permanent init
terraform -chdir=infra/data-dashboard-permanent plan
terraform -chdir=infra/data-dashboard-permanent apply

scripts/build/build-data-dashboard.sh
```

이미 구축된 환경에서는 DNS/permanent plan이 `No changes`인지 확인하고 runtime script만 실행한다.

runtime build는 pending deletion 상태의 RDS/Redis secret 이름을 정리한 뒤 `fmt -check`, `validate`, saved plan, apply 순서로 실행한다.

## CI/CD

Backend workflow:

- `apps/dashboard-backend/**` 변경 시 test
- main push에서 OIDC role로 ECR 로그인
- `sha-<short-sha>`와 `latest` tag push
- 필요한 secret: `AWS_OIDC_DASHBOARD_ROLE_ARN`
- Terraform의 backend image tag를 새 immutable tag로 갱신하고 runtime apply해야 ECS가 rollout된다.

Web workflow:

- lint/test/build
- OIDC role로 S3 sync
- CloudFront `/*` invalidation
- 필요한 secret: `AWS_OIDC_DASHBOARD_WEB_ROLE_ARN`
- 필요한 variables: API/WS URL, Cognito authority/domain/client/redirect/logout, web bucket, CloudFront distribution ID

secret 값과 Cognito 사용자 식별자는 문서나 Terraform state에 기록하지 않는다.

## Health와 Ready

```bash
curl -fsS https://api.aegis-pi.cloud/healthz
curl -fsS https://api.aegis-pi.cloud/readyz
curl -fsSI https://dashboard.aegis-pi.cloud/
```

- `/healthz`: 프로세스 생존과 ALB health check
- `/readyz`: DynamoDB, Redis, RDS metadata 의존성 확인
- web: CloudFront/S3 SPA HTTP 200

`/healthz`만 성공하고 `/readyz`가 실패하면 ECS를 재시작하기 전에 RDS/Redis/DynamoDB와 security group, secret 주입을 확인한다.

## ECS/RDS/Redis 검증

```bash
ECS_CLUSTER="$(terraform -chdir=infra/data-dashboard output -raw ecs_cluster_name)"
ECS_SERVICE="$(terraform -chdir=infra/data-dashboard output -raw ecs_service_name)"

aws ecs describe-services \
  --cluster "${ECS_CLUSTER}" \
  --services "${ECS_SERVICE}" \
  --region ap-south-1

aws rds describe-db-instances \
  --db-instance-identifier kjw-aegis-data-pg \
  --region ap-south-1

aws elasticache describe-replication-groups \
  --replication-group-id kjw-aegis-data-redis \
  --region ap-south-1
```

정상 기준:

- ECS desired/running 일치, deployment rollout 완료
- ALB target healthy
- RDS `available`
- Redis replication group `available`
- `/readyz`의 `dynamodb`, `redis`, `rds_metadata`가 `ok`

## Runtime Destroy

```bash
scripts/destroy/destroy-data-dashboard.sh --yes
```

이 스크립트는 `infra/data-dashboard`에 대해 destroy plan을 저장하고 apply한다. `--yes` 없이는 거부한다. 현재 스크립트에는 plan-only 옵션이 없으므로 실행 전에 별도로 아래 plan을 검토하는 것이 필수다.

```bash
terraform -chdir=infra/data-dashboard init
terraform -chdir=infra/data-dashboard plan -destroy \
  -var="dashboard_domain_name=aegis-pi.cloud"
```

삭제 대상은 VPC/NAT/ALB/ECS/RDS/Redis/notifier/runtime secrets/API DNS다. RDS는 final snapshot을 만들며 runtime secret은 즉시 삭제될 수 있다.

보존 대상:

- Dashboard DNS hosted zone과 registrar NS 위임
- Cognito users/configuration
- backend ECR images
- web S3 objects와 CloudFront
- report DynamoDB
- Foundation S3/DynamoDB 및 data/report/image objects

`terraform destroy`를 permanent/DNS root에서 직접 실행하지 않는다. 해당 계층 삭제는 별도 데이터 이관, registrar 변경, state backup과 승인 절차가 필요한 영구 폐기 작업이다.

관련 문서: [통합 Build/Destroy](operations-integrated-build-destroy), [Dashboard 아키텍처](architecture-dashboard-vpc)
