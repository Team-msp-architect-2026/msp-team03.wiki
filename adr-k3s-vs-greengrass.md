# 🏛️ ADR — K3s vs Greengrass

> 엣지 런타임을 AWS IoT Greengrass가 아니라 K3s로 유지하는 결정 기록이다.

---

## 결정

Aegis-Pi의 factory Spoke 런타임은 **K3s**를 기준으로 한다.

AWS IoT Greengrass는 디바이스 단위 컴포넌트 배포와 AWS IoT 연동에 강점이 있지만, Aegis-Pi는 기존 Safe-Edge에서 이미 검증한 Kubernetes 기반 고가용성, Longhorn 스토리지 복제, ArgoCD GitOps, 노드 장애 테스트 결과를 유지해야 한다.

---

## 배경

Safe-Edge는 Raspberry Pi 3-node K3s 클러스터에서 다음 기준선을 검증했다.

| 항목 | 검증 내용 |
|---|---|
| 클러스터 | Raspberry Pi 3-node K3s |
| 배포 | ArgoCD + Helm |
| 스토리지 | Longhorn PVC 복제 |
| Failover | worker2 장애 시 worker1로 자동 승계 |
| Failback | master OS cron 기반 원복 |
| 관측 | InfluxDB + Grafana + Prometheus |

이 기준선을 버리고 Greengrass로 재구성하면, 이미 검증한 장애 대응 구조를 다시 설계해야 한다.

---

## 대안 비교

| 기준 | K3s | AWS IoT Greengrass |
|---|---|---|
| 기존 자산 재사용 | 높음 | 낮음 |
| Kubernetes 워크로드 호환 | 높음 | 낮음 |
| ArgoCD GitOps 연동 | 자연스러움 | 별도 구조 필요 |
| Longhorn 기반 RPO 0초 구조 | 유지 가능 | 재설계 필요 |
| IoT Core 연동 | Edge Agent로 구현 | 기본 제공 |

---

## 결과

- factory-a는 기존 K3s/Longhorn/ArgoCD 기준선을 유지한다.
- factory-b/c도 테스트베드 K3s Spoke로 구성한다.
- AWS IoT Core 연동은 Greengrass 런타임이 아니라 Edge Agent가 담당한다.
- Hub는 EKS + ArgoCD + Tailscale로 각 Spoke를 관리한다.

---

> **관련 문서**
> - [시스템 아키텍처](architecture-system)
> - [Edge Agent](component-edge-agent)
> - [Failover & 복구](scenario-failover-recovery)
