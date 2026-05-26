# 📋 참조 — S3 버킷 구조

> `s3://aegis-bucket-data`의 전체 prefix 구조를 정리한다.

---

## 🪣 버킷: aegis-bucket-data

AWS 리전: `ap-south-1`

---

## raw/ — IoT Rule 직접 적재

AWS IoT Core IoT Rule이 MQTT payload를 파싱 없이 그대로 S3에 기록한다.

```text
s3://aegis-bucket-data/
└── raw/
    ├── factory-a/
    │   ├── factory_state/
    │   │   └── yyyy={year}/mm={month}/dd={day}/
    │   │       └── {message_id}.json
    │   └── infra_state/
    │       └── yyyy={year}/mm={month}/dd={day}/
    │           └── {message_id}.json
    ├── factory-b/
    │   ├── factory_state/ ...
    │   └── infra_state/ ...
    └── factory-c/
        ├── factory_state/ ...
        └── infra_state/ ...
```

### 파티션 키 형식

```text
yyyy=2026/mm=05/dd=20/
```

Athena 등 쿼리 도구에서 파티션 pruning을 위해 `yyyy=`, `mm=`, `dd=` 접두어를 사용한다.

### 파일명

```text
{message_id}.json
```

`message_id`는 `factory_id + source_type + source_timestamp` 조합으로 고정 생성된다. 같은 원본 데이터를 재전송해도 동일한 key가 나와 멱등성을 보장한다.

---

## processed/ — Lambda 변환 결과

Lambda `data-processor`가 정규화·Risk 계산 후 저장한다.

```text
└── processed/
    ├── factory-a/
    │   ├── factory_state_normalized/
    │   │   └── yyyy={year}/mm={month}/dd={day}/hh={hour}/
    │   │       └── {message_id}.json
    │   ├── risk_score/
    │   │   └── yyyy={year}/mm={month}/dd={day}/hh={hour}/
    │   │       └── {message_id}.json
    │   └── pipeline_status/
    │       └── yyyy={year}/mm={month}/dd={day}/hh={hour}/
    │           └── {message_id}.json
    ├── factory-b/ (같은 구조)
    └── factory-c/ (같은 구조)
```

`processed/`는 `raw/`와 달리 시간 단위(`hh=`)까지 파티션을 나눈다. Lambda는 `infra_state` 수신 시에만 `pipeline_status` dataset을 기록한다.

---

## 트래픽 추산 (factory당)

| source_type | 주기 | 1일 메시지 수 | 예상 크기 |
|---|---|---|---|
| `factory_state` | 3초 | ~28,800건 | ~15 MB |
| `infra_state` | 20초 | ~4,320건 | ~10 MB |
| 합계 | — | ~33,120건 | ~25 MB |

3개 factory × 25 MB ≈ 75 MB/day raw 입력.

---

## CLI 확인 명령

```bash
# raw prefix 확인
aws s3 ls s3://aegis-bucket-data/raw/factory-a/ --recursive --region ap-south-1

# processed prefix 확인
aws s3 ls s3://aegis-bucket-data/processed/factory-a/ --recursive --region ap-south-1

# 특정 날짜 조회
aws s3 ls "s3://aegis-bucket-data/raw/factory-a/factory_state/yyyy=2026/mm=05/dd=20/" \
  --region ap-south-1
```

---

> **관련 문서**
> - [☁️ 클라우드 스토리지](architecture-cloud-storage)
> - [📡 IoT 데이터 계약](architecture-iot-data-contract)
> - [⚙️ Lambda Data Processor](component-data-processor)
