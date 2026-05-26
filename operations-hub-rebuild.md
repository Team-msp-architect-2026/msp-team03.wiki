# 🚀 운영 — Hub 재시작 (destroy / rebuild)

> Hub EKS를 비용 절감 목적으로 내렸다가 다시 올리는 표준 절차다. Foundation(S3/AMP/ECR/DynamoDB)은 유지하고 Hub(EKS/VPC/NAT)만 재생성한다.

---

## ⚠️ 삭제 전 확인 사항

Foundation과 Hub는 분리되어 있다. **Foundation을 먼저 삭제하면 안 된다.**

```text
올바른 순서:
  1. dummy generator 정지
  2. destroy-hub.sh      ← Hub만 삭제 (EKS, VPC, NAT)
  ✖  destroy-foundation.sh  ← DynamoDB/S3/AMP/ECR 삭제 (Hub 삭제 후에만)
```

→ 상세 근거: [🏛️ ADR — DynamoDB: data-pipeline → foundation](adr-dynamodb-to-foundation)

---

## 🛑 비용 절감 정지 순서

```bash
# 1. factory-b/c dummy generator 정지
scripts/destroy/stop-dummy-generators.sh

# 2. Hub EKS/VPC/NAT/ArgoCD 삭제
scripts/destroy/destroy-hub.sh
```

`stop-dummy-generators.sh`는 Hub가 없는 상태에서 outbox가 계속 쌓이는 것을 방지한다. IoT Secret, Spoke K3s 자체, DynamoDB, S3는 유지된다.

---

## 🚀 Hub 재시작 순서

```bash
cd /home/vicbear/Aegis/git_clone/Aegis-pi

# 1. Hub AWS 인프라 + Kubernetes platform 기동
scripts/build/build-hub.sh [MFA_OTP]

# 2. Gabia NS 위임 후 ACM ISSUED 확인 → Admin UI Ingress 활성화
scripts/build/build-admin-ui-after-ns.sh [MFA_OTP]

# 3. factory별 Spoke 재등록 (Tailscale + ArgoCD cluster Secret)
scripts/build/register-spoke-factory-a.sh [MFA_OTP]
scripts/build/register-spoke-factory-b.sh [MFA_OTP]
scripts/build/register-spoke-factory-c.sh [MFA_OTP]

# 4. factory-b/c dummy generator 시작
scripts/ops/manage-dummy-generators.sh start factory-b
scripts/ops/manage-dummy-generators.sh start factory-c
```

Hub-only 재시작에서는 IoT Core Thing/certificate와 Spoke K3s Secret을 다시 만들지 않는다.

---

## 🔍 단계별 설명

### build-hub.sh
Hub VPC, EKS cluster, node group, NAT Gateway, Route53/ACM, IRSA IAM Role을 생성한다. ArgoCD, Prometheus Agent, Grafana, AWS Load Balancer Controller를 포함한다.

### build-admin-ui-after-ns.sh
Gabia에서 `minsoo-tech.cloud`를 Route53 NS 4개로 위임한 뒤 실행한다. ACM certificate가 ISSUED가 될 때까지 대기 후 ArgoCD/Grafana HTTPS Ingress를 활성화한다.

```bash
# NS 확인
cat secret/admin-ui-nameservers.txt

# ACM 상태 확인
aws acm describe-certificate \
  --region ap-south-1 \
  --certificate-arn "$(terraform -chdir=infra/hub output -raw admin_ui_certificate_arn)" \
  --query 'Certificate.Status' --output text
```

### register-spoke-*.sh
기존 IoT Secret을 유지하고 Hub Tailscale egress, ArgoCD cluster Secret, ApplicationSet repo 연결, Application sync/wait만 수행한다.

### manage-dummy-generators.sh start
factory-b/c worker의 local dummy generator systemd service만 켠다. IoT publish는 Spoke K3s의 `edge-iot-publisher`가 담당한다.

---

## ✅ 최종 검증

```bash
scripts/build/verify-complete.sh
```

검증 범위:

```text
Hub: ArgoCD, Prometheus Agent, Grafana, ALB Controller, Admin UI Ingress
Hub-Spoke: Tailscale Egress, ArgoCD cluster Secret, ApplicationSet
factory-a: IoT Secret, factory-a-log-adapter, edge-iot-publisher
factory-b/c: cluster Secret, edge-iot-publisher Running
AWS IoT: Thing ACTIVE, certificate ACTIVE, attachment
S3: raw/ prefix 수신 확인
```

---

## 🗑️ 전체 삭제

IoT Thing, Hub, Foundation 모두 삭제할 경우:

```bash
scripts/destroy/destroy-all.sh
# 자동 승인 옵션
TF_CLI_ARGS_destroy=-auto-approve scripts/destroy/destroy-all.sh
```

---

> **관련 문서**
> - [🌐 Tailscale Mesh VPN](architecture-tailscale-mesh)
> - [🏗️ Hub EKS 네임스페이스](architecture-hub-namespaces)
> - [🏛️ ADR — Foundation / Hub 분리](adr-foundation-hub-split)
> - [🏛️ ADR — DynamoDB: data-pipeline → foundation](adr-dynamodb-to-foundation)
