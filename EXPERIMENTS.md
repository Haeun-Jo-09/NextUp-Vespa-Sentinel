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

## 2026-12-16 · 벌통 영상 평가 준비 / Video evaluation readiness

근거는 02:46 KST Cursor 브리핑과 12월 12일 병합본의 두 CSV다. / Sources are the Cursor status report and the merged archive indexes.

| 영상 / Clip | 확인 범위 / Evidence | 상태 / Status |
|---|---|---|
| #16 | 45초, 1080p60, 0~40초에 초당 한 장 / 41 samples | 내부 평가용, 사람 라벨 0/41 / Human review pending |
| #18 | 22분 50초, 1080p60 포맷 / Metadata only | 다운로드 보류 / Permission unconfirmed |
| #5 | 2분 8초, 720p 포맷 / Metadata only | 다운로드 보류 / Permission unconfirmed |

**출처 대조 / Overlap.** master_index.csv 125행과 manifest.csv 103행에서 세 영상 ID가 발견되지 않았다. 두 표에서 URL이 없는 80행은 동일한 파일 집합이다. 원본 해시 4개에 프레임 72장과 증강본 8장이 연결된다. Cursor는 채널 직접 일치와 #16 원본 해시 일치도 없다고 보고했다. / Resolve four source URLs and check for shared footage. The archive does not include the original v3 splits, so independence from training remains unverified.

**평가 코드 / Scoring.** Cursor는 TP·FP·TN·FN, 정밀도·재현율·F1, 분당 오탐 표본 수, 사람과 모델의 출현 표본 비율 및 절대오차 계산을 구현하고 합성 테스트를 통과했다고 보고했다. / The local script and its test run were reported by Cursor. No real v3 predictions were available for comparison.

**판독 제안 / Proposed protocol.** Y는 대상 확인, N은 대상 없음, U는 판독 불가다. 빈칸은 미작성으로 남긴다. 모델 결과가 빠진 표본은 다시 추론한다. 같은 유효 Y/N 표본에서 두 출현율을 비교하고 차이는 퍼센트포인트로 쓴다. / Count U and blanks separately. At one sample per second, short appearances can fall between samples. Report sampled presence for this clip. Continuous duration, visit counts and field accuracy remain unmeasured. The historical 0.55 threshold was selected on the image test set. Document a validation-based choice before scoring #16.
