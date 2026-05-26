# 🐛 트러블슈팅 — AWS Hub

> Hub build/destroy 과정에서 발생한 AWS 관련 장애와 해결 방법을 정리한다.

---

## MFA helper / AWS STS 접근 실패

### 현상

Codex sandbox 환경에서 Hub build 실행 중 MFA token 파일 쓰기와 AWS STS 접근이 실패했다.

```text
/home/vicbear/.token_file: Read-only file system
aws: [ERROR]: Could not connect to the endpoint URL: "https://sts.ap-south-1.amazonaws.com/"
```

### 원인

기본 sandbox가 home 디렉터리 파일 쓰기와 외부 AWS API 네트워크 접근을 제한했다.

### 해결

Codex tooling에서는 AWS build 명령을 elevated execution으로 실행한다. 수동 운영 시에는 일반 로컬 shell에서 실행한다. AWS API, MFA token 파일, Terraform backend/state 접근이 필요한 명령은 sandbox 제약을 사전 점검한다.

---

## EKS CloudWatch Log Group 중복 생성 실패

### 현상

Hub Terraform apply 중 EKS CloudWatch Log Group이 이미 존재해 생성에 실패했다.

```text
Error: creating CloudWatch Logs Log Group (/aws/eks/AEGIS-EKS/cluster):
ResourceAlreadyExistsException: The specified log group already exists
```

### 원인

CloudWatch Log Group은 AWS에 이미 존재했으나 Terraform state entry가 tainted 상태여서 replacement 생성을 시도했다.

### 해결

AWS 리소스가 정상이고 state만 tainted라면 untaint한다.

```bash
terraform -chdir=infra/hub untaint 'module.eks.aws_cloudwatch_log_group.this[0]'
```

state에 없고 AWS에만 있으면 import한다.

```bash
terraform -chdir=infra/hub import \
  'module.eks.aws_cloudwatch_log_group.this[0]' \
  '/aws/eks/AEGIS-EKS/cluster'
```

### 재발 방지

Hub build preflight에서 tainted resource를 apply 전에 감지한다.

---

## EC2 Security Group read-after-write UnknownError

### 현상

Terraform apply 중 막 생성된 Security Group 조회가 실패했다.

```text
Error: reading Security Group (sg-...):
operation error EC2: DescribeSecurityGroups, StatusCode: 400, api error UnknownError
```

### 원인

AWS EC2 API의 read-after-write 시 일시적인 UnknownError.

### 해결

일시 오류이면 build를 재실행한다. 반복되면 AWS CLI로 직접 조회해 state와 비교한다.

```bash
aws ec2 describe-security-groups --group-ids sg-... --region ap-south-1
```

---

## IAM ListRolePolicies timeout (408)

### 현상

Foundation Terraform refresh 중 IAM role inline policy 조회가 timeout으로 실패했다.

```text
Error: reading inline policies for IAM role AEGIS-GitHubActions-ECRPush
operation error IAM: ListRolePolicies, StatusCode: 408, api error UnknownError
```

### 해결

재시도하고, 반복되면 Terraform parallelism을 낮춘다.

```bash
TF_CLI_ARGS_plan="-parallelism=1" \
TF_CLI_ARGS_apply="-parallelism=1" \
scripts/build/build-hub.sh
```

직접 IAM 상태 확인:

```bash
aws iam list-role-policies --role-name AEGIS-GitHubActions-ECRPush
aws iam get-role --role-name AEGIS-GitHubActions-ECRPush
```

---

## CloudWatch ListTagsForResource timeout

### 현상

Hub Terraform refresh 중 EKS CloudWatch Log Group tag 조회가 반복 실패했다.

```text
Error: listing tags for CloudWatch Logs Log Group
operation error CloudWatch Logs: ListTagsForResource, StatusCode: 408, api error UnknownError
```

### 해결

AWS API timeout 계열이므로 재시도하거나 parallelism을 낮춘다.

```bash
AWS_RETRY_MODE=adaptive AWS_MAX_ATTEMPTS=10 \
TF_CLI_ARGS_apply="-parallelism=1" \
scripts/build/build-hub.sh
```

---

## Terraform apply 일반 재시도 원칙

AWS API timeout(408), read-after-write 일시 오류는 대부분 재실행으로 해소된다.

1. 동일 명령을 재실행한다.
2. 반복되면 `TF_CLI_ARGS_apply="-parallelism=1"`로 동시성을 낮춘다.
3. state와 실제 AWS resource 불일치가 의심되면 `terraform show`, `aws cli`로 직접 확인한다.
4. tainted resource는 untaint 또는 import로 교정한다.

---

> **관련 문서**
> - [🚀 운영 — Hub 재시작](operations-hub-rebuild)
> - [🏛️ ADR — Foundation / Hub 분리](adr-foundation-hub-split)
