# Aegis-Pi Wiki

[홈](Home.md)

## 시작하기

* [프로젝트 개요](project-overview.md)
* [현재 상태](project-current-status.md)
* [로드맵](roadmap.md)
* [기술 스택](tech-stack.md)
* [Wiki 개편 및 유지보수 계획](PLAN.md)

## 핵심 개념

* [위험 관제 구조](concept-risk-monitoring.md)
* [Safety Score 모델](concept-risk-score.md)
* [Spoke 타입 비교](concept-spoke-types.md)

## 시스템 아키텍처

* [시스템 아키텍처](architecture-system.md)
* [제어 플레인 & 데이터 플레인](architecture-control-data-plane.md)
* [하드웨어 배치](architecture-hardware.md)
* [Hub EKS 네임스페이스](architecture-hub-namespaces.md)
* [Tailscale Mesh VPN](architecture-tailscale-mesh.md)
* [Dashboard VPC 설계](architecture-dashboard-vpc.md)

## 데이터 및 실시간 처리

* [데이터 생명주기](architecture-data-lifecycle.md)
* [로컬 스토리지](architecture-local-storage.md)
* [클라우드 스토리지](architecture-cloud-storage.md)
* [데이터 조회 모델](architecture-data-read-models.md)
* [실시간 갱신 구조](architecture-realtime-update.md)
* [IoT 데이터 계약](architecture-iot-data-contract.md)
* [Reporting Pipeline](architecture-reporting-pipeline.md)

## 컴포넌트

* [Edge Agent 개념](component-edge-agent.md)
* [Factory-A Log Adapter](component-factory-a-log-adapter.md)
* [Dummy Sensor](component-dummy-sensor.md)
* [Edge IoT Publisher](component-edge-iot-publisher.md)
* [Lambda Data Processor](component-data-processor.md)
* [Risk Normalizer](component-risk-normalizer.md)
* [Risk Score Engine](component-risk-score-engine.md)
* [Pipeline Status Aggregator](component-pipeline-status-aggregator.md)
* [Graph Aggregator 5m](component-graph-aggregator.md)
* [Cloud Infra Collector](component-cloud-infra-collector.md)
* [Daily Report Generator](component-daily-report-generator.md)
* [Risk Alert Dispatcher](component-risk-alert-dispatcher.md)
* [Image Snapshot Pipeline](component-image-snapshot-pipeline.md)

## Dashboard

* [Dashboard Backend](component-dashboard-backend.md)
* [Dashboard Web](component-dashboard-web.md)
* [사용자 플로우](dashboard-user-flow.md)
* [화면 구성](dashboard-screen-design.md)
* [데이터 모델](dashboard-data-model.md)

## 보안

* [인증과 RBAC](security-auth-rbac.md)

## 운영

* [Hub 재시작](operations-hub-rebuild.md)
* [Factory B/C 테스트베드](operations-factory-bc-testbed.md)
* [Data Dashboard 운영](operations-data-dashboard.md)
* [Data Pipeline 운영](operations-data-pipeline.md)
* [Daily Report 운영](operations-daily-report.md)
* [Alerting 운영](operations-alerting.md)
* [Image Snapshot 운영](operations-image-snapshot.md)
* [통합 Build/Destroy](operations-integrated-build-destroy.md)

## 시나리오

* [평시 운영](scenario-normal-operation.md)
* [이상 감지](scenario-anomaly-detection.md)
* [Failover & 복구](scenario-failover-recovery.md)

## ADR

* [K3s vs Greengrass](adr-k3s-vs-greengrass.md)
* [Foundation / Hub 분리](adr-foundation-hub-split.md)
* [IoT Core 채택](adr-iot-core.md)
* [Dashboard VPC 독립 설계](adr-dashboard-vpc.md)
* [AI Snapshot: PVC에서 hostPath로 변경](adr-snapshot-to-hostpath.md)
* [Failback: K8s CronJob에서 OS Cron으로 변경](adr-failback-os-cron.md)
* [DynamoDB: data-pipeline에서 foundation으로 이관](adr-dynamodb-to-foundation.md)

## 참조 및 문제 해결

* [런타임 설정](reference-runtime-config.md)
* [S3 구조](reference-s3-structure.md)
* [AWS Hub 문제 해결](troubleshooting-aws-hub.md)
