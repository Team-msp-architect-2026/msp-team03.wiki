# 🏛️ ADR — Foundation / Hub 분리

> Terraform 루트를 `foundation`과 `hub`로 나누는 결정 기록이다.

---

## 결정

AWS 인프라는 장기 데이터/공통 리소스와 EKS Hub 리소스를 분리한다.

| Terraform root | 역할 |
|---|---|
| `infra/foundation` | S3, AMP, IoT Rule 등 Hub 재생성과 분리할 리소스 |
| `infra/hub` | VPC, subnet, NAT, EKS, node group, Route53/ACM, IRSA |

---

## 배경

Aegis-Pi는 비용 절감을 위해 Hub EKS와 네트워크 리소스를 자주 삭제하고 재생성할 수 있어야 한다. 반면 S3 raw/processed 데이터, AMP workspace, IoT Rule 같은 리소스는 데이터 플레인 기준과 연결되므로 Hub 생명주기와 항상 같지 않다.

하나의 Terraform root로 관리하면 `destroy` 시 보존해야 할 리소스까지 함께 삭제될 위험이 커진다.

---

## 설계 원칙

| 원칙 | 설명 |
|---|---|
| 생명주기 분리 | 자주 지우는 Hub와 보존성이 필요한 foundation을 분리 |
| 비용 통제 | Hub EKS/NAT/ALB 같은 fixed-cost 리소스를 빠르게 제거 |
| 재현성 | 삭제 후 `build-all.sh` 계열 스크립트로 동일 기준 재생성 |
| 책임 경계 | Terraform은 AWS 인프라, Ansible은 bootstrap |

---

## 결과

- Hub 삭제가 foundation 데이터 기준을 반드시 삭제하지 않는다.
- `destroy-all.sh`는 IoT Secret, IoT/foundation, Hub 삭제 순서를 명확히 관리한다.
- Hub 재생성은 Terraform apply 후 Ansible bootstrap 순서로 수행한다.
- 비용 기준은 `docs/ops/15_aws_cost_baseline.md`와 연동해 관리한다.

---

> **관련 문서**
> - [제어 플레인 & 데이터 플레인](architecture-control-data-plane)
> - [하드웨어 배치](architecture-hardware)
> - [로드맵](roadmap)
