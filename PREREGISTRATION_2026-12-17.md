# v3 영상 예비 평가 사전 등록 / Pre-registration of the v3 video pilot

작성 2026-12-17 KST · 이 파일은 예측 결과를 보기 전에 커밋한다. [예측 전 평가 규약](EXPERIMENTS.md#2026-12-16--예측-전-평가-규약--pre-inference-scoring-protocol)을 보완하며 바꾸지 않는다. / Committed before any prediction is viewed. It adds to the 12-16 scoring protocol and changes none of it.

## 1. 모델 / Model

- v3 NAS 후보 49개 중 `…-3-rfdetr-nas-t1--247b42`를 평가 모델로 고정한다. Roboflow 표기 수치가 [기존 v3 수치](EXPERIMENTS.md)와 같다(mAP50 91.4%, P 85.1%, R 87.9%). / The model whose platform metrics match the reported v3 numbers.
- Roboflow 호스팅 추론, 겹침(NMS) 기본값 0.5. 감사용 원본 예측은 신뢰도 0.05 이상을 모두 저장한다. 채점 규칙은 그대로다: Asian Hornet 또는 Hornet ≥ 0.55이면 Y. / Raw boxes at ≥0.05 are kept for audit only; scoring uses the frozen 0.55 rule.

## 2. 학습 자료 독립성 / Training data independence

- v3 프로젝트의 원본은 공개 데이터셋 584장뿐이다(Asian Hornet 288 · Wasp 138 · Bees 129 · Hornet 100, 분할 409/117/58). 공개 데이터셋의 인용 연도는 2022년이다. / The v3 project holds only the 584 public source images.
- #16은 2025-07-14 촬영이다. KR01은 국내 연구자 채널의 영상이다. 둘 다 v3 학습·검증에 들어갈 수 없다. 12-16 규약의 "학습 중복 미확인"은 이 확인으로 닫는다. / Neither clip can be in v3 training or validation. This closes the open overlap item.

## 3. 입력 / Inputs

| Clip | Frames | Model input | Human view |
|---|---:|---|---|
| #16 | 40 (s000–s039; s040 사전 제외) | 1080×1080 가운데 정사각형, 사람이 본 것과 같은 파일 | 같음 / same files |
| KR01 | 8 (28–35 s) | 360×640 전체 프레임 | **확인 필요**: 판독 도구의 가운데 확대 화면 또는 전체 |

KR01은 판독 영역을 확인해 이 표에 기록한 뒤에 채점한다. 사람이 확대 화면만 봤다면 확대 밖의 말벌 유무를 예측 전에 다시 확인한다. / KR01 is scored only after the human field of view is confirmed and recorded here.

## 4. 보조 분석 (탐색) / Secondary analysis (exploratory)

- 같은 구간 영상을 초당 10프레임으로 추론한다. 1초 안에서 대상 예측이 3프레임 연속이면 그 초를 Y로 본다. / 10 fps; a second is Y when 3 consecutive frames in it pass the frozen rule.
- 사람 라벨은 정수 초의 한 장면이다. 이 분석은 주 결과와 따로 보고하며 주 결과를 대신하지 않는다. / Reported separately; it never replaces the primary per-frame score.

## 5. 순서 / Order

1. 이 파일 커밋과 SHA 기록
2. #16 예측과 채점, "항상 Y" 기준선 비교
3. KR01 판독 영역 기록 후 예측과 채점
4. 결과는 좋든 나쁘든 모두 기록한다. 임계값, 모델, 표본은 바꾸지 않는다. / All results are reported. Threshold, model and samples do not change.
