# Vespa Sentinel · 변경 기록 / Change log

사건일 기준, 한국 시간. 2026-12-16에 과거 자료를 소급 정리했다. Git 커밋 시각은 실제 기록 시각이다. S 번호는 이 문서의 대화 색인이며 한 행에 여러 대화의 공통 결론을 묶을 수 있다.

Dates refer to events in Korea. The initial backfill covers 25 visible project threads including the archive setup. Summaries reflect available messages and documents. Some long threads loaded partially. Dates without direct evidence are grouped by phase.

## 2026-09 · 지원 준비 / Application

| 시점 | 세션 또는 근거 | 변경과 이유 / Outcome |
|---|---|---|
| 초기 | S01 아이디어 비교 | 시각장애인의 스마트폰 음성 조작을 돕는 에이전트와 기존 접근성 서비스 비교. 별도 아이디어로 보존. / Accessibility research preceded the hornet project. |
| 09-16 | S02 지원 요약 | 공모 요강과 초기 아이디어 메모 대조. / Reviewed eligibility and the founder application. |
| 지원 단계 | S03 동의서 | 참가 조건과 온라인 발표, 여행 비용 질문 분리. / Reviewed consent and remote participation. |
| 출품 준비, 전환일 미상 | 출품 패키지 → 영문 답변·영상 | 양봉장으로 주제 전환. 전문가 의견을 반영해 반복 출현은 계수하고 장수말벌 동시 출현은 긴급 알림 후보로 분리. / Frequent sightings made per-sighting alerts impractical. |
| 09-30 기준 | 11-18 실험 인계서 | 584장으로 RF-DETR 후보 80개 비교. v3를 출품 근거로 사용. / Historical baseline documented in [experiments](EXPERIMENTS.md). |

10월의 독립 세션 날짜와 정확한 제출 시각은 확인되지 않았다. / October activity is not independently dated here.

## 2026-11 · 결선과 검증 설계 / Finalist preparation

| 시점 | 세션 또는 근거 | 변경과 이유 / Outcome |
|---|---|---|
| 11-15 | S04 결선 회신 | 결선 선정 안내를 확인하고 참여 회신 문안 검토. / Reviewed finalist confirmation. |
| 결선 준비 | S05 Precision·Recall | 오탐과 누락의 비용 및 F1 해석 학습. / Separated false alarms from missed detections. |
| 11-16 | S06 발표 구성 · S07 학습 방식 | 한국어로 문제와 실험 근거를 이해한 뒤 영어로 연습. / Separate demonstrated results from plans in the pitch. |
| 11-17 | S08 비교 분석 | 국내 AI 방제, VespAI, 기존 방제법 비교. 농가가 기록을 어떻게 쓸지가 사업 가설. / Explored buyers and the value of longitudinal monitoring. |
| 11-17 | S09 신고 통계 | 신고·신빙성 판단·확정 사례의 분모 확인 필요. / Do not derive classifier accuracy from public reports. |
| 11-17 | S10 봉군 규모 | 개별 꿀벌 손실 추정과 봉군 소실 구분. / Individual losses and colony loss require different evidence. |
| 11-17~18 | S11 RF-DETR 설명 · S12 예상 질문 | 탐지기, 저녁 요약, 지도, 2027 목표를 영한으로 연습. / Rehearsed the pilot and field-report goals. |
| 11-18 | S13 발표 일정 | 발표 방식과 세부 일정 확인 필요성을 기록. / Timing was still pending at this stage. |
| 11-18~19 논의 | S14 데이터셋 점검 · S15 실험 재설계 | v4 통제 실험에서 실제 벌통 방문 평가까지 범위 확장. 박스 기준선 우선, 분할은 비교 후보. / Prepared samples. No v4 training confirmed. |
| 11-27~28 | S16 외부 출처 · 혼동종 인계서 | 출처별 영향과 불확실성을 영한으로 정리. 유사 곤충은 미동정 후보로 유지. / Recorded evidence provenance and potential hard negatives. |

## 2026-12 · 현장 자료와 제품 결정 / Field evidence and product decisions

| 시점 | 세션 또는 근거 | 변경과 이유 / Outcome |
|---|---|---|
| 12-03 | S17 연구자 문의 | 영상 이용 허락과 근접 자료 요청 문안 검토. / A request draft does not establish permission. |
| 12-07 | S18 영문 회신 | 결선 일정 응답 문안 검토. / Reviewed professional correspondence and reminder boundaries. |
| 12-10 전후 | S19 결선 안내 | 온라인 발표와 질의응답 각 5분 기준으로 준비. / Planned for a five-minute pitch and five-minute Q&A. |
| 12-12 | S20 영상 데이터셋 | 기존 Starter와 영상 자료 병합. 세션 보고 기준 이미지 125장, 클립 18개. / Merged assets still require label review. |
| 12-12 | S21 혼동종 | 등검은말벌과 장수말벌 각각에 대해 유사종 검토. / Separate species identification from harm assessment. |
| 12-12~16 | S22 벌통 영상 탐색 | 대상 종을 확대해 후보 26개 정리. / Source discovery only. See [video handoff](VIDEO_SEARCH.md). |
| 12-15 | S23 할 일 관리 | VS-005~020 등록. / Established a shared task tracker with 16 open items. |
| 12-15 | S24 제품 작동 흐름 | 우선 확인할 벌통·시간대 판단에 집중. 방제 효과 판정은 보류. / Prioritize observed presence and link work logs to observations. |
| 12-16 | S25 기록 관리 | 기존 README에서 시작해 문서와 대화 색인을 Git으로 관리. / Established the public archive and session instructions. |
| 12-16 | S26 Claude 세션 인수인계 | 후보 26개 중 25개 실존을 확인했고 #15 조회는 실패했다. v4 학습은 결선 이후로 미루자는 제안이다. 채널 단위 분할과 #16 출현 라벨 계획을 기록했다. / Logged in [Claude session handoff](CLAUDE_SESSION_HANDOFF.md). Verification is not field accuracy. |
| 12-16 | S27 Claude 인수인계 보충 메모 · 영상 후보 검증표 XLSX | 저장소 사본의 #16 테스트 분류를 확인했다. 시트와 자동 동기화되지 않으며 원본 지정은 미정이다. / The export lists #16 as test. Refreshes are manual. The primary copy is undecided. See [§12](CLAUDE_SESSION_HANDOFF.md). |
| 12-14 (12-16 추가) | S28 GPT 영상 작업안 · [후속 인수인계 §2](CLAUDE_SESSION_HANDOFF.md) | 파일명과 출처를 연결하고 추출 전 영상별로 분할하자는 제안이 같은 양봉장 장면의 중복을 줄이기 위해 채널 단위로 확대됐다. 3:1은 학습 후보 구성안이다. / The proposed split expanded from videos to channels. For presence estimates, keep all valid scheduled samples. Selecting three hornet frames per bee-only frame would bias the result. |
| 12-16 | S29 저장소 관리 결정 · Cursor 설정 확인 | 기존 커밋 7개를 유지하고 기록 재작성과 강제 푸시를 하지 않기로 했다. 로컬 저장소에 noreply 주소를 설정했다. / Keep the seven existing commits without rewriting history or force-pushing. The local clone was configured to use a noreply address. |
| 12-16 02:46 | S30 Cursor 결선 준비 브리핑 · 병합본 CSV 대조 | #16 사람 라벨 0/41. #18·#5는 권한 확인 대기. 평가 코드의 합성 테스트 통과가 보고됐다. URL 누락 80행은 원본 4편에서 나왔다. / Synthetic tests passed per Cursor. No v3 video scores yet. Four sources need review. See [evaluation notes](EXPERIMENTS.md). |
| 12-16 | S31 저장 MP4 4편 · 병합본 manifest.csv · Roboflow v3 조회 | URL 누락 80행을 원본 파일 4편에 해시로 연결했다. v3 학습 자료와의 중복은 미확인이다. / Matched four files to 80 rows. Proposed a single-clip pilot and independent follow-up footage. See [scope](EXPERIMENTS.md). |
| 12-16 확인 | S32 사용자 확인 · 병합본 frames.csv | 국내 연구자 본인 영상의 포괄적 사용 허락을 보고받았다. 허락 일자는 미상이다. 28~36초 구간을 추가 평가 후보로 제안했다. / Broad permission reported for the researcher's own footage. The proposed clip has yet to be scored. |
| 12-16 | S33 사용자 전달 CSV 점검 보고 | #16 41장·KR01 8장 판독 완료 보고. 예측 전 s040 제외, 유효 48장(Y 40/N 8). KR01 평가용 CSV 열 이름 정규화 보고. v3 Asian Hornet 또는 Hornet, confidence 0.55 이상, Always Y 기준선을 [평가 규약](EXPERIMENTS.md)에 기록했다. / Reported labeling complete; fixed pilot scoring before inference. CSV contents, ROI, target agreement, rights and training overlap remain to be verified. No model scores yet. |
| 12-16 | S34 과제 원본 업데이트 | 사용자 요청으로 VS-021~024 등록, 미완료 20건. / Added four evaluation tasks to the authoritative tracker; no deadline or priority assigned. |
| 12-16 | S35 Drive 정답 시트 · KR01 보관 ZIP 직접 점검 · v3 접근 검사 | #16 시트의 41개 고유 표본을 확인했고 s040 제외 시 34Y/6N, 가장자리·부분 가림 Y 8개다. 판독자 열은 모두 비어 있다. KR01 보관 ZIP은 28–35초 원본 PNG 8장과 빈 CSV 양식만 포함한다. 판독 완료본과 실제 판독 영역은 미확인이다. v3 버전 조회는 권한 오류, 웹은 로그인 필요. / Directly verified #16 ground-truth rows and an intact KR01 template archive. Completed KR01 GT and matching ROI/class scope are still needed. No inference performed. |
| 12-16 | KR01_presence_labels.csv · #16 정답 시트 | 보관 ZIP과 별도로 저장된 KR01 판독값 8개(6Y/2N)를 확인했다. #16의 s040 제외 후 두 자료의 유효 표본은 48개(40Y/8N)다. / Verified the standalone KR01 labels and the combined human tally of 40 positives and 8 negatives. Both sources lack labeler entries. |
| 12-17 05:14–05:39 | S36 음성 대조군 NEG64 | 벌만 보이는 공개 이미지 세 출처(Mendeley Sledevič detection 8폴더, Universe bee-counting v11, bee_and_pollen_counting v4, 모두 CC BY 4.0)에서 고정 규칙으로 64장(A40/B12/C12)을 뽑았다. 시드·규칙·매니페스트 해시를 [부록](PREREGISTRATION_ADDENDUM_NEG64_2026-12-17.md)에 기록. 사람 검수 전, 예측 전. / Built a separate negative control before inference. Human review pending. |
| 12-17 05:51 | S37 사전등록 푸시 · 커밋 54c913c | [본문](PREREGISTRATION_2026-12-17.md)과 NEG64 부록을 추론 전에 main에 푸시했다(noreply). / Preregistration pushed before any successful inference. |
| 12-17 05:5x | S38 첫 추론 시도 실패 | 브라우저용 publishable 키는 서버리스 추론 권한이 없어 401로 거부됐다. 빈 결과는 `_failed401`로 보존하고 private 키로 교체 후 재실행했다. 모델·임계값·규칙은 그대로. / An auth failure, not a protocol change. No key is published. |
| 12-17 ~05:58 | S39 #16 v3 사전등록 결과 | 유효 40장(34Y/6N)에서 TP 0·FP 0·TN 6·FN 34, 재현율 0. 대상 클래스 최고 신뢰도 중앙값 0.12, 최댓값 0.34로 0.55에 닿은 프레임이 없다. 항상-Y 기준선(F1 91.89%)보다 낮다. 결과 확인 후 임계값을 바꾸지 않는다. / Under the frozen rule v3 detected none of 34 hornet-present samples. Pilot on one clip; not a general field result. See [results](EXPERIMENTS.md). |
| 12-17 06:27 | S40 NEG64 검수 · 기록 700ccb8 | 하은이 64장을 검수해 전부 N(Y 0). 검수 CSV 해시와 KR01 판독 범위를 추론 전에 기록해 푸시(첫 푸시 a2cee5b는 한글이 깨져 UTF-8 수정본 700ccb8로 정정). / Review hash recorded before inference. |
| 12-17 06:33 | S41 NEG64·KR01 사전등록 결과 | KR01 TP0/FP0/TN2/FN6(재현율 0). NEG64 64장 중 FP 3(출처 A, 신뢰도 0.60–0.70, 꿀벌 확인). / Both evaluations match #16: no detection at the frozen threshold, plus three false alarms on bee-only images. See [results](EXPERIMENTS.md). |
| 12-17 06:46 | S42 양성 대조군 · 사후 분석 | 근접 사진 10장 중 9장이 0.55 이상으로 예측 경로 정상 확인. 임계값을 훑어도 말벌 프레임(최고 0.34)이 음성(최고 0.70)과 구분되지 않아 AUC 0.545. 사후 탐색이며 성능 수치 아님. / Pipeline verified; threshold tuning would not rescue the video condition. |
| 12-17 | NE_Next_Up_Task_Tracker.md | 연락 계획 2건과 여름 컨퍼런스 초안 구상(VS-025~027)을 등록해 미완료 과제가 23건으로 늘었다. / Added two outreach tasks and a summer conference outline, bringing the [open task count](TASKS.md) to 23. |
| 12-18 | S43 결선 발표 연습 · VespAI 협력 방향 · 침입 확산 문헌([2012](https://doi.org/10.1016/j.aspen.2011.11.004), [2021](https://doi.org/10.1016/j.aspen.2021.03.004)) | 사전 정의한 평가 규칙과 실제 벌통 영상의 한계를 쉽게 설명하고, 연구 영상 제공과 향후 활용 논의를 확정된 협력과 구분한다. 양봉 영상 제작자에게 연락했다는 사용자 보고가 있었으며 파일럿은 목표 단계다. VespAI 협력 제안은 한국의 2003년 첫 기록 이후 빠른 확산을 근거로 조기 탐지와 정착 이후 장기 관측의 상호 보완성을 강조한다. / Rehearsed clear evaluation language and distinguished support from confirmed partnerships. Beekeeper outreach reported; pilot unconfirmed. Proposed complementary early detection and post-establishment monitoring with VespAI; no outreach by the assistant. |
| 12-18 | S44 결선 암기 대본 V2 · 사용자 확정 사항 | 영한 2페이지 대본 V2를 비공개 파일로 제작했다. 사용자가 국내 연구 협력이 합의됐다고 확인했다(구체적 범위 미검증). 양봉인 파일럿은 2027년 3월 목표, VespAI 공동 행사는 여름 제안으로 유지한다. 지역별 말벌 활동 지도는 장기 고객 확장 방향이며 검증된 위험도 지도가 아니다. 실제 벌통 영상에서 탐지 실패를 명시하고 이미지 mAP50와 구분한다. / Finalized the bilingual pitch V2; research partnership reported by the user, scope unverified. Pilot and joint conference remain prospective. Regional hornet activity maps are a future offering, not validated risk maps. |
| 12-18 | S45 결선 암기 대본 V3 · 사용자 수정 · [USDA APHIS](https://www.aphis.usda.gov/plant-pests-diseases/yellow-legged-hornet) | 도입부에 유럽 확산과 2023년 미국 첫 발견을 반영하고 사용자 지정 표현을 수정했다. 파일럿 목표는 2027년 3월에서 봄까지로 조정했다. 발표에서는 등검은말벌을 yellow-legged hornet으로 통일하되 기존 학습 라벨 Asian Hornet 및 평가 규약은 바꾸지 않았다. / Refined final pitch wording and US relevance; revised the pilot target to spring 2027 (not confirmed). The presentation's species term is distinct from the historical dataset label; the evaluation protocol is unchanged. |
| 12-18 | S46 V3 리허설 시간 · 사용자 보고 | 5분 제한 대비 5분 49초를 기록했다. 681단어를 기준으로 반복되는 클로징·전환·모델 설명 위주로 약 117단어 감축(예상 약 4:49)을 제안했다. 시장 수치, 관측 지표, 대표 예시, 실제 평가 결과, 파트너와 비용·시장 확장 계획은 보존한다. 수정안 및 시간은 미확정이다. / User reported a 5:49 rehearsal against a 5:00 limit. Proposed cutting about 117 words while retaining core pitch evidence and goals; timing remains an estimate and edits await approval. |
| 12-18 | S47 결선 대본 V4 · 사용자 선택 압축 | 사용자 선택에 따라 모델 학습 소개, 출현 횟수 설명, 전환부, 클로징을 압축하고 실제 영상 시험의 한계를 한 문장에 통합했다. 약 603단어로 V3보다 78단어 감축; 기존 리허설 속도 기준 약 5:09 예상(실측 전). 나머지 파트너·시장·사례는 보존. / Applied selected edits to V4. The field-test limitation remains explicit; 603 words, estimated 5:09, awaiting another timed rehearsal. |
| 12-18 | S48 결선 발표 슬라이드 V4 · [Choi & Kwon (2015)](https://doi.org/10.5141/ecoenv.2015.038) · [MAFRA 2022 인용 연구](https://journal.bee.or.kr/_PR/view/?aidx=42350&bidx=3842) | V4 대본 순서에 맞춰 비공개 16:9 영문 슬라이드 10장 및 PDF 백업을 제작하고 렌더링·파일 무결성을 검토했다. 167회는 6개 벌통 양봉장의 하루 관측 최대치이며, 대시보드는 예시다. 이미지 mAP50 91.4%와 동결 규칙의 영상 2편 양성 표본 0/40 탐지를 구분했다. 파트너 계획과 부품원가 목표는 미확정으로 표시했다. / Built a 10-slide private V4 pitch deck and PDF backup. Checked the study and sector-statistic sources, labeled the UI illustrative, separated image benchmark and two-clip negative pilot, and distinguished goals from agreements. Timing with slides has not been measured; no new experiment or tracker changes. |
| 12-18 | S49 비용 Q&A 설계안 · [Raspberry Pi Camera Module 3](https://www.raspberrypi.com/products/camera-module-3/) · [Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) · [NVIDIA Marketplace](https://marketplace.nvidia.com/en-us/enterprise/robotics-edge/jetson-orin-nano-super-developer-kit/) | 카메라 노드와 농장 공유 AI 연산 허브를 분리하는 후보 BOM을 검토했다. 카메라 모듈 $25·Zero 2 W $15를 기준으로 저장장치·케이블·전원·외함·브래킷을 포함한 노드 비용 $77을 추정했다(구매 견적/실물 검증 전). Jetson 과거 $249 대비 현재 미국 Marketplace/FAQ $399 표기; 공유 허브 $509 가정 시 4통 $204.25/통, 8통 $140.63/통으로 추정. 멀티스트림 성능 미검증이며 $100은 노드 목표이지 전체 설치원가 확정이 아니다. / Proposed a close-focus camera node and shared local compute. Distinguish catalog prices from estimated accessories and allocated system cost; no purchase or design freeze. |
| 12-18 | S50 결선 대본 V5, 발표 자료 V4, 비용 검토 S49 / Pitch script V5, deck V4 and cost review S49 | 새 도입에 맞게 결선 발표 자료를 표지 포함 12장으로 수정하고 발표자 노트에 전환 시점을 기록했다. 편집 가능한 비공개 PPTX를 다시 열어 전 장과 노트를 확인했다. 실험 결과와 협력 상태는 그대로다. / Updated the private PowerPoint for the revised opening. Verified all 12 slides and their speaker notes. No new experiment or partnership update. |
| 12-24 (12-27 확인) | S51 Next Up Founders Prize 결선 결과 안내 / Final Round Results | Vespa Sentinel은 글로벌 결선 진출작으로 발표를 마쳤으며 최종 수상작에는 선정되지 않았다. 대회 단계는 종료되었고 기술 검증 및 후속 프로젝트 방향은 별도 검토가 필요하다. / Vespa Sentinel completed the final round as a finalist but did not receive a prize. Competition participation is complete; technical validation and the next project direction remain separate and open. |
| 12-27 | 결선 후 개발 방향에 대한 사용자 발언 / Founder’s post-competition statement | 결선 이후에도 Vespa Sentinel을 실제 제품으로 만들기 위해 개발을 이어갈 의향을 밝혔다. / The founder intends to continue developing Vespa Sentinel into a working product after the competition. |
