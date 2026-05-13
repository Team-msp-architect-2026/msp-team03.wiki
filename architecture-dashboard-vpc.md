# 🛡️ Dashboard VPC 설계

> 본사 관리자 대시보드를 Tailscale/VPN 의존 없이 제공하기 위한 별도 VPC 보안 설계를 정리한다.

---

## 🎯 핵심 결정

**Data / Dashboard VPC와 Control / Management VPC(EKS Hub)는 네트워크로 직접 연결하지 않는다.**

이 결정은 모든 MVP에서 반드시 필요한 정답이 아니라, 고객 요구사항상 관제 사용자와 운영 관리자의 접근 범위가 분리될 수 있다는 가정에 기반한 목표 설계다. 초기 규모에서는 하나의 VPC 안에서 subnet, security group, IAM으로도 구현 가능하지만, Aegis-Pi는 역할 분리와 보안 감사 요구가 강화되는 상황을 고려해 Dashboard 영역을 별도 경계로 둔다.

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

## 🧭 VPC 분리 판단 기준

실무에서 VPC 분리 여부는 기술 선호가 아니라 고객 요구사항과 운영 책임 경계로 판단한다.

| 판단 기준 | 1개 VPC가 가능한 경우 | VPC 분리가 타당한 경우 |
|---|---|---|
| 사용자 역할 | 운영자와 관제 사용자의 권한 차이가 작다 | 관리자, 운영자, 보안 담당자, 외부 사용자의 접근 범위가 다르다 |
| 보안 요구 | subnet, security group, IAM으로 통제 가능하다 | 네트워크 경계 자체를 분리해야 하는 요구가 있다 |
| 고객 요구사항 | 별도 망 분리 요구가 없다 | 고객 보안 정책, 감사, 개인정보 보호 요구가 있다 |
| 운영 복잡도 | 작은 MVP이고 운영 주체가 단순하다 | 관리/운영/보안 책임 주체가 분리된다 |

Aegis-Pi 문서에서는 Dual VPC를 "항상 더 좋은 구조"가 아니라, 고객 요구사항이 강화되는 경우를 고려한 확장형 기준 설계로 설명한다.

---

## 📝 2026-05-13 멘토링 반영

### 기존 초안

기존 Dashboard VPC 초안은 사용자 대시보드가 ArgoCD, Tailscale, EKS API 같은 제어 평면에 직접 접근하지 않도록 VPC를 분리하는 구조를 설명했다.

### 변경 이유

멘토링에서는 VPC 분리가 기술적 정답이 아니라 고객 요구사항에 따른 선택이라는 피드백이 있었다. 사용자 역할, 접근 권한, 보안 감사, 개인정보 보호 요구가 분리되는 경우에 설득력이 커진다.

### 보강 방향

기존 분리 구조는 유지하되, 1개 VPC 안에서 subnet/security group/IAM으로 나눌 수 있는 경우와 별도 VPC가 타당한 경우를 함께 설명한다.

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
| 역할 기반 접근 분리 | 관제 사용자는 Dashboard, 운영자는 Control / Management 경로 사용 |
| 고객 망 분리 요구 대응 | Data / Dashboard VPC와 Control / Management VPC를 독립 경계로 설계 |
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
