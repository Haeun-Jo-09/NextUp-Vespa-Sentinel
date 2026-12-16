# 근거와 자료 위치 / Evidence guide

Drive 폴더의 등록일과 실제 사건일을 구분한다. 공개 저장소에는 파일명과 용도만 남긴다. / Original documents remain in their source locations. This index maps records to claims.

| 위치 / Location | 자료 / Record | 적용 범위 / Use |
|---|---|---|
| 프로젝트 자료 | NextUp 출품 패키지, 제출용 영문 답변, 약 2분 40초 영상 스크립트 | 초기 아이디어, 제출 기준, 발표 예시를 구분 / Concept, submission and mockups |
| 프로젝트 자료 | roboflow-v4-handoff.md | 09-30 실험 기준, 11-18 작성 / Model metrics and caveats |
| 01_Project Management | NE_Next_Up_Task_Tracker.md | 과제 대조 / Task snapshot |
| 01_Project Management | Vespa_Sentinel_Session_HANDOFF_2026-12-15.docx | 제품 결정 / Product decisions |
| 02_AI and Engineering | Vespa_Sentinel_V4_Starter.zip | 자료 목록 확인 / Archive inventory only |
| 02_AI and Engineering | Vespa_Sentinel_Hard_Negative_Research_Handoff.md | 혼동종 후보 / Lookalikes |
| 02_AI and Engineering | Vespa_Sentinel_AI_Model_Deployment.docx | 배포 설계 / Inference options |
| 03_Research and References | Vespa_Sentinel_External_Sources.md | 출처 추적 / Reference collection |
| 03_Research and References | Vespa_Sentinel_External_Sources_EN_KO.docx | 출처 추적 / Reference collection |
| 03_Research and References | Vespa Sentinel External Sources 영한 보고서 | 출처 추적 / Reference collection |
| 04_Datasets | Vespa_Sentinel_Video_Frames.zip | 자료 목록 확인 / Archive inventory only |
| 04_Datasets | Vespa_Sentinel_Merged_Dataset.zip | 12-16 두 CSV의 출처·누락 대조 / [Source index review](EXPERIMENTS.md) |
| 저장 파일 | Vespa_Sentinel_Video_Search_Handoff.md | 12-16 영상 후보 / Video leads |
| NE Next Up | 프로젝트 대화 25개 / 25 visible threads | [세션 색인](CHANGELOG.md) · 요약과 인수인계로 보완 / Partial threads supplemented by handoffs |

## 12월 제품 문서의 참고 링크 / References recorded in the December handoff

- [Rojas-Nossa 등, 방제 연구의 관측 설계·HEPIX·꿀벌 출입과 포식](https://pmc.ncbi.nlm.nih.gov/articles/PMC9825959/)
- [보호망과 전기 하프 비교 연구](https://doi.org/10.1111/jen.70039)
- [ByteTrack 원 논문](https://arxiv.org/abs/2110.06864)
- [Roboflow Cloud Streaming 발표](https://roboflow.com/blog/cloud-streaming)
- [서비스 문서](https://docs.roboflow.com/deployment/roboflow-cloud/cloud-streaming)
- [Roboflow 추적 블록 예시](https://roboflow.com/blog/retail-people-analytics-with-bytetrack)
- [NVIDIA 장치 사양](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/nano-super-developer-kit/)

외부 자료는 기존 기록에서 옮겼으며 이번 정리에서 링크의 최신 상태는 재검증하지 않았다. / These links preserve provenance and have not been independently refreshed.

## 음성 대조군 출처 / Negative-control sources (CC BY 4.0)

원본 이미지는 공개 저장소에 올리지 않는다. 표기 문구는 [NEG64 부록](PREREGISTRATION_ADDENDUM_NEG64_2026-12-17.md) §6.

- [Sledevič, Mendeley Data v6, doi:10.17632/8gb9r2yhfc.6](https://doi.org/10.17632/8gb9r2yhfc.6) — detection 폴더만 사용
- [bee counting, Roboflow Universe](https://universe.roboflow.com/bees-tbdsg/bee-counting) — 내려받은 판은 v11
- [bee_and_pollen_counting, Roboflow Universe](https://universe.roboflow.com/beeandpollencounting/bee_and_pollen_counting) — v4, 640×640 stretch·자동 대비 전처리 포함
