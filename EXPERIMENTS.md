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

## 2026-12-16 · 파일 대조와 평가 범위 / File audit and scope

저장된 MP4 4편의 SHA-256을 manifest.csv의 source_sha256과 대조했다. URL 누락 80행은 Asian Hornet TV 11행, 일본 양봉 영상 28행, BBC 편집본 19행, 말벌 비교 영상 22행이다. 네 파일의 메타데이터에서 원본 게시 URL은 확인되지 않았다. / All 80 rows map to four files, including derivatives. File identity does not establish permission or rule out shared scenes in other edits.

**미확인 / Open.** 연결된 도구에서 기존 Roboflow v3 버전을 조회할 수 없어 학습·검증 분할과의 독립성은 확인하지 못했다. / Compare #16 against the actual v3 training and validation sources. Check reused scenes visually when identifiers differ. Keep unresolved groups out of proposed v4 training until reviewed.

**제안 / Proposal.** #16 한 편은 한 카메라 장면의 예비 평가다. 41개 시점은 독립적인 현장 41곳을 대표하지 않는다. 유효한 N이 없으면 오탐률을 평가할 수 없다. / Report results per clip. Seek footage from another apiary and a bee-only interval. Report deliberately selected negative controls separately from natural presence estimates. A missing license field does not establish permission. Check extraction, local inference and presentation rights separately.

## 2026-12-16 · 국내 비교 영상 / Korean comparison clip

사용자 확인과 병합본 frames.csv·manifest.csv 기준이다. 원본 프레임 18장 중 장수말벌 후보 12장, 등검은말벌 후보 6장이다. 증강본 4장은 별도다. 후보 종명은 사람의 정답 판독을 거치기 전이다. / The source group contains 18 original frames and four derivatives. Candidate labels are unverified.

기존 등검은말벌 후보 6장의 시각은 28, 29.5, 31.5, 33, 34, 34.5초다. 비교용으로 28~35초의 정수 시점 8장을 새로 표본화하자. / Proposed sampling uses one frame per second in [28, 36). Report this selected scene separately. It can test detections in context but cannot establish natural prevalence. No v3 result yet.

## 2026-12-16 · 예측 전 평가 규약 / Pre-inference scoring protocol

근거: 사용자 전달 CSV 점검 보고. 원본 CSV는 이 세션에서 직접 열지 못했다. 49장 판독 완료, U 0장으로 보고되었으며 #16의 s040은 엔딩 크레딧 페이드로 사전 제외한다. 원본 라벨은 보존한다. / Reported human review of all 49 samples; one pre-inference exclusion leaves 48. No predictions were inspected in this session.

| Clip | Reviewed | Excluded | Valid | Y | N | U |
|---|---:|---:|---:|---:|---:|---:|
| #16 (KzgL_Jcn5kc) | 41 | 1 | 40 | 34 | 6 | 0 |
| KR01 | 8 | 0 | 8 | 6 | 2 | 0 |
| Total | 49 | 1 | 48 | 40 | 8 | 0 |

**Fixed prediction rule / 예측 규칙:** v3, any Asian Hornet OR Hornet detection with confidence >= 0.55 gives Y; otherwise N for a successfully processed frame. Missing/error predictions are not N. This is broad hornet presence, not species-specific accuracy. Confirm human target definition matches this union and confirm identical human/model field of view (especially KR01 crop vs full frame) before scoring. If incompatible, resolve and record the protocol before viewing predictions. Record inference version and all relevant preprocessing/postprocessing settings. 0.55 is a historical operating point chosen on the earlier image test, not a newly validation-selected optimum. Do not tune on these clips.

**Baseline / 기준선:** always predict Y. #16 P=85%, R=100%, F1=91.89%, specificity=0%; KR01 P=75%, R=100%, F1=85.71%, specificity=0%; pooled P=83.33%, R=100%, F1=90.91%, specificity=0%. Report per-clip TP/FP/TN/FN, precision, recall, F1, specificity, observed/predicted presence proportions and absolute percentage-point difference; pooled results are supplementary. Counts are temporally correlated, only eight valid negatives in total. Do not equate sampled presence with continuous duration, unique visits, species accuracy or field generalization. Count error is supplementary only if count labels and prediction rules are aligned.

**Local preflight / 로컬 점검:** fill labeler field locally, distinguish completed GT from blank template, preserve original CSV; reported KR01 evaluation copy renames columns for presence_eval.py without changing labels. Check row IDs, timestamps, valid Y/N counts, exclusion, duplicate keys, missing predictions, ROI and reuse rights. v3 training/validation source overlap remains unresolved. No inference or score has been run here; no raw assets or personal labeler identity published.

## 2026-12-17 · #16 사전등록 결과 / Preregistered result on clip #16

사전등록 커밋 54c913c 이후 실행. 모델 `…rfdetr-nas-t1--247b42`, Asian Hornet OR Hornet confidence >= 0.55 → Y. 서버리스 추론, 1초당 1장, s000–s039.

| | TP | FP | TN | FN | Precision | Recall | F1 | Specificity | 모델/사람 출현율 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| v3 (frozen) | 0 | 0 | 6 | 34 | — | 0% | — | 100% (6/6) | 0% / 85% (차 85%p) |
| Always Y | 34 | 6 | 0 | 0 | 85% | 100% | 91.89% | 0% | 100% / 85% |

**관찰 / Observations.** 40장 모두 추론에 성공했고 박스가 반환됐다(Bees·Wasp·Hornet·Asian Hornet). 프레임별 대상 클래스 최고 신뢰도는 중앙값 0.12, 최댓값 0.34이며 0.30 이상은 2장이다. 집계 대상이 아닌 Wasp의 최댓값은 0.46이다. 모델은 무언가를 보고 있으나 대상 클래스 확신도가 임계값에 크게 못 미친다. / The pipeline worked; target-class confidence stayed far below the frozen threshold.

**해석 범위 / Scope.** 한 카메라 장면 40개 시점의 예비 평가다. 이미지 테스트 성능(mAP50 91.4%)이 이 영상 조건으로 옮겨지지 않았다는 증거이지, 모든 영상에서 실패한다는 증거는 아니다. TN 6은 감지 자체가 없어서 생긴 값이라 오탐 성능의 근거가 아니다. 원인 후보(작은 개체 크기, 1080×1080 크롭과 해상도 축소, 근접 사진 위주 학습 자료, 동작 흐림)는 검증 전 가설이다. / Evidence of a domain gap on this clip only. Causes are unverified hypotheses.

**금지 / Not allowed.** 이 결과를 본 뒤 임계값을 낮춰 헤드라인으로 쓰지 않는다. 저장된 박스로 임계값을 훑는 분석은 하더라도 "사후 탐색"으로 분리 표기한다. / Any threshold sweep is post hoc and exploratory.

## 2026-12-17 · 평가 보강 진행 / Evaluation reinforcement status

| 항목 | 상태 |
|---|---|
| KR01 8장 | 사람 판독 화면(중앙 확대 vs 전체 프레임) 확인 전이라 추론 보류 |
| NEG64 음성 대조군 | 64장 추출·해시 기록 완료. 사람 검수 → 검수 파일 해시 기록 → 추론 순서. 영상 평가와 합산하지 않는다 |
| 연구자 원본 영상 | 다운로드와 KR01 중복 비교 전. 연속 원본 요청은 미발송 |
| 재현율 0의 해석 | NEG64에서 오탐이 0건이어도 낮은 민감도 때문일 수 있으므로 #16 결과와 함께 보고한다 |
- NEG64 review CSV SHA-256: 48b78d8dbca4323462fc71cfa0ea658089f15c6774cac03deefa73c3f04d0cbf · 검수 Y 0장 / N 64장 · 2026-12-17 06:27:20 KST
- KR01 판독 범위 확인(예측 전): 쇼츠 상하 여백만 제거한 화면으로 판독해 벌통 장면은 전체 프레임과 동일. 대상은 등검은말벌이며 장면에 장수말벌 없음 → Asian Hornet OR Hornet 규칙과 일치. 라벨 변경 없음.

## 2026-12-17 · 사전등록 평가 결과 전체 / Preregistered results, all three sets

기준: 사전등록 기록 커밋 700ccb8(06:30 KST) 이후 실행. v3 `…--247b42`, Asian Hornet OR Hornet confidence >= 0.55. 임계값·모델·규칙 변경 없음. 처리 실패 0장.

| 평가 / Set | 표본 | TP | FP | TN | FN | 재현율 | 비고 |
|---|---|---:|---:|---:|---:|---:|---|
| #16 영상 (KzgL_Jcn5kc) | 40 (34Y/6N) | 0 | 0 | 6 | 34 | 0% | 대상 클래스 최고 신뢰도 0.34 |
| KR01 영상 | 8 (6Y/2N) | 0 | 0 | 2 | 6 | 0% | 최고 0.30. 판독 화면은 상하 여백만 제거, 대상은 등검은말벌 |
| NEG64 벌 전용 이미지 (음성 대조군, 별도 보고) | 64 (전부 N) | — | 3 | 61 | — | — | 출처 A 40장 중 3건(neg_006 0.70, neg_023 0.61, neg_025 0.60). B·C는 0건 |

NEG64의 FP 중 neg_006·neg_023은 원본을 열어 꿀벌임을 확인했다. neg_025는 사람 재확인 대기. 검수에서 Y(말벌 보임)로 표시된 프레임은 0장이었다. / Two of the three false alarms were inspected and show honeybees.

### 측정 도구 점검 (양성 대조군, 평가 수치 아님) / Pipeline check

v3 테스트 분할의 근접 사진 Asian Hornet 10장을 같은 `predict_v3.py`로 돌렸다. 0.55 이상 9/10(0.66–0.86, 1장 0.21). 같은 분할의 Bees 5장은 최고 0.32. 이미지 해상도는 약 170–350px이고 스크립트는 리사이즈·크롭을 하지 않는다. 결론: 예측 경로는 정상이며 영상 장면에서의 낮은 신뢰도는 모델의 영상 일반화 한계와 일치한다. 이 15장은 v3 임계값 선택에 쓰인 테스트 자료라 성능 근거로 쓰지 않는다. / Pipeline is sound; the video gap is not a tooling bug. Cause (object size vs blur vs background vs angle) is unverified.

### 사후 탐색 분석 (사전등록 아님) / Post hoc, exploratory

저장된 신뢰도로 계산. 말벌 프레임 40장(#16 Y 34 + KR01 Y 6)과 음성 72장(영상 N 8 + NEG64 64).

| 임계값 | 말벌 프레임 감지 | 음성 오탐 |
|---|---:|---:|
| 0.55 | 0/40 | 3/72 |
| 0.30 | 2/40 | 19/72 |
| 0.20 | 11/40 | 23/72 |
| 0.15 | 18/40 | 26/72 |

말벌 프레임 신뢰도 최대 0.34, 음성 최대 0.70. 두 분포 구분 지표(AUC)는 0.545. 임계값 조정만으로는 이 영상 조건을 구제할 수 없다. 한계: 말벌 프레임은 영상 2편 40장뿐이고 음성은 출처·화질이 이질적이다. 방향 탐색이며 성능 수치로 발표하지 않는다. / Lowering the threshold trades missed hornets for false alarms at a worse rate; exploratory only.

### 해석과 금지 / Interpretation and limits

- 말할 수 있는 것: "사전등록한 규칙으로 영상 2편의 말벌 프레임 40장 중 0장을 감지했고, 벌만 있는 공개 이미지 64장 중 3장에서 오경보가 났다. 근접 사진 10장 중에서는 9장을 감지했다."
- 말할 수 없는 것: "영상에서는 항상 실패한다"(영상 2편), "원인은 크기다"(미검증), 사후 분석 수치를 성능으로 제시, 결과를 본 뒤 임계값 변경.
- #16·KR01로 재학습하지 않는다. 평가 자료가 사라진다.
