# 탐지 실험 / Detection experiments

2026-09-30 기준 실험을 11월 18일 roboflow-v4-handoff.md와 제출용 영문 답변으로 복원했다. 원본 584장, Asian Hornet · Hornet · Wasp · Bees. 아래 장수는 전처리·증강 후 버전별 수치다.

| Version | Images | RF-DETR candidates | mAP50 | Precision | Recall |
|---|---:|---:|---:|---:|---:|
| v1 | 1,134 | 31 | 84.6% | 88.6% | 76.6% |
| v2 | 993 | 0 | — | — | — |
| v3 | 993 | 49 | 91.4% | 85.1% | 87.9% |

v1은 흑백·평활화·isolate와 회전·shear를 사용했다. v3는 컬러에 노출·블러·노이즈 등을 적용했다. v3 분할은 학습 818, 검증 117, 테스트 58장이다. mAP50은 6.8%p, 재현율은 11.3%p 올랐고 정밀도는 3.5%p 낮아졌다. 여러 조건이 바뀌어 색상만의 효과는 분리되지 않았다.

At 0.55 confidence, Asian Hornet precision was 27/29 on test and 53/57 on validation. Recall was 27/30 and 53/67 respectively. The threshold was chosen on test data. Treat these as exploratory results. Zero reported bee false positives in 22 examples cannot establish a zero field error rate. Wasp was the weakest class.

## 실험 순서 제안 / Proposed evaluation

1. 같은 원본 분할·모델·증강·학습 조건에서 색상만 바꿔 비교한다. 임계값은 검증 세트에서 고정한다. / Lock the threshold before the held-out test.
2. v4 후보는 벌통 입구 영상이다. 원본 영상과 촬영 묶음 단위로 나눈다. 같은 장면의 파생본은 한 분할에 둔다. / Compare manual presence intervals and visits against predictions. Report false positives per valid hour, missed visits and count error.
3. v5 후보는 장수말벌 독립 클래스다. 기존 Hornet과 중복 라벨을 검토하고 꼬마장수말벌 등 유사종과 비교한다. / Label 0, 1 and 2+ simultaneous hornets separately from observed raid behavior.
4. 작은 개체·겹침·흐림·가림별 오류를 분리한다. 박스 기준선과 분할·타일링을 비교할 때 방문 오류와 처리 지연도 함께 본다. / Compare downstream counting and latency before adopting masks.

## 데이터 상태 / Data status

Starter에는 벌통 입구 20프레임과 국내 장수말벌 사진 4장 관련 준비 기록이 있다. 12월 추가 영상 3개에서 54프레임, 편집 클립 14개, 증강 4장이 보고됐다. 최종 병합본은 총 125장과 클립 18개로 보고됐다. 합계에 추가분을 다시 더하지 않는다.

These figures come from session reports. ZIP contents were not independently audited during archival. Check master_index.csv, source rights, annotations and duplicates before training. A visually similar, unidentified insect remains a review candidate until its identity and model error are verified. No v4 result or field accuracy is established here.
