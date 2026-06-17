# Aegis-Pi Wiki

[홈](Home) · 대표 문서 목록은 홈의 [문서 탐색](Home) 표 참조

## 시작하기

* [프로젝트 개요](project-overview)
* [현재 상태](project-current-status)
* [로드맵](roadmap)
* [기술 스택](tech-stack)
* [용어집](concept-glossary)

## 요구사항

* [사업 배경과 목표](req-background)
* [시스템 요구조건](req-system-constraints)
* [모니터링·서비스 확장](req-monitoring-expansion)
* [기능 요구사항](srs-functional)
* [비기능 요구사항](srs-nonfunctional)
* [인수 기준 및 산출물](srs-acceptance)

## 핵심 개념

* [위험 관제 구조](concept-risk-monitoring)
* [Safety Score 모델](concept-risk-score)
* [Spoke 타입 비교](concept-spoke-types)

## 아키텍처

* [시스템 아키텍처](architecture-system)
* [제어 & 데이터 플레인](architecture-control-data-plane)
* [Dashboard VPC 설계](architecture-dashboard-vpc)
* [하드웨어 배치](architecture-hardware)
* [Hub EKS 네임스페이스](architecture-hub-namespaces)
* [Tailscale Mesh VPN](architecture-tailscale-mesh)
* [데이터 생명주기](architecture-data-lifecycle)
* [데이터 조회 모델](architecture-data-read-models)
* [실시간 갱신 구조](architecture-realtime-update)
* [IoT 데이터 계약](architecture-iot-data-contract)
* [Reporting Pipeline](architecture-reporting-pipeline)
* [로컬 스토리지](architecture-local-storage)
* [클라우드 스토리지](architecture-cloud-storage)

## 컴포넌트 (Edge → Cloud → Dashboard)

* [Edge Agent](component-edge-agent)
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
* [Dashboard Backend](component-dashboard-backend)
* [Dashboard Web](component-dashboard-web)
* [AI 채팅 어시스턴트](component-chat-assistant)

## Dashboard & 운영

* [사용자 플로우](dashboard-user-flow)
* [화면 구성](dashboard-screen-design)
* [데이터 모델](dashboard-data-model)
* [인증과 RBAC](security-auth-rbac)
* [Data Dashboard 운영](operations-data-dashboard)
* [Data Pipeline 운영](operations-data-pipeline)
* [Daily Report 운영](operations-daily-report)
* [Alerting 운영](operations-alerting)
* [Image Snapshot 운영](operations-image-snapshot)
* [IoT Fleet 연결성](operations-iot-fleet-connectivity)
* [Factory-A AI 지연시간](operations-factory-a-ai-latency)
* [Factory B/C 테스트베드](operations-factory-bc-testbed)
* [Dummy Generator 백테스트](operations-dummy-generator-backtest)
* [Hub 재시작](operations-hub-rebuild)
* [통합 Build/Destroy](operations-integrated-build-destroy)

## 시나리오 · 사례 · 참조

* [평시 운영](scenario-normal-operation)
* [이상 감지](scenario-anomaly-detection)
* [Failover & 복구](scenario-failover-recovery)
* [모범사례와 실패사례](lessons-learned)
* [ADR 인덱스](adr-index)
* [런타임 설정](reference-runtime-config)
* [S3 구조](reference-s3-structure)
* [API 명세](reference-api)
* [비용 기준서](reference-cost-estimate)
* [AWS Hub 문제 해결](troubleshooting-aws-hub)
* [Wiki 유지보수 계획](PLAN)
