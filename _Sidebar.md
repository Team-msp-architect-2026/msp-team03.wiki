# 🛡️ Aegis-Pi Wiki

---

🏠 [홈](https://github.com/Team-msp-architect-2026/msp-team03/wiki/Home)

---

🎯 **프로젝트 개요**
* [🎯 프로젝트 개요](https://github.com/Team-msp-architect-2026/msp-team03/wiki/project-overview)
* [🧱 기술 스택](https://github.com/Team-msp-architect-2026/msp-team03/wiki/tech-stack)
* [🚀 로드맵](https://github.com/Team-msp-architect-2026/msp-team03/wiki/roadmap)

---

🧠 **핵심 개념**
* [🧠 위험 관제 구조](https://github.com/Team-msp-architect-2026/msp-team03/wiki/concept-risk-monitoring)
* [📊 Risk Score 모델](https://github.com/Team-msp-architect-2026/msp-team03/wiki/concept-risk-score)
* [🧩 Spoke 타입 비교](https://github.com/Team-msp-architect-2026/msp-team03/wiki/concept-spoke-types)

---

🏗️ **아키텍처**
* [🖥️ 시스템 아키텍처](https://github.com/Team-msp-architect-2026/msp-team03/wiki/architecture-system)
* [🔀 제어 플레인 & 데이터 플레인](https://github.com/Team-msp-architect-2026/msp-team03/wiki/architecture-control-data-plane)
* [📍 하드웨어 배치](https://github.com/Team-msp-architect-2026/msp-team03/wiki/architecture-hardware)
* [💾 데이터 생명주기](https://github.com/Team-msp-architect-2026/msp-team03/wiki/architecture-data-lifecycle)
* [💾 로컬 스토리지](https://github.com/Team-msp-architect-2026/msp-team03/wiki/architecture-local-storage)
* [☁️ 클라우드 스토리지](https://github.com/Team-msp-architect-2026/msp-team03/wiki/architecture-cloud-storage)
* [📡 IoT 데이터 계약](https://github.com/Team-msp-architect-2026/msp-team03/wiki/architecture-iot-data-contract)
* [🏗️ Hub EKS 네임스페이스](https://github.com/Team-msp-architect-2026/msp-team03/wiki/architecture-hub-namespaces)
* [🌐 Tailscale Mesh VPN](https://github.com/Team-msp-architect-2026/msp-team03/wiki/architecture-tailscale-mesh)
* [🛡️ Dashboard VPC 설계](https://github.com/Team-msp-architect-2026/msp-team03/wiki/architecture-dashboard-vpc)

---

⚙️ **컴포넌트**
* [⚙️ Edge Agent](https://github.com/Team-msp-architect-2026/msp-team03/wiki/component-edge-agent)
* [⚙️ Factory-A Log Adapter](https://github.com/Team-msp-architect-2026/msp-team03/wiki/component-factory-a-log-adapter)
* [⚙️ Dummy Sensor](https://github.com/Team-msp-architect-2026/msp-team03/wiki/component-dummy-sensor)
* [⚙️ Edge IoT Publisher](https://github.com/Team-msp-architect-2026/msp-team03/wiki/component-edge-iot-publisher)
* [⚙️ Lambda Data Processor](https://github.com/Team-msp-architect-2026/msp-team03/wiki/component-data-processor)
* [⚙️ Risk Normalizer](https://github.com/Team-msp-architect-2026/msp-team03/wiki/component-risk-normalizer)
* [⚙️ Risk Score Engine](https://github.com/Team-msp-architect-2026/msp-team03/wiki/component-risk-score-engine)
* [⚙️ Pipeline Status Aggregator](https://github.com/Team-msp-architect-2026/msp-team03/wiki/component-pipeline-status-aggregator)

---

📺 **관제 화면**
* [👤 사용자 플로우](https://github.com/Team-msp-architect-2026/msp-team03/wiki/dashboard-user-flow)
* [🖼️ 화면 구성](https://github.com/Team-msp-architect-2026/msp-team03/wiki/dashboard-screen-design)
* [🗄️ 데이터 모델](https://github.com/Team-msp-architect-2026/msp-team03/wiki/dashboard-data-model)

---

🎬 **운영 시나리오**
* [🟢 평시 운영](https://github.com/Team-msp-architect-2026/msp-team03/wiki/scenario-normal-operation)
* [🟠 이상 감지](https://github.com/Team-msp-architect-2026/msp-team03/wiki/scenario-anomaly-detection)
* [🔴 Failover & 복구](https://github.com/Team-msp-architect-2026/msp-team03/wiki/scenario-failover-recovery)

---

🚀 **운영 가이드**
* [🚀 Hub 재시작](https://github.com/Team-msp-architect-2026/msp-team03/wiki/operations-hub-rebuild)
* [🔧 factory-b/c 테스트베드](https://github.com/Team-msp-architect-2026/msp-team03/wiki/operations-factory-bc-testbed)

---

📋 **참조**
* [📋 런타임 설정](https://github.com/Team-msp-architect-2026/msp-team03/wiki/reference-runtime-config)
* [📋 S3 구조](https://github.com/Team-msp-architect-2026/msp-team03/wiki/reference-s3-structure)

---

🐛 **트러블슈팅**
* [🐛 AWS Hub](https://github.com/Team-msp-architect-2026/msp-team03/wiki/troubleshooting-aws-hub)

---

🏛️ **설계 결정 (ADR)**
* [K3s vs Greengrass](https://github.com/Team-msp-architect-2026/msp-team03/wiki/adr-k3s-vs-greengrass)
* [Foundation / Hub 분리](https://github.com/Team-msp-architect-2026/msp-team03/wiki/adr-foundation-hub-split)
* [IoT Core 채택](https://github.com/Team-msp-architect-2026/msp-team03/wiki/adr-iot-core)
* [Dashboard VPC 독립 설계](https://github.com/Team-msp-architect-2026/msp-team03/wiki/adr-dashboard-vpc)
* [AI Snapshot: PVC → hostPath](https://github.com/Team-msp-architect-2026/msp-team03/wiki/adr-snapshot-to-hostpath)
* [Failback: K8s CronJob → OS Cron](https://github.com/Team-msp-architect-2026/msp-team03/wiki/adr-failback-os-cron)
* [DynamoDB: data-pipeline → foundation](https://github.com/Team-msp-architect-2026/msp-team03/wiki/adr-dynamodb-to-foundation)
