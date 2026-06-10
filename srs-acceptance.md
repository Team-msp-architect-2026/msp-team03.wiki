# 인수 기준 및 산출물

문서버전: v1.7
기준일: 2026-05-20

본 절은 SRS 본문의 보조 자료다.

## 3.1 핵심 인수 기준

| 번호 | 인수 기준 | 검증 방법 | 관련 요구사항 |
| --- | --- | --- | --- |
| AC-1 | Data/Dashboard VPC 진입 경로 구성 | HTTPS Dashboard 접속, 도메인 분리, 사용자/운영 화면 분리 확인 | FR-INF-01~06, FR-OBS-01 |
| AC-2 | 사용자별 조회 범위 동작 | 역할별 로그인 후 허용 공장 조회와 미인가 공장 차단 확인 | FR-DASH-08/09, NFR-SEC-01/02 |
| AC-3 | Edge 발행부터 Dashboard 반영까지 E2E 동작 | Edge Publisher 메시지 발행 후 원본 보존, Risk 계산, Dashboard 갱신 확인 | FR-DATA-01~06, FR-DASH-07 |
| AC-4 | 핵심 Dashboard 화면 동작 | Fleet, Factory, Environment, Infrastructure, Timeline 화면에서 공장 상태와 주요 원인 확인 | FR-DASH-01~05 |
| AC-5 | 일간 LLM 보고서 생성·열람 | 보고서 생성 후 권한 있는 사용자가 날짜·공장 기준으로 열람 가능함 확인 | FR-DATA-07/08, FR-DASH-06 |

구현 검증 현황: [현재 구현 상태](project-current-status)

---

## 3.2 산출물 목록

산출물은 게시 형식에 따라 다음과 같이 구분한다.

- **Git Wiki**: 설계·명세·표준 문서. 코드와 함께 버전 관리되며 변경 시 PR로 갱신
- **Git Repository (Source)**: IaC·애플리케이션 소스코드
- **PDF**: 발표·검토용 보고서

| # | 산출물명 | 단계 | 게시 형식 | Wiki 링크 |
| --- | --- | --- | --- | --- |
| 1 | 요구사항정의서 / SRS | 분석 | Git Wiki | [기능 요구사항](srs-functional) · [비기능 요구사항](srs-nonfunctional) |
| 2 | AS-IS / TO-BE 아키텍처 설계서 | 분석·설계 | Git Wiki | [시스템 아키텍처](architecture-system) · [Dashboard VPC](architecture-dashboard-vpc) |
| 3 | 데이터 모델 명세 (DDB / RDS / S3 prefix) | 분석·설계 | Git Wiki | [데이터 조회 모델](architecture-data-read-models) · [S3 구조](reference-s3-structure) · [Dashboard 데이터 모델](dashboard-data-model) |
| 4 | API 명세 (REST / WebSocket) | 분석·설계 | Git Wiki (OpenAPI 3.0) | [실시간 갱신 구조](architecture-realtime-update) · [Dashboard Backend](component-dashboard-backend) |
| 5 | 화면 설계서 | 분석·설계 | Git Wiki | [화면 구성](dashboard-screen-design) · [사용자 플로우](dashboard-user-flow) |
| 6 | 보안 설계서 | 분석·설계 | Git Wiki | [인증과 RBAC](security-auth-rbac) |
| 7 | 비용 기준서 (AWS 리소스 월 추정 비용) | 분석·구축 | Git Wiki | — |
| 8 | Terraform 모듈 (1번 VPC / ALB / ECS / RDS / Redis / IAM / Route53 / ACM / CloudFront / WAF / Cognito) | 구축 | Git Repository | — |
| 9 | Lambda 소스 (data processor / notifier / report-generator) | 구축 | Git Repository | [Lambda Data Processor](component-data-processor) · [Daily Report Generator](component-daily-report-generator) |
| 10 | Dashboard Backend (FastAPI) 소스 | 구축 | Git Repository | [Dashboard Backend](component-dashboard-backend) |
| 11 | Dashboard Web (React) 소스 | 구축 | Git Repository | [Dashboard Web](component-dashboard-web) |
| 12 | 최종 결과 보고서 | 인수 | PDF | — |

## 관련 문서

* [기능 요구사항](srs-functional)
* [비기능 요구사항](srs-nonfunctional)
* [현재 구현 상태](project-current-status)
* [로드맵](roadmap)
