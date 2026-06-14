# 모범사례와 실패사례 (Lessons Learned)

> Aegis-Pi 구축·운영 과정에서 실제로 검증한 **모범사례(Best Practices)**와, 직접 겪고
> 해결한 **실패사례(Failure Cases)**를 한 곳에 정리한다. 새 노드·새 공장·새 운영자가
> 같은 실수를 반복하지 않도록 하는 것이 목적이다.

상태: 운영 검증 기준
기준일: 2026-06-14

---

## 이 문서의 위치

- 이 페이지는 **요약·원칙·재발 방지**를 담는다. 항목별 명령어 수준의 전체 원본 기록은
  `docs/ops/04_troubleshooting.md`(factory-a/Safe-Edge 40건)와
  `docs/ops/09_failover_failback_test_results.md`(failover/failback 검증)에 있다.
- AWS Hub build/destroy 과정의 장애는 별도 페이지 [AWS Hub 트러블슈팅](troubleshooting-aws-hub)에 정리돼 있다.
- 결정의 "왜"는 [ADR 인덱스](adr-index)의 개별 ADR을 따른다.

---

# Part 1 — 모범사례 (Best Practices)

## 1. Edge HA / Failover 운영

### 1.1 하드웨어 의존 Pod는 `Recreate` 전략으로 둔다

`safe-edge-integrated-ai`, `safe-edge-audio`, `bme280-sensor`는 노드의 실제 장치
(`/dev`, `/dev/snd`, `/dev/i2c-1`, camera)를 직접 잡는다. Deployment 기본 전략인
`RollingUpdate`는 새 Pod를 먼저 띄우고 기존 Pod를 나중에 종료하므로, 짧은 시간이라도
두 Pod가 같은 장치를 동시에 열어 초기화 실패·재시작 루프가 발생한다.

- 장치를 잡는 Pod는 모두 `strategy: Recreate`로 둔다.
- Longhorn RWO PVC를 쓰는 Pod(InfluxDB, Grafana)도 `Recreate`로 둔다. RollingUpdate는
  새 Pod가 다른 노드에서 먼저 뜨면서 RWO volume Multi-Attach 대기를 만든다.

### 1.2 운영 Pod는 `imagePullPolicy: IfNotPresent` + 사전 prepull

재부팅 직후 노드의 외부 DNS/registry 경로가 늦게 올라오면, 이미지가 이미 있어도
`Always` pull 경로를 타다가 `ErrImagePull`로 복구가 막힌다.

- 운영 Pod에는 `imagePullPolicy: IfNotPresent`를 명시한다.
- worker1/worker2 양쪽에 AI/Audio 이미지를 미리 받아두는 `image-prepull` DaemonSet을
  둔다. prepull 적용 후 LAN 제거 테스트에서 이미지 Pulling으로 인한 장시간 지연이
  사라졌다.

### 1.3 Failback은 K8s CronJob이 아니라 master OS cron(Kubernetes-only 스크립트)

CronJob 기반 자동 failback은 `worker2`가 Ready로 돌아온 직후 워크로드가 아직 안정화되기
전에 Pod를 옮기거나, 이미 정상인 worker2 Pod를 중복으로 죽이는 위험이 있다.

- failback은 master OS cron이 실행하는 외부 스크립트로 처리한다(SSH·비밀번호 미사용).
- 스크립트는 **worker2에 대상 Pod가 이미 있으면 아무 것도 하지 않는다**를 최우선 가드로 둔다.
- worker1에 남은 대상 Pod만 삭제 후보로 본다.
- 자세한 결정 배경은 [Failback OS cron ADR](adr-failback-os-cron) 참조.

### 1.4 AI snapshot은 Longhorn RWO PVC가 아니라 node-local hostPath

추론 결과(위험도·탐지값)는 InfluxDB(Longhorn PVC)에 남기되, **snapshot 이미지는 AI Pod의
failover를 막지 않도록** RWO PVC를 쓰지 않는다.

- `/app/snapshots → hostPath /var/lib/safe-edge/snapshots`
- 24시간 초과 파일은 cleanup sidecar/CronJob이 정리하고, 장기 보관은 후속 비동기 전송
  계층(snapshot-uploader presigned PUT → S3)이 담당한다.
- 배경: [AI Snapshot hostPath ADR](adr-snapshot-to-hostpath).

### 1.5 fencing이 보장되기 전에는 force-detach/강제 삭제를 자동화하지 않는다

Longhorn은 RWO 볼륨에 두 writer가 붙는 것을 막기 위해 worker1 attach를 거부한다. 이는
데이터 손상을 막는 정상 동작이다.

- `worker2`가 `NotReady`여도 실제 OS·containerd·기존 컨테이너·VolumeAttachment가 즉시
  사라진다고 가정하지 않는다.
- **self-healing fencing**(worker2 재부팅으로 빠른 자기 복구)과 **long failover fencing**
  (전원 차단/외부 power fencing으로 확실히 격리 후 worker1 장기 운영)을 구분한다.
- 기존 writer가 죽었음을 fencing으로 보장한 뒤에만 stale Pod/VolumeAttachment를 정리한다.

### 1.6 failover/failback 판정 규칙

장애 직후 `kubectl`의 마지막 관측값이 남아 오판하기 쉽다.

- 장애 시작 후 **첫 5분은 성공/실패를 판정하지 않는다.**
- `worker2 Ready`만으로 failback 완료로 보지 않는다. **대상 Pod 3개가 worker2 Running**이
  되어야 failback 완료다.
- 랜선 제거 시각은 테스트 시작 시각으로만 쓰고, `worker2 NotReady/Unreachable` 전환 시각을
  따로 기록한다.
- `k3s-agent stop`과 실제 랜선 제거는 다르다. agent stop은 기존 컨테이너가 잠시 계속 write해
  중복이 보일 수 있고, 랜선 제거는 Pod network·node-exporter·Longhorn/CSI까지 끊긴다.
- 검증된 결과: 전원/LAN 제거 모두 RTO 약 1~2분, hostPath 구성에서 Multi-Attach 재발 없음
  (`test_07`~`test_09`). 상세는 [Failover & 복구 시나리오](scenario-failover-recovery).

## 2. 네트워크 / 노드 baseline

### 2.1 `eth0`(내부망)과 `wlan0`(인터넷)의 역할을 고정한다

factory-a 3노드는 두 인터페이스를 동시에 쓴다. 역할이 섞이면 flannel·Tailscale·패키지
설치가 동시에 깨진다.

- `eth0`: K3s 내부망(`10.10.10.0/24`) 전용. **default gateway/DNS를 두지 않는다**
  (`ipv4.never-default yes`, `ipv4.ignore-auto-routes/dns yes`, route-metric 높게).
- `wlan0`: 인터넷 default route·DNS·Tailscale control plane·image pull 담당
  (route-metric 낮게).
- NetworkManager **profile 이름과 device 이름을 `eth0`로 통일**한다. `nmcli con up eth0`의
  `eth0`는 device가 아니라 connection profile 이름이다.

### 2.2 K3s에는 노드 IP와 flannel 인터페이스를 명시한다

자동 선택에 맡기면 Wi-Fi 대역 IP나 잘못된 overlay 경로가 잡힌다.

- server/agent 실행 인자에 `--node-ip`/`--advertise-address`로 독립망 IP를 명시한다.
- 세 노드 모두 `--flannel-iface eth0`를 명시해 overlay 경로 불일치를 막는다.
- 노드 시간 동기화(`systemd-timesyncd`, NTP)를 켜둔다. 시간이 틀어지면 인증서
  `certificate not valid` 오류로 agent가 못 올라온다.

### 2.3 서브넷은 `/24`로 좁힌다

`10.10.10.10/8`처럼 넓은 마스크는 `10.0.0.0/8` 전체를 eth0로 보내는 위험한 route를 만든다.
`/24`로 정상화하되, 로컬 작업 머신이 같은 대역에 없으면 직접 SSH가 끊길 수 있으니 운영
접근은 master Tailscale IP / worker wlan0 IP로 한다.

## 3. 워크로드 배치 / 리소스

- **control-plane과 edge 처리 Pod를 분리**한다. master에는 Grafana 등 가벼운 UI만 두고,
  반드시 request/limit을 건다(master는 4GiB 노드, k3s-server가 1GiB+ 사용).
- **장애 도메인을 분리**한다. InfluxDB는 데이터 생산처(worker2의 AI/audio/sensor)와 다른
  노드(worker1)에 두어, 생산과 저장이 동시에 죽지 않게 한다.
- AI/audio/BME에는 requests/limits를 둬서 scheduler가 worker1 failover 수용 가능성을 계산할
  수 있게 한다(failover 추가 부하 관측치 약 420m CPU / 2.6GiB).
- Downward API로 `NODE_NAME/POD_NAME/POD_UID`를 주입해 후속 `event_id`·idempotency 기반을
  마련한다.

## 4. 보안 / 비용 / 배포 위생

- 비밀번호·Wi-Fi 키·Tailscale auth key·OAuth secret·certificate/private key는 **문서·shell
  history에 남기지 않는다.** AWS IoT 인증서/키는 Kubernetes Secret으로만 주입한다.
- **같은 이미지 태그를 덮어쓰지 않는다.** `IfNotPresent`에서는 노드 캐시가 우선돼 실제 실행
  버전이 불명확해진다. 운영 이미지는 새 태그로 배포하고 values.yaml 갱신 → push → ArgoCD
  sync 순서를 지킨다.
- AWS 리소스/상시 컴포넌트/저장소/네트워크 경로를 추가하면 비용 기준서를 함께 갱신한다
  ([비용 기준서](reference-cost-estimate)). retired된 AMP/Prometheus Agent는 되살리지 않는다.
- 송신 컴포넌트(edge-agent)는 message_id idempotency key, last-sent checkpoint, MQTT QoS 1,
  reconnect/backoff, 최소 RBAC(cluster-admin 금지)를 기본으로 한다.

---

# Part 2 — 실패사례 (Failure Cases)

각 항목은 `증상 → 원인 → 해결 → 재발 방지` 순서다. 명령어 전체는 원본 운영 기록을 참조한다.

## 5. 스토리지 / Longhorn

### 5.1 AI Pod가 worker1에서 `ContainerCreating`에 멈추는 RWO Multi-Attach

- **증상**: worker2 장애 시 BME/audio는 worker1로 이동하지만 AI는 `ContainerCreating`.
  이벤트에 `Multi-Attach error for volume ... Volume is already used by pod(s)`.
- **원인**: AI가 Longhorn RWO PVC(`safe-edge-ai-snapshots`)를 마운트. worker2가 `NotReady`여도
  기존 Pod/VolumeAttachment가 stale로 남아 Longhorn이 worker1 attach를 거부(정상 방어).
- **해결**: snapshot 저장을 RWO PVC → node-local hostPath로 변경하고 worker2 watchdog fencing
  제거. `test_07`~`09`에서 Multi-Attach 재발 없음.
- **재발 방지**: 복구 우선순위가 낮은 데이터에 RWO PVC를 쓰지 않는다. fencing 보장 전
  force-detach 금지(§1.5).

### 5.2 Longhorn manager가 master에 안 뜸 / 커널 모듈 / PVC 권한

- **manager 누락**: master의 `NoSchedule` taint에 toleration이 없어 DaemonSet이 2노드에만 배치
  → Longhorn `taint-toleration` 설정과 DaemonSet toleration을 추가.
- **`KernelModulesLoaded=False`**: `dm_crypt` 미로드 → `modprobe dm_crypt` +
  `/etc/modules-load.d/longhorn.conf` 등록 후 manager 재시작.
- **데이터 경로 없음**: `/var/lib/longhorn` 미생성 → 세 노드에 mkdir.
- **Grafana PVC 권한**: 컨테이너 UID/GID 불일치로 `/var/lib/grafana not writable` →
  `securityContext` `fsGroup/runAsUser/runAsGroup: 472` 추가.

## 6. Failover / 복구

### 6.1 CronJob 기반 failback 재생성 루프

- **증상**: worker2 복구 직후 하드웨어 의존 Pod가 worker2로 올라갔다가 계속 재생성.
- **원인**: K8s 관점 Ready여도 하드웨어가 불안정. cooldown/중복 체크 없이 Pod 삭제 시 정상 Pod까지 죽임.
- **해결/재발 방지**: master OS cron + Kubernetes-only 스크립트로 전환, worker2 선점 가드 적용(§1.3).

### 6.2 하드웨어 의존 Pod의 RollingUpdate 장치 충돌 → §1.1

### 6.3 재부팅 후 `latest`/`Always` pull로 Pod 미복구

- **증상**: worker2 재부팅 후 node-exporter `ErrImagePull/ImagePullBackOff`, registry DNS 실패.
- **원인**: `latest` + pull policy 미명시 → 매번 외부 registry 시도, 내부망 노드는 재부팅 직후
  외부 경로 불안정.
- **해결/재발 방지**: `IfNotPresent` 명시 + prepull(§1.2). 다음 단계로 `latest`를 고정 버전 태그로 교체.

## 7. 네트워크 / CNI

### 7.1 worker2 재부팅 후 flannel default route 부재로 agent 미기동

- **증상**: worker2 `NotReady`, k3s-agent `activating` 반복, 로그에
  `flannel ... unable to find default route`, MetalLB/Longhorn CSI CrashLoopBackOff.
- **원인**: default route 없으면 flannel이 기본 인터페이스를 못 고르고, 노드 간 flannel
  public-ip 대역(wlan0 vs eth0)이 불일치.
- **해결/재발 방지**: 세 노드 `--flannel-iface eth0` 명시, 시간 동기화, `10.43.0.0/16 dev cni0`
  service-cidr route 복구 service, 경량 복구 스크립트(`safe-edge-preflight-repair.sh`).

### 7.2 master `wlan0` 단절 → Tailscale `NoState` → `start_test.yml` 실패

- **증상**: Ansible `start_test.yml`의 Tailscale assert 실패. master에서 `tailscale status`가
  `NoState`/logged out, `wlan0` disconnected, default route 없음.
- **원인**: master 인터넷 경로는 wlan0 default route 의존. Wi-Fi 프로필이 꼬이면 control plane
  동기화 불가.
- **해결**: wlan0 Wi-Fi 프로필만 삭제 후 재생성(SSH는 eth0/Tailscale로 유지) → tailscaled 재시작.
- **재발 방지**: Tailscale 실패 시 hostname 불일치만 보지 말고 wlan0·default route·DNS·
  `controlplane.tailscale.com` 접근성을 먼저 확인. 역할 고정(§2.1).

### 7.3 NetworkManager profile/device 혼동과 `/8` 정상화 후 접근 경로 변화

- **증상**: `eth0`에 IPv4 없음, `nmcli connection up eth0`가 `unknown connection`.
  `/8`→`/24` 정상화 후 로컬에서 `10.10.10.x` 직접 SSH 불가.
- **원인**: profile 이름(`Wired connection 1`)과 device 이름(`eth0`) 혼동. 넓던 `/8` route에
  기대던 접근 방식이 사라진 것(설정 실패 아님).
- **해결/재발 방지**: profile=device=`eth0` 통일, eth0 static + never-default, 운영 접근은
  Tailscale/wlan0 경로 사용(§2.1, §2.3). 작업 전 우회 접근 경로를 확보하고 eth0 프로필을 재생성한다.

## 8. 하드웨어 / 센서

### 8.1 AI가 카메라는 잡지만 `ai_detection`을 못 쓰는 경우

- **증상**: Pod `2/2 Running`, 로그는 카메라 연결까지 출력되지만 InfluxDB에 `ai_detection`이
  안 쌓임. 로그에 `Camera frontend has timed out`.
- **원인**: 장치 인식 ≠ 프레임 캡처 성공. `capture_array()`가 막히면 그 뒤의 write가 실행되지
  않음(Pod는 Running이라 K8s가 비정상으로 못 봄).
- **해결**: AI Deployment를 `scale 0 → 1`로 재기동 후 `ai_detection` 최신값/`[AI STATUS]` 확인.
- **재발 방지**: capture loop heartbeat / livenessProbe / 일정 시간 write 없으면 종료하는
  watchdog 추가(후보).

### 8.2 BME280 I2C 미인식 / 원격 PATH 누락

- I2C 비활성(`#dtparam=i2c_arm=on`) → config.txt 활성화 후 `i2cdetect`로 `0x76` 확인.
- 비대화형 SSH PATH에 `/usr/sbin` 없음 → 절대경로 `/usr/sbin/i2cdetect` 사용.

## 9. AWS Hub

Hub build/destroy 과정의 MFA/STS 접근 실패, EKS CloudWatch Log Group 중복, state tainted 등
AWS 측 장애와 `untaint`/`import` 해법은 [AWS Hub 트러블슈팅](troubleshooting-aws-hub)에 정리돼 있다.
공통 원칙: AWS 리소스는 정상인데 state만 어긋났으면 새로 만들지 말고 `untaint`/`import`로 맞춘다.

---

> **관련 문서**
> - [Failover & 복구 시나리오](scenario-failover-recovery)
> - [AI Snapshot hostPath ADR](adr-snapshot-to-hostpath) · [Failback OS cron ADR](adr-failback-os-cron)
> - [AWS Hub 트러블슈팅](troubleshooting-aws-hub)
> - [Edge AI 탐지](component-edge-ai-detection) · [Image Snapshot Pipeline](component-image-snapshot-pipeline)
> - [비용 기준서](reference-cost-estimate) · [ADR 인덱스](adr-index)
