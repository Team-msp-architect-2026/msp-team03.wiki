# 🌐 아키텍처 — Tailscale Mesh VPN

> Hub EKS와 각 Spoke K3s 간의 제어 플레인 연결을 담당하는 VPN 구성이다. ArgoCD GitOps와 kubeconfig 접근을 위한 사설 터널을 제공한다.

---

## 🎯 역할

```text
Hub ArgoCD (EKS, private subnet)
  ↓ Tailscale Mesh VPN
factory-a K3s API Server (Raspberry Pi, 192.168.x.x)
factory-b K3s API Server (Mac UTM VM, Tailnet IP)
factory-c K3s API Server (Windows VirtualBox VM, Tailnet IP)
```

데이터 플레인(IoT Core → S3)은 Tailscale을 거치지 않는다. Tailscale은 **제어 플레인 전용** — ArgoCD deploy, kubectl 관리, Spoke 등록에 사용된다.

---

## 🔀 연결 구조

```text
Hub EKS (Control / Management VPC)
  └── Tailscale Operator
        ├── Connector: Hub → Tailnet
        └── Egress Service (per Spoke)
              ├── factory-a-master-tailnet  → 100.x.x.x (factory-a master)
              ├── factory-b-master-tailnet  → 100.98.121.77 (factory-b master)
              └── factory-c-master-tailnet  → 100.76.243.72 (factory-c master)
```

각 Spoke K3s API Server는 Tailscale IP로만 접근 가능하다. ArgoCD cluster Secret에는 Tailnet IP 기반 kubeconfig가 등록된다.

---

## 🔑 Hub 재시작 시 Tailscale 유의사항

Hub EKS를 destroy/rebuild하면 Tailscale Operator가 다시 뜨면서 기존 Tailnet 연결이 끊긴다. Spoke K3s 자체는 영향 없지만, Hub에서 Spoke로의 제어 연결(ArgoCD, kubectl)이 재개되려면 Spoke 재등록이 필요하다.

```bash
# Hub 재시작 후 Spoke 재등록
scripts/build/register-spoke-factory-a.sh [MFA_OTP]
scripts/build/register-spoke-factory-b.sh [MFA_OTP]
scripts/build/register-spoke-factory-c.sh [MFA_OTP]
```

`register-spoke-*.sh`는 IoT Thing/Secret은 건드리지 않고, Hub Tailscale egress, ArgoCD cluster Secret, ApplicationSet 연결만 재설정한다.

---

## 🌐 현재 Tailnet IP

| Factory | Tailnet IP | worker IP | user |
|---|---|---|---|
| factory-a | (LAN 직접 등록) | 10.10.10.10~12 | - |
| factory-b | 100.98.121.77 | 192.168.128.11 | oosnim |
| factory-c | 100.76.243.72 | 192.168.56.20 | aegis |

---

## 📡 데이터 플레인 분리

Tailscale은 제어 플레인만 담당한다. IoT 데이터 경로는 별도다.

```text
데이터 플레인 (Tailscale 무관):
  edge-iot-publisher → MQTT/TLS → AWS IoT Core endpoint (공개 ATS endpoint)
  X.509 cert 인증 → IoT Core → S3 raw
```

---

> **관련 문서**
> - [🔀 제어 플레인 & 데이터 플레인](architecture-control-data-plane)
> - [🏗️ Hub EKS 네임스페이스](architecture-hub-namespaces)
> - [🚀 운영 — Hub 재시작](operations-hub-rebuild)
