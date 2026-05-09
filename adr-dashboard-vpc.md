# 🏛️ ADR — Dashboard VPC 독립 설계

> 사용자 대시보드를 제어 평면과 네트워크로 직접 연결하지 않는 결정 기록이다.

---

## 결정

사용자 관제 화면은 **1번 Data / Dashboard VPC**에서 제공하고, **2번 Control / Management VPC**와 직접 네트워크 연결하지 않는다.

Dashboard API는 Spoke K3s, Hub ArgoCD, EKS API, Tailscale 관리망을 직접 호출하지 않는다. 조회 대상은 S3 processed/latest와 latest status store로 제한한다.

---

## 배경

대시보드는 외부 사용자가 접근하는 가장 넓은 표면이다. 이 영역이 ArgoCD, EKS API, Tailscale 제어망과 직접 연결되면 대시보드 침해가 배포 권한 침해로 이어질 수 있다.

따라서 사용자 UI는 데이터 평면의 처리 결과만 읽고, 배포/운영 제어망과 분리한다.

---

## 금지 경로

| 금지 경로 | 이유 |
|---|---|
| Dashboard → ArgoCD Admin API | 배포 권한 분리 |
| Dashboard → EKS API | 제어 평면 보호 |
| Dashboard → Spoke K3s API | 엣지 제어망 분리 |
| Dashboard → Tailscale 관리망 | 운영자 접근 경로 분리 |
| Dashboard → S3 raw 전체 | 원시 데이터 노출 축소 |

---

## 결과

```text
Route53
  → ALB
  → WAF / Auth
  → Dashboard Web/API
  → S3 processed/latest 또는 latest status store
```

- Dashboard API IAM 권한은 조회 전용으로 제한한다.
- Control / Management VPC와 Data / Dashboard VPC 사이에 VPC Peering/TGW를 두지 않는다.
- 운영자는 제어 작업을 ArgoCD/Tailscale 경로에서 수행하고, 일반 관제 사용자는 Dashboard 경로만 사용한다.

---

> **관련 문서**
> - [Dashboard VPC 설계](architecture-dashboard-vpc)
> - [관제 화면 데이터 모델](dashboard-data-model)
> - [사용자 플로우](dashboard-user-flow)
