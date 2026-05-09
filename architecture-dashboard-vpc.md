# 🛡️ Dashboard VPC 설계

> 본사 관리자 대시보드를 Tailscale/VPN 의존 없이 제공하기 위한 별도 VPC 보안 설계를 정리한다.

---

## 🎯 핵심 결정

**Data / Dashboard VPC와 Control / Management VPC(EKS Hub)는 네트워크로 직접 연결하지 않는다.**

두 영역 사이의 공유 지점은 **네트워크가 아닌 AWS 관리형 저장소와 IAM 권한**이다.

```
제어망 (Tailscale)             데이터 접근
────────────────────           ──────────────────────────
Hub → Spoke 배포               Dashboard API → S3 processed/latest
Hub → Spoke 운영               Dashboard API → latest status store
Hub K3s API 접근               (read-only IAM만 허용)

↑ 이 두 경로는 완전히 분리된다
```

이 설계의 목적은 세 가지다.

1. **침해 범위 축소**: Dashboard가 공격받아도 배포 파이프라인과 K3s에 접근 불가
2. **Lateral Movement 방지**: VPC Peering/Transit Gateway 없이 네트워크 이동 차단
3. **최소 권한 원칙**: Dashboard API는 조회 전용 저장소 권한만 보유

---

## 🏗️ 목표 구조

```
관리자 브라우저
    │  HTTPS
    ▼
Route53 (DNS)
    │
    ▼
Application Load Balancer (ALB)
    │
    ▼
AWS WAF (웹 방화벽)
    │
    ▼
인증 계층 (Cognito / 사내 IdP)
    │
    ▼
Dashboard Web / API 서버
    │
    ├──▶ S3 processed/   (read-only IAM)
    └──▶ latest status store (read-only IAM)
         latest object/table
```

---

## 🚫 명시적 금지 경로

Dashboard VPC에서 아래 경로는 설계상 허용하지 않는다.

| 금지 경로 | 이유 |
|---|---|
| Dashboard → Control / Management VPC 내부 서비스 직접 호출 | 네트워크 분리 원칙 위반 |
| Dashboard → EKS Admin API | 배포 파이프라인 접근 차단 |
| Dashboard → ArgoCD Admin API | GitOps 제어망 분리 |
| Dashboard → Spoke K3s API | 엣지 제어망 분리 |
| Dashboard → S3 raw/ 버킷 전체 접근 | 원시 데이터 노출 방지 |

---

## 🔒 보안 요구사항 & 설계 대응

| 보안 요구 | 설계 대응 |
|---|---|
| 관리자 대시보드 외부 접근 제어 | Route53 + ALB + WAF + Cognito/Auth |
| Control / Management 계층 private 유지 | Control / Management VPC 내부 서비스에 대시보드용 ingress 없음 |
| 침해 범위 최소화 | Dashboard VPC는 조회 전용 권한만 보유 |
| VPC 간 lateral movement 방지 | VPC Peering / TGW 없음 |
| 최소 권한 | Dashboard API IAM: processed prefix + latest table read-only |
| 감사 가능성 | ALB / WAF / CloudTrail / VPC Flow Logs 영역별 분리 |
| 운영자 접근과 제어망 분리 | 사람은 Dashboard, 배포·운영은 Tailscale/ArgoCD |

---

## 📦 데이터 저장소 역할 분리

Dashboard VPC는 아래 두 저장소만 read-only로 접근한다.

| 저장소 | 역할 | Dashboard 접근 |
|---|---|---|
| **S3 raw/** | IoT Core 원시 데이터 | ❌ 접근 없음 |
| **S3 processed/** | Risk Engine 처리 결과 | ✅ read-only |
| **latest status store** | 공장별 최신 위험 상태 | ✅ read-only |

```
S3 processed/factory-a/  ──▶  대시보드 상세 조회, 이력 drill-down
latest status store      ──▶  공장별 현재 위험 카드 (실시간 갱신)
```

---

## 🔑 IAM 권한 설계

Dashboard API 서버의 IAM Role은 아래 권한만 갖는다.

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:ListBucket"
  ],
  "Resource": [
    "arn:aws:s3:::aegis-bucket-data/processed/*",
    "arn:aws:s3:::aegis-bucket-data/latest/*"
  ]
}
```

> Control / Management VPC의 EKS, ArgoCD, Spoke K3s API, S3 raw/ 에 대한 권한은 포함되지 않는다.

---

## 🔗 Tailscale 제어망과의 관계

| 접근 대상 | 수단 |
|---|---|
| 관리자 관제 화면 | Dashboard VPC (공개 인증 경로) |
| Hub ArgoCD, Grafana | Tailscale + Admin UI HTTPS |
| factory-a 운영 접근 | Tailscale (운영자 PC → factory-a-master) |
| Spoke K3s API | Tailscale (Hub → Spoke) |

Dashboard VPC는 Tailscale 연결 없이 인터넷에서 인증을 통해 접근하고,  
Tailscale은 개발자·운영자의 제어망으로만 사용된다.

---

> **관련 문서**
> - [🔀 제어 플레인 & 데이터 플레인](architecture-control-data-plane)
> - [🏛️ ADR — Dashboard VPC 독립 설계](adr-dashboard-vpc)
> - [👤 사용자 플로우](dashboard-user-flow)
