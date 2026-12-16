# 사전등록 부록 — 벌 전용 음성 대조군 64장 (NEG64)

작성: 2026-12-17 (예측 실행 전). 본 문서는 `PREREGISTRATION_2026-12-17.md`의 부록이며, 모델·임계값·판정 규칙은 본문과 동일하다(모델 `…--247b42`, Asian Hornet 또는 Hornet 박스 conf ≥ 0.55 → Y, 튜닝 없음).

## 1. 목적
말벌이 없는 벌통 입구 장면에서 거짓 양성(FP)이 얼마나 나오는지 확인한다. 기존 평가 영상의 N 프레임이 8장뿐이라는 약점을 보완하는 **별도 음성 대조군**이며, 영상 평가(#16, KR01)와 합산하지 않는다.

## 2. 출처 (모두 CC BY 4.0, 출처 표기 필요)
| 코드 | 출처 | 추출 규칙(고정) | 장수 |
|---|---|---|---|
| A | Sledevič, Labeled dataset for bee detection and direction estimation on beehive landing boards, Mendeley Data v6, DOI 10.17632/8gb9r2yhfc.6 — `detection/` 8개 하위 폴더 (2023-06-09 a–e, 2023-07-11 a–c, 리투아니아) | 하위 폴더별 파일명 정렬 후 균등 간격 5장 | 40 |
| B | Roboflow Universe `bees-tbdsg/bee-counting` v11 (날짜별 촬영, 2023-02~2024-06) | 8자리 날짜 12개를 균등 간격 선택, 날짜별 `sha256(시드+파일명)` 최소 1장 | 12 |
| C | Roboflow Universe `beeandpollencounting/bee_and_pollen_counting` v4 (영상별 프레임) | 영상 12개 균등 간격 선택, 영상별 같은 해시 규칙 1장 | 12 |

- 시드 문자열: `VS-NEG-2026-12-17`. 난수 없음. 스크립트: `NextSnapMedia/scripts/make_negative_sample.py` (SHA-256 `512fb3fd…cc80cc03`).
- 결과: `frames/test/NEG64/` (neg_001–064), `manifest.csv` (SHA-256 `3ab56fce587e7e7b0dd1486b072ae31cd7a10bdd9aec1618b2e24218f4f9d299`). 픽셀은 원본 그대로이며 리사이즈하지 않았다.
- 구성 확인: 64장, A 40 / B 12 / C 12, 중복 SHA-256 없음.

## 3. 사람 검수 규칙 (예측 전)
- 검수자는 각 프레임에서 **말벌·장수말벌이 보이는지만** 표시한다 (`review_template.csv`, Y/N). 모델 출력은 보지 않는다.
- 애매하면 Y로 표시하고 note에 "애매"라고 적는다 (보수적으로 제외).
- Y로 표시된 프레임은 음성 대조군에서 **제외**하고 개수를 보고한다. 대체 추출은 하지 않는다.
- 검수 완료 후 CSV의 SHA-256을 기록하고, 그 뒤에 예측을 실행한다.

## 4. 보고 규칙
- 지표: FP 개수/검수 후 장수, 출처(A/B/C)별 표. 0건이면 단측 95% 상한을 함께 적는다(Clopper-Pearson, n=64일 때 약 4.6%).
- 이 결과로 "현장 정확도"를 주장하지 않는다. 문장은 "벌만 있는 공개 이미지 N장에서 거짓 경보 K건" 수준으로 제한한다.
- 임계값 0.55는 바꾸지 않는다.

## 5. 한계 (발표·Q&A에서 먼저 말할 것)
- A는 한 양봉장(리투아니아 8개 벌통)의 두 날짜라 장면 다양성이 작다. 같은 폴더의 프레임은 서로 비슷하다.
- B에는 벌이 거의 없는 벽·문 장면이 섞여 있다(neg_041–052 일부). 이런 프레임은 어려운 음성이 아니다.
- C는 640×640 stretch + 자동 대비 전처리가 적용된 이미지라 실제 카메라 화면과 모양이 다르다.
- 훈련 데이터와의 중복 여부는 공급처 기준으로 겹침이 알려져 있지 않을 뿐, 해시로 검증하지 않았다.
- 말벌이 없다는 것은 검수자의 육안 판단이며, 원 데이터셋 라벨은 벌 전용이다.

## 6. 인용 문구(슬라이드용)
- Sledevič, T. (2024). Labeled dataset for bee detection and direction estimation on beehive landing boards. Mendeley Data, V6. doi:10.17632/8gb9r2yhfc.6 (CC BY 4.0)
- "bee counting" by bees-tbdsg, Roboflow Universe (CC BY 4.0)
- "bee_and_pollen_counting" by beeandpollencounting, Roboflow Universe (CC BY 4.0)
