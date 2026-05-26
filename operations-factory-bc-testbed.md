# 🚀 운영 — factory-b/c 테스트베드 설정

> factory-b(Mac UTM)와 factory-c(Windows VirtualBox) 테스트베드 Spoke의 VM 구성, 알려진 장애 조치 내역, 운영 확인 명령을 정리한다.

---

## 🖥️ VM 구성

| 항목 | factory-b | factory-c |
|---|---|---|
| 호스트 | Mac mini | Windows |
| VM 도구 | UTM | VirtualBox |
| Guest OS | Ubuntu Server LTS | Ubuntu Server LTS |
| CPU | 2 | 2 |
| Memory | 4 GiB | 4 GiB |
| Disk | 40 GiB | 40 GiB |
| Network | shared-or-bridged | NAT + host-only |
| Tailnet IP | 100.98.121.77 | 100.76.243.72 |
| Worker IP/user | 192.168.128.11, oosnim | 192.168.56.20, aegis |

---

## 📂 Outbox 디렉터리 준비

각 VM의 worker node에서 outbox 디렉터리를 생성한다.

```bash
# factory-b worker1
sudo mkdir -p /var/lib/aegis/outbox
sudo chown -R oosnim:oosnim /var/lib/aegis/outbox
chmod 750 /var/lib/aegis/outbox

# factory-c worker
sudo mkdir -p /var/lib/aegis/outbox
sudo chown -R aegis:aegis /var/lib/aegis/outbox
chmod 750 /var/lib/aegis/outbox
```

edge-iot-publisher Pod는 uid 10001로 실행되므로 write 권한이 필요하다.

---

## 🐛 factory-c — VirtualBox NAT IP 중복 문제 (2026-05-20 조치)

### 현상

VirtualBox NAT 복제 설정으로 `factory-c-master`와 `factory-c-worker` 양쪽의 `INTERNAL-IP`가 `10.0.2.15`로 중복 등록됐다. Flannel VXLAN 터널링이 차단되어 `edge-iot-publisher`에서 CoreDNS 질의가 실패했다.

```text
Temporary failure in name resolution
```

### 조치

각 VM의 host-only 어댑터(`enp0s8`)를 K3s 내부 IP와 Flannel 바인딩 인터페이스로 지정했다.

`factory-c-master` (`/etc/rancher/k3s/config.yaml`):

```yaml
node-ip: 192.168.56.10
flannel-iface: enp0s8
```

`factory-c-worker` (`/etc/rancher/k3s/config.yaml`):

```yaml
node-ip: 192.168.56.20
flannel-iface: enp0s8
```

각 노드에서 K3s 재시작:

```bash
# master
sudo systemctl restart k3s

# worker
sudo systemctl restart k3s-agent
```

### 결과

`kubectl get nodes -o wide`에서 INTERNAL-IP가 각각 `192.168.56.10`, `192.168.56.20`으로 분리되어 CoreDNS 및 IoT Core publish가 정상화됐다.

---

## 🐛 factory-b — Clock Drift (2026-05-20 조치)

### 현상

factory-b worker1의 시스템 시각이 실제보다 약 32분 느렸다. 더미 생성기 파일명 내 타임스탬프와 S3 LastModified가 ~32분 차이가 났다.

### 원인

`chrony`가 실행 중이었으나 오차 임계치 초과로 자동 도약 동기화가 중단된 상태였다.

### 조치

```bash
# factory-b worker1에서 실행
sudo chronyc makestep
```

### 결과

조치 후 더미 생성기 타임스탬프와 S3 저장 시각이 정합성을 회복했다.

---

## 🔧 운영 확인 명령

### ArgoCD Application 상태

```bash
kubectl -n argocd get application aegis-spoke-factory-b aegis-spoke-factory-c
```

### Spoke 워크로드 확인

```bash
kubectl --kubeconfig ~/.aegis/secrets/kubeconfig/factory-b.tailscale-ip.kubeconfig \
  -n ai-apps get all,pvc,sa

kubectl --kubeconfig ~/.aegis/secrets/kubeconfig/factory-c.tailscale-ip.kubeconfig \
  -n ai-apps get all,pvc,sa
```

### outbox 파일 확인

```bash
find /var/lib/aegis/outbox -maxdepth 2 -type f -print
```

### S3 raw prefix 확인

```bash
aws s3 ls s3://aegis-bucket-data/raw/factory-b/ --recursive --region ap-south-1
aws s3 ls s3://aegis-bucket-data/raw/factory-c/ --recursive --region ap-south-1
```

### dummy generator 제어

```bash
scripts/ops/manage-dummy-generators.sh start factory-b
scripts/ops/manage-dummy-generators.sh start factory-c
scripts/destroy/stop-dummy-generators.sh
```

---

> **관련 문서**
> - [⚙️ Dummy Sensor](component-dummy-sensor)
> - [🧩 Spoke 타입 비교](concept-spoke-types)
> - [🚀 운영 — Hub 재시작](operations-hub-rebuild)
