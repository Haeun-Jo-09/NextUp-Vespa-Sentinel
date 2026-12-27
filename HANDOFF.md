# Vespa Sentinel · 2026-12-16 KST

12월 15일 제품 인수인계와 16일 영상 탐색 기록을 합친 공개용 요약이다. / This handoff combines the product review and the latest footage search.

## 먼저 볼 벌통 / Which hive first?

초기에는 말벌을 볼 때마다 알리려 했다. 전문가 인터뷰에서 등검은말벌이 하루 종일 반복해서 나타난다는 점을 듣고, 출품 당시에는 방문 계수·일일 압력 점수(HPS)·꿀벌 손실 추정을 제시했다. 지금 가장 먼저 검증할 질문은 **관측 기록이 양봉가의 점검 순서를 바꾸는가**이다.

예를 들어 최근 10분을 두 카메라가 모두 정상 촬영했고 3번 벌통에서는 7분, 5번에서는 1분 동안 말벌이 보였다면 3번을 먼저 볼 근거가 된다. 5번 카메라가 9분간 꺼져 있었다면 이 비교를 보류한다. 이 숫자는 설명용이다.

The first proposed measure is time with at least one target visible divided by valid observation time. Merge overlapping intervals. Exclude outages and report missing coverage. Compare hives only under comparable views and observation windows.

## 작동 설계 / Proposed workflow

1. 벌통보다 높은 지지대에서 하단 출입구를 촬영한다. 원안처럼 지붕까지 담을 때 작은 곤충의 픽셀 크기, 역광, 가림과 비를 점검한다. / Validate framing and visibility.
2. RF-DETR이 프레임별 종류와 박스를 예측한다. 5초간 초당 10개 프레임에서 보인 한 마리는 박스 50개를 남길 수 있다. / Link detections across frames. ByteTrack is a candidate.
3. 추적 ID와 방문 이벤트를 구분한다. 화면 이탈 후 재등장 기준은 미정이다. / Test crossings, occlusions and returns against human labels. Visits cannot identify unique insects across a day.
4. 벌통·카메라·모델 버전, 시간 구간, 종, 신뢰도, 동시 수, 유효 관찰 시간과 수신 상태를 기록한다. / Buffer locally and reconcile events after outages.
5. 등검은말벌은 시간대별 관측과 반복 구간을 요약한다. 장수말벌 2~3마리 동시 출현은 출품 당시의 경보 가설이다. / Validate a dedicated class, missed events, duplicates, false alarms and end-to-end delivery delay. A simultaneous sighting alone cannot establish a raid.
6. 저녁에는 전날 같은 시간과 비교하고 주간에는 반복 구간을 보여준다. / Compute counts in software. Korean summaries should verbalize verified numbers only.

## 현장 운영 / Deployment and interpretation

- **작업 일지** — 아침 계획, 실제 작업 시각·대상·방법, 취소·미기록을 구별한다. 관측 구간을 이어 보여준다. 방제 후 감소에는 시간대, 날씨, 계절, 봉군 상태가 섞인다. VS-020에서 방법별 효과 시점과 관찰 기간을 자문할 예정이다.
- **Control studies** — Define the outcome first. Compare matched hives and repeated windows. Keep counts, bee traffic, labor and predation separate. HPS weights and loss calibration remain open.
- **지도** — 동의한 자료만 지역 단위로 집계한다. 관측 지점 수, 유효 시간, 갱신 시점과 빈 지역을 표시한다. 농가에는 자기 벌통 비교, 연구자와 기관에는 장기 패턴 및 조사 우선순위가 목적이다.
- **Deployment** — A cloud stream is a demo option. Rural operation needs measured throughput, power, weather resistance and offline recovery. On-device inference does not guarantee remote delivery. Compare analysis rates on identical clips to quantify missed short events.
- **비용과 사업** — 출품 목표는 부품비 대당 100달러 미만이다. 당시 검토한 249달러 연산 키트 하나를 4통이 공유하면 통당 연산비만 62.25달러다. 20통에 5키트면 1,245달러다. 다중 영상 처리, 카메라, 전원, 설치, 통신 비용은 별도 검증이 필요하다. 소규모 농가의 사용 가치와 기관 구매·보조 가능성을 각각 확인한다.

## 12-16 02:46 KST · Cursor 진행 보고 / Evaluation status

- **준비** — #16의 1초 간격 표본 41장과 라벨 양식이 준비됐다. 사람 라벨은 0/41이다. 평가 스크립트는 합성 입력으로만 시험했다. / Cursor reported a synthetic test pass. No v3 video results yet.
- **대기** — #18·#5는 메타데이터만 확인했다. 다운로드 권한이 확인될 때까지 추출을 보류한다. 병합본은 [원본 4편의 출처 확인](EXPERIMENTS.md)이 남았다. / Both Korean clips await permission. Overlap checks remain incomplete.
- **다음 제안** — #16의 대상 종을 먼저 정의하고 예측을 보기 전에 Y·N·U로 판독한다. 검증 세트로 임계값을 고정한 뒤 같은 41장을 로컬에서 추론한다. / Define the target, label independently, lock the threshold on validation data and compare the same samples. Report valid and excluded counts.

## 12-16 · 출처 대조 후속 / Source review

누락 80행의 원본 파일을 확인했다. 게시 URL과 v3 학습 자료의 중복은 미확인이다. #16은 이용 범위 확인 후 한 장면의 예비 평가로 다루고, 다른 양봉장의 영상과 꿀벌만 보이는 구간을 추가하자는 제안이다. / The four source files are accounted for. Check reuse rights and v3 overlap separately. Treat #16 as a pilot. See [evaluation limits](EXPERIMENTS.md).

## 12-16 · 국내 영상 사용 허락 / Korean footage

사용자가 국내 연구자 본인 영상에 대한 포괄적 허락을 확인했다. 학습·내부 평가·결선 발표에 활용할 후보로 검토한다. #18·#5·#16의 권한은 별개다. / The user reported broad permission for the researcher's own material. This does not cover the other three sources.

**제안 / Proposal.** [국내 비교 영상](EXPERIMENTS.md)의 28초 이상 36초 미만 구간을 초당 한 장으로 다시 뽑아 판독한다. 평가용으로 정하면 같은 출처의 파생본까지 학습에서 분리한다. / Review eight scheduled samples and keep this source group together. Check v3 overlap before claiming independence.

## 12-16 · Ground Truth 판독 완료 보고 / Human labels reported complete

사용자 전달 CSV 점검 보고에 따르면 #16 41장, KR01 8장 판독 완료(U=0). 엔딩 크레딧 s040은 예측 전 제외하여 유효 48장(#16 34Y/6N, KR01 6Y/2N). KR01 평가용 CSV 열 이름 정규화도 보고되었다. 원본 CSV는 이 세션에서 확인하지 못했다. / Reported complete human review; the latest counts supersede the earlier 0/41 status.

**다음 / Next:** [예측 전 평가 규약](EXPERIMENTS.md#2026-12-16--예측-전-평가-규약--pre-inference-scoring-protocol)에 따라 v3 Asian Hornet OR Hornet confidence >= 0.55와 Always Y 기준선을 사용한다. 추론 전 사람 라벨 대상 일치, KR01 crop/full frame, GT 파일 선택, 판독자 표기, 출처 권리 및 v3 학습 중복을 확인한다. / Verify local CSVs, target scope, ROI, rights and model access; then infer the 48 valid samples and report per-clip scores. This is a pilot, not species-specific or generalized field accuracy. No real predictions yet.

## 다음 검증 / Next review

- **완료** — 공개 이미지 탐지 실험과 자료 정리. [실험 수치](EXPERIMENTS.md)와 [영상 후보](VIDEO_SEARCH.md)를 구분한다.
- **미확인** — v4 학습, 현장 방문 계수, 하드웨어 성능, 방제 효과, 손실 추정과 경보 전달. [과제 현황](TASKS.md)은 저장된 과제 원본을 따른다.
- **제안** — 권리 확인된 짧은 영상 하나에 사람이 출현 구간, 방문, 꿀벌 출입과 동시 수를 표시한다. 모델 결과와 같은 시간축에서 비교하고 양봉가에게 어느 통을 먼저 볼지 묻는다. 12-16 Claude 세션은 후보 25개의 실존을 확인했고, v4 학습은 결선 이후로 미루고 #16 출현 라벨부터 하자고 제안했다. 확정 판단은 아니다. / See [Claude session handoff](CLAUDE_SESSION_HANDOFF.md).

**Pitch** — We trained a detector on still images. The next test is whether it can measure how long hornets are present at real hive entrances and help beekeepers decide where to spend their time. The proposed 2027 pilot targets 20 prototype cameras in spring and 100 monitored hives by year-end, subject to funding and field validation.

## 12-16 · 정답 파일 실물 점검 / Direct GT preflight

- Drive의 #16 정답 시트에서 41개 고유 프레임과 0–40초 연속 시점을 확인했다. 사전 제외 s040을 빼면 34Y/6N, Y 중 가장자리·부분 가림 8개다. 판독자 열은 41개 모두 비어 있다. / Verified 40 valid samples and eight edge/partial positives; labeler remains blank.
- KR01 보관 ZIP은 무결성 검사를 통과했으며 PNG 8장(360×640)과 빈 양식을 담고 있다. 별도로 저장한 `KR01_presence_labels.csv`에서 28–35초의 판독값 8개(6Y/2N)를 확인했다. 각 행은 서로 다른 PNG 파일명과 일치하며 판독자 칸은 모두 비어 있다. / The standalone CSV contains eight labels matching eight frame filenames. The ZIP contains a blank template. All eight labeler fields are empty.
- 다음 단계는 두 자료의 판독자 정보를 비공개로 보완하고, KR01의 실제 판독 영역과 대상 범위를 확인하는 것이다. 리뷰 화면은 중앙 확대가 기본이고 제목은 등검은말벌을 가리킨다. / Confirm whether reviewers used the crop or full frame and whether they included both target classes in the [scoring protocol](EXPERIMENTS.md). Record labelers privately.
- v3 연결 도구는 권한 오류, 웹은 로그인 필요로 접근이 막혔다. 영상 이용 범위와 학습 자료 중복도 확인해야 한다. / Verify model access, reuse rights and training overlap before inference. No v3 video scores are available. Do not change the tracker without a specific request.

## 2026-12-17 06:00 KST · 중간 점검 / Checkpoint

- **완료 / Done** — 사전등록 본문·NEG64 부록 푸시(54c913c, 추론 전). #16 40장 v3 추론·채점. NEG64 64장 추출.
- **결과 / Result** — #16에서 동결 규칙 재현율 0/34, 대상 신뢰도 최대 0.34. 이미지 테스트 성능이 이 영상 조건으로 옮겨지지 않았다. [상세](EXPERIMENTS.md)
- **막힘 / Blocked** — KR01: 판독 화면 확인 필요. NEG64: 사람 검수 필요. 연구자 원본 영상: 다운로드·중복 비교 전.
- **다음 / Next** — ① NEG64 검수 → 해시 기록 → 추론, ② KR01 판독 화면 확인 후 같은 규칙으로 추론, ③ 결과 확정 후 발표 자료.

**발표 방향 제안 (미확정) / Pitch proposal (undecided).** 기존 Pitch 문단의 "다음 시험"이 실행됐고 결과는 부정적이다. "검증된 탐지기"가 아니라 "실제 벌통 영상에서 사전등록한 시험으로 도메인 격차를 발견했고, 그래서 영상 기반 데이터로 다음 단계를 설계한다"는 구조를 제안한다. 수치는 클립별로만 말하고, 원인은 가설로 말한다. / Present the preregistered negative result honestly as the finding that shapes the next build step.

## 2026-12-17 07:00 KST · 결과 확정과 다음 단계 / Results and next steps

**결과 / Results.** #16 0/34, KR01 0/6, NEG64 오경보 3/64(꿀벌). 근접 사진 대조군 9/10. 예측 경로는 정상이고 영상 장면에서 모델이 말벌을 확신 있게 잡지 못한다. 임계값 조정으로는 구제되지 않는다(사후 탐색, 구분 지표 AUC 0.545). 원인은 가설 단계다. [상세](EXPERIMENTS.md#2026-12-17--사전등록-평가-결과-전체--preregistered-results-all-three-sets)

**발표 방향 / Pitch direction (제안, 사용자 확정 대기).** "이미지에서 잘 되던 모델을 사전등록한 규칙으로 실제 벌통 영상에 시험했더니 말벌 프레임을 잡지 못했다. 같은 모델·코드가 근접 사진에서는 9/10이었다. 그래서 다음은 벌통 영상 데이터다." 수치는 영상 클립별로, 원인은 가설로 말한다. 영상 재학습으로 개선했다는 주장은 오늘 밤 근거가 없다. / Present the negative result as the finding that defines the next build.

**남은 일 / Open.** ① neg_025 원본을 사람이 재확인. ② Q&A 방어 문서에서 "모델이 되나" 계열 답변 수정. ③ 5분 영어 슬라이드·대본·리허설. ④ 시연 방식 결정(파이프라인 타임라인 / KR01 박스 / 목업, 목업은 예시 표기). ⑤ MAFRA 통계 원문 대조. ⑥ 교수님 `kOefGxUcpe8` 비교와 연속 원본 요청은 결선 이후로 미뤄도 된다. ⑦ 선택: 말벌 주변 크롭 입력 실험(사후 탐색, 보조 자료로만).

## 2026-12-17 KST · 연락 및 행사 계획 / Outreach and event planning

[과제 원본](TASKS.md)에 양봉 영상 제작자와 VespAI에 각각 연락하고 여름 컨퍼런스 초안을 구상하는 일이 추가됐다. 23건 모두 원본에서 ‘할 일’ 상태다. / The tracker lists two outreach tasks and a summer conference outline. All 23 tasks remain open, including VS-024, whose pilot results are documented in [EXPERIMENTS.md](EXPERIMENTS.md).

## 2026-12-18 KST · 결선 및 협력 제안 / Final pitch and prospective collaboration

- **완료 / Done** — 결선 표현 검토: 사전 정의한 평가 규칙, 이미지 테스트와 실제 벌통 영상의 차이, 협력 현황과 계획을 구분. / Rehearsed evaluation wording and the distinction between image benchmarks and the negative video pilot.
- **진행 / In progress** — 양봉 영상 제작자에게 연락했다는 사용자 보고. 파일럿은 제안이며 합의되지 않았다. 연구 자료 지원과 모델 완성 이후 활용 논의 의향은 정식 협력 확정과 구분한다. / Outreach reported; research support and potential future discussions do not establish a formal partnership.
- **제안 / Proposal** — 한국의 첫 기록(2003년) 이후 빠른 확산 사례를 바탕으로 VespAI의 조기 발견과 Vespa Sentinel의 정착 이후 벌통 단위 관측을 상호 보완 연구 방향으로 제안한다. [침입 확산 연구](https://doi.org/10.1016/j.aspen.2011.11.004) / Explore how early detection and long-term hive monitoring can complement one another. Field effectiveness and collaboration remain unconfirmed.
- **다음 / Next** — 사용자 검토 후 협력 제안 전달 여부 결정, 현장 영상 기반 데이터·모델 개선, 파일럿 및 공동 행사 가능성 검토. / Outreach and the summer event are not confirmed. No change to tracker status.

## 2026-12-18 KST · 결선 암기 대본 V2 / Final pitch V2

- **완료 / Done** — 영한 2페이지 결선 대본을 비공개로 제작했다. 91.4% mAP50 이미지 시험 결과와 실제 벌통 영상에서 탐지에 어려움을 겪은 결과를 구분한다. / Bilingual memorization script finalized; field efficacy is not claimed.
- **사용자 확인 / User reported** — 국내 연구 협력이 합의됐다는 사용자 확인. 협력 범위와 모델 활용은 추가 검토가 필요하다. 양봉인 연락은 보고됐으며 2027년 3월 파일럿은 목표, VespAI 여름 공동 컨퍼런스는 제안이다. / Research partnership reported, details unverified; pilot and conference not yet confirmed.
- **시장 방향 / Market direction** — 양봉가를 초기 대상으로 하고, 장기적으로 연구기관에 지역별 말벌 활동 지도를 제공한다. 관측 활동은 피해 위험과 구분하며 지도와 사업화는 검증 전이다. / Start with beekeepers; eventually provide regional activity maps to research institutions. Activity is not a validated risk score.
- **다음 / Next** — 결선 리허설로 실제 소요 시간을 확인하고, 발표 후 실제 벌통 영상 기반 모델 개선·현장 검증을 진행한다. / Rehearse and confirm timing; improve and validate on hive-entrance video. No tracker changes.

## 2026-12-18 KST · 결선 대본 V3 / Final pitch V3

사용자 지정 발표 표현을 반영했다. 미국은 2023년 첫 발견 사례로 언급한다. 양봉인과의 파일럿은 2027년 봄까지 추진하는 목표로 변경되었으며 실제 협의 일정은 미확정이다. 발표 용어 yellow-legged hornet(등검은말벌)은 기존 데이터셋 라벨 Asian Hornet과 구분하고, 학습 및 평가 기록은 수정하지 않았다. / Updated pitch wording and US context. The spring 2027 pilot remains an objective, not an agreement. Presentation terminology does not relabel the historical model or change its evaluation protocol. No tracker changes.

## 2026-12-18 KST · 리허설 타이밍 / Rehearsal timing

사용자 보고: V3 약 681단어, 리허설 5:49(제한 5:00). 반복 및 장황한 문장 117단어 감축을 제안했으며 동일한 평균 속도라면 약 4:49로 추정한다. 핵심 시장 수치, 제품 차별점과 예시, 사전등록 평가 및 부정적 결과, 협력 현황과 계획, 비용·시장 확장은 유지하는 방향이다. 사용자 확정 후 수정 및 실제 시간 재측정이 필요하다. / Timed rehearsal reported by user; compression proposed, not adopted. Rehearse the revised script to confirm timing; no tracker changes.

## 2026-12-18 KST · 대본 V4 및 재리허설 / Pitch V4 and timed rehearsal

사용자 선택 압축안을 적용해 603단어로 정리했다. V3 리허설 평균 속도 기준 약 5:09이며 5분 이내인지는 검증 전이다. 이미지 mAP50와 실제 영상에서 드러난 모델 한계, 시장과 파트너 목표, 예시는 보존한다. 다음은 V4 시간 측정 후 필요 시 중복 표현을 추가 감축하는 것이다. / Applied selected cuts; estimated 5:09, not a measured duration. Retain the field-test limitation and core pitch evidence. Rehearse and trim further if necessary; no tracker changes.

## 2026-12-18 KST · 결선 슬라이드 V4 / Final pitch visuals

- **완료 / Done** — V4 기반 영문 10장 슬라이드(PPTX)와 화면 공유용 PDF를 비공개 제작했다. 렌더링 및 PPTX 구조 검증을 통과했다. 167회 방문 관측과 7분/1분 UI 예시, 91.4% mAP50, 영상 두 편의 양성 표본 0/40 탐지 결과를 구분했다. / Prepared and validated the private deck and backup. Example dashboard is not field data; image benchmark and limited video pilot remain separate.
- **진행 / In progress** — 5분 제한에 맞춘 V4 대본과 슬라이드 전환 합동 리허설. / Timed delivery with slide transitions is not yet measured.
- **막힘·다음 / Open & next** — 영상 일반화, 시제품 부품원가·현장 파일럿은 미검증 상태다. 결선 전 최종 시간 확인, 결선 후 별도 현장 데이터로 모델 개선 및 재평가. / Confirm timing, then improve the model using distinct field footage and validate it independently. No new experiment, outreach, or task-tracker change.

## 2026-12-18 KST · 비용 질의응답 후보 / Hardware cost Q&A proposal

**제안 / Proposal — not a design freeze.** 카메라 노드: Raspberry Pi Camera Module 3 Standard(공식 시작가 $25, 근접 초점 약 10 cm), Pi Zero 2 W(공식 $15, 영상 수집·전송만), Zero용 CSI 케이블 $5, microSD $7, 전원 $8, 보호 외함 $12, 마운트 $5로 부품비 $77 추정. 액세서리는 견적 전 예산값이며 외함 방수·초점·영상 전송을 검증해야 한다. 공유 로컬 연산은 기존 PC로 파일럿하거나 Jetson 후보를 벤치마크한다. / Separate camera-node parts from shared inference; the node is not an RF-DETR accelerator. Official price anchors: [Pi camera](https://www.raspberrypi.com/products/camera-module-3/), [Pi Zero](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/), [NVIDIA Marketplace](https://marketplace.nvidia.com/en-us/enterprise/robotics-edge/jetson-orin-nano-super-developer-kit/) and [FAQ](https://developer.nvidia.com/embedded/faq). The marketplace and FAQ list $399, while older launch information lists $249. Budget $509 for shared hardware ($399 + $40 storage + $40 network + $30 enclosure), all extras estimates. $77 + $509/N gives $204.25 at N=4 and $140.63 at N=8; these are arithmetic examples, not verified stream capacity or selling prices. Verify throughput, model accuracy at selected capture rate, close focus, weather conditions, connectivity, power, local buffering; costs exclude installation, labor, sales tax/shipping and recurring operations. No tracker changes, purchases, or confirmed component selections.

## 2026-12-18 KST 결선 발표 자료 V5 / Final pitch slides V5

결선 대본 V5를 기준으로 비공개 PPTX 12장을 제작했다. 첫 장은 대기 화면이며 2~4장은 새로운 도입에 맞춰 넘긴다. 다음 리허설에서는 첫 질문부터 마지막 인사까지 화면 전환과 멈춤을 포함해 5분 안에 들어오는지 잰다. 아직 V5 실측 시간은 없다.

Use the 12-slide V5 deck with the revised script. Hold slide 1 before speaking and use the notes to time slides 2 through 4. The next step is a timed rehearsal from the first question through the closing thanks, including pauses and slide changes. The five-minute limit remains unverified for V5.

## 2026-12-24 KST · 결선 결과 (12-27 확인) / Competition result (reviewed Dec 27)

- **완료 / Done** — Next Up Founders Prize 2026 결선 발표 및 결과 확인: Vespa Sentinel은 결선 진출작이며 최종 수상작에 선정되지 않았다. / Completed the final round as a finalist; no prize awarded.
- **진행·막힘 / Open** — 대회 수상 여부는 기술 성능 및 사업성 검증과 별개다. 기존 v3 이미지·영상 평가 결과는 변경되지 않았다. 시제품·현장 파일럿의 예산과 일정은 확정되지 않았다. / Technical results are unchanged; prototype and pilot funding and timing remain unconfirmed.
- **다음 제안 / Next proposal** — 사용자와 후속 프로젝트 방향을 검토하고, 평가 피드백을 확보할 수 있다면 반영할 개선 항목을 정한다. 현장 영상 기반 모델 개선 및 독립 검증은 이전 제안으로 유지한다. / Review the next direction with the user, consider feedback when available and retain field-data improvement and independent validation as proposals. No task-tracker changes or outreach.

## 2026-12-27 KST · 결선 이후 개발 방향 / Post-competition direction

결선 후 개발 방향에 대한 사용자 발언에 따르면 실제 제품을 목표로 개발을 이어갈 의향이 있다. 구체적인 개발 순서와 시제품·현장 파일럿의 예산 및 일정은 아직 정해지지 않았다. / The founder intends to continue product development. Priorities, funding and dates for a prototype and field pilot remain open.
