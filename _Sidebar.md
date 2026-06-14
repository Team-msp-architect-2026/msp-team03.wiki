# Aegis-Pi Wiki

[홈](Home)

## 요구조건 식별서

* [사업 배경과 목표](req-background)
* [시스템 요구조건](req-system-constraints)
* [모니터링·서비스 확장](req-monitoring-expansion)

## 요구사항 정의서

* [기능 요구사항](srs-functional)
* [비기능 요구사항](srs-nonfunctional)
* [인수 기준 및 산출물](srs-acceptance)

## 시작하기

* [프로젝트 개요](project-overview)
* [현재 상태](project-current-status)
* [로드맵](roadmap)
* [기술 스택](tech-stack)
* [Wiki 개편 및 유지보수 계획](PLAN)

## 핵심 개념

* [용어집](concept-glossary)
* [위험 관제 구조](concept-risk-monitoring)
* [Safety Score 모델](concept-risk-score)
* [Spoke 타입 비교](concept-spoke-types)

## 시스템 아키텍처

* [시스템 아키텍처](architecture-system)
* [제어 플레인 & 데이터 플레인](architecture-control-data-plane)
* [하드웨어 배치](architecture-hardware)
* [Hub EKS 네임스페이스](architecture-hub-namespaces)
* [Tailscale Mesh VPN](architecture-tailscale-mesh)
* [Dashboard VPC 설계](architecture-dashboard-vpc)

## 데이터 및 실시간 처리

* [데이터 생명주기](architecture-data-lifecycle)
* [로컬 스토리지](architecture-local-storage)
* [클라우드 스토리지](architecture-cloud-storage)
* [데이터 조회 모델](architecture-data-read-models)
* [실시간 갱신 구조](architecture-realtime-update)
* [IoT 데이터 계약](architecture-iot-data-contract)
* [Reporting Pipeline](architecture-reporting-pipeline)

## 컴포넌트

* [Edge Agent 개념](component-edge-agent)
* [Edge AI 탐지](component-edge-ai-detection)
* [Factory-A Log Adapter](component-factory-a-log-adapter)
* [Dummy Sensor](component-dummy-sensor)
* [Edge IoT Publisher](component-edge-iot-publisher)
* [Lambda Data Processor](component-data-processor)
* [Risk Normalizer](component-risk-normalizer)
* [Risk Score Engine](component-risk-score-engine)
* [Pipeline Status Aggregator](component-pipeline-status-aggregator)
* [Graph Aggregator 5m](component-graph-aggregator)
* [Cloud Infra Collector](component-cloud-infra-collector)
* [Daily Report Generator](component-daily-report-generator)
* [Risk Alert Dispatcher](component-risk-alert-dispatcher)
* [Image Snapshot Pipeline](component-image-snapshot-pipeline)
* [AI 채팅 어시스턴트](component-chat-assistant)

## Dashboard

* [Dashboard Backend](component-dashboard-backend)
* [Dashboard Web](component-dashboard-web)
* [AI 채팅 어시스턴트](component-chat-assistant)
* [사용자 플로우](dashboard-user-flow)
* [화면 구성](dashboard-screen-design)
* [데이터 모델](dashboard-data-model)

## 보안

* [인증과 RBAC](security-auth-rbac)

## 운영

* [Hub 재시작](operations-hub-rebuild)
* [Factory B/C 테스트베드](operations-factory-bc-testbed)
* [Dummy Generator 백테스트](operations-dummy-generator-backtest)
* [Data Dashboard 운영](operations-data-dashboard)
* [Data Pipeline 운영](operations-data-pipeline)
* [Daily Report 운영](operations-daily-report)
* [Alerting 운영](operations-alerting)
* [Image Snapshot 운영](operations-image-snapshot)
* [통합 Build/Destroy](operations-integrated-build-destroy)

## 시나리오

* [평시 운영](scenario-normal-operation)
* [이상 감지](scenario-anomaly-detection)
* [Failover & 복구](scenario-failover-recovery)

## ADR

* [ADR 인덱스](adr-index)
* [K3s vs Greengrass](adr-k3s-vs-greengrass)
* [Foundation / Hub 분리](adr-foundation-hub-split)
* [IoT Core 채택](adr-iot-core)
* [Dashboard VPC 독립 설계](adr-dashboard-vpc)
* [AI Snapshot: PVC에서 hostPath로 변경](adr-snapshot-to-hostpath)
* [Failback: K8s CronJob에서 OS Cron으로 변경](adr-failback-os-cron)
* [DynamoDB: data-pipeline에서 foundation으로 이관](adr-dynamodb-to-foundation)
* [ECS Fargate Backend](adr-ecs-fargate-backend)
* [메타데이터 RDS PostgreSQL](adr-rds-postgresql)
* [WebSocket + DynamoDB Streams](adr-websocket-streams)
* [Bedrock 일간 보고서](adr-bedrock-report)
* [Multi-resolution History](adr-multi-resolution-history)
* [DynamoDB Key Model](adr-dynamodb-key-model)
* [Cognito 인증](adr-cognito-auth)
* [Dashboard RBAC](adr-dashboard-rbac)
* [Edge AI: YOLOv8n](adr-yolov8n-edge-ai)
* [IoT Fleet: Persistent MQTT](adr-persistent-mqtt)
* [AI 채팅 Nova 모델 평가](adr-chatbot-nova-model)

## 참조 및 문제 해결

* [런타임 설정](reference-runtime-config)
* [S3 구조](reference-s3-structure)
* [API 명세](reference-api)
* [비용 기준서](reference-cost-estimate)
* [모범사례와 실패사례](lessons-learned)
* [AWS Hub 문제 해결](troubleshooting-aws-hub)
