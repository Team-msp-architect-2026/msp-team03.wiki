# ADR - Edge AI 탐지: OpenCV ML → YOLOv8n

| 메타데이터 | 값 |
| --- | --- |
| 상태 | accepted |
| 결정일 | 2026-06-08 |
| 현재 유효 여부 | 유효 |
| 구현 근거 | Factory A 통합 AI 워크로드(`safe-edge-integrated-ai`의 `ai-processor`), `fire.pt`·`pose.pt` 모델 |
| 검증 근거 | 2026-06-08 운영 Pod one-shot benchmark (two-model median ~198ms) |

---

## 결정

Factory A Edge AI의 핵심 판단을 전통적 OpenCV ML(HOG/SVM/contour)이 아니라 **YOLOv8n 계열
모델**로 수행한다. OpenCV는 영상 입출력과 가벼운 전처리에만 쓴다.

```text
OpenCV 역할:  frame color conversion(cv2.cvtColor), event snapshot 저장(cv2.imwrite)
YOLO 역할:    fire.pt  → FIRE/SMOKE object detection
              pose.pt  → person pose/keypoint 기반 FALLEN/BENDING 판단

처리 루프(약 1초 주기):
  capture → cvtColor → fire_model(imgsz=320) → pose_model(imgsz=320)
          → event 판단 → (선택) snapshot 저장 → InfluxDB ai_detection write → sleep(1)
```

탐지 결과(`fire_score`, `fall_score`, `bend_score`)는 `factory_state`의 AI 입력으로 흘러가
Safety Score 계산의 재료가 된다([Safety Score 모델](concept-risk-score)).

## 이유

- OpenCV ML 자체가 부적합해서가 아니라, 문제의 본질이 **object detection·pose estimation**에
  가깝기 때문이다.
- 화재/연기는 존재 여부뿐 아니라 위치·confidence·class가 필요하다. YOLO는 bounding box,
  confidence, class를 한 번에 제공한다.
- 낙상/굽힘은 사람 자세 변화가 핵심이다. `pose.pt`의 bounding box 비율과 어깨-엉덩이 keypoint
  각도로 설명 가능하게 판단한다. OpenCV contour/HOG/SVM으로 같은 수준을 얻으려면 조명·배경·
  카메라 각도·체형 예외 처리가 과도해진다.
- `yolov8n`은 nano 모델이라 Raspberry Pi edge node에서 운영 가능한 크기·속도를 제공하고,
  fine-tuning·ONNX/NCNN 최적화 경로가 명확하다.

## 영향

- 직접 feature engineering·rule cascade가 크게 줄어 구현 복잡도가 낮아진다.
- `fire.pt`·`pose.pt` 모델 artifact 의존성이 생기고, 모델 변경 시 image build/push와 rollout이
  필요하다.
- Raspberry Pi CPU에서 두 YOLO 모델을 순차 실행하므로 loop latency와 리소스를 지속 관찰해야 한다.

## 검증 (2026-06-08 운영 Pod)

| 항목 | 값 |
| --- | --- |
| fire 추론 (median / avg) | 96.3ms / 129.3ms |
| pose 추론 (median / avg) | 102.0ms / 105.8ms |
| two-model 추론 합계 (median) | 약 198ms |
| active loop 평균 | 약 228ms (fixed sleep 1.0s 포함 시 ~1.2s 주기) |

두 모델 합계가 약 198ms, active loop 평균이 약 228ms로 현재 MVP의 1초대 감시 주기에 충분히
들어온다. 성능 개선은 stage별 latency instrumentation → image size·model export·model 교체·
threshold 조정 순으로 검토한다.

## 운영 기준

- 영상 I/O·전처리는 OpenCV, 화재/연기/자세 판단은 YOLO 모델 기반을 유지한다.
- 운영 중 모델 변경·instrumentation 적용은 image build/push·rollout이 필요하므로 사전 영향
  설명과 승인을 거친다.

## 관련 문서

* [Safety Score 모델](concept-risk-score)
* [IoT 데이터 계약](architecture-iot-data-contract)
* [Image Snapshot Pipeline](component-image-snapshot-pipeline)
* [ADR 인덱스](adr-index)
