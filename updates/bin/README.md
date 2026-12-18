# OTG 모델별 테스트 이미지

**파일 다운로드, 슬롯 저장 및 비교 시험용입니다. 운용 중인 보드에 기록하면 기존 프로그램이 지워집니다.**
모두 합성 데이터입니다. 제품 기능이나 주변장치를 구동하는 펌웨어로 사용할 수 없습니다. TC801은 파일 처리 시험용 패턴입니다.

OTG에서 GitHub 목록을 새로 고치고 TEST_ONLY 파일을 불러온 뒤 파일명에 맞춰 기록할 MCU를 직접 선택합니다. 파일 확인만 하려면 기록 버튼을 누르지 마세요.

BIN은 전체 이미지입니다. HEX에서 생략한 주소는 다운로드기가 MC96 모델에서 00, 나머지 모델에서 FF로 채웁니다. 각 512바이트 블록과 마지막 주소에 시험 데이터가 있습니다. CRC32는 BIN 기준입니다. [SHA-256 목록](../SHA256SUMS.txt)

| 모델 | KiB | CRC32 | 다운로드 |
|---|---:|---|---|
| A31T214 | 128 | AB58B54E | [BIN](TEST_ONLY_A31T214_v1.bin) · [HEX](../TEST_ONLY_A31T214_v1.hex) |
| AT32F415RBT7-7 | 128 | B3207C49 | [BIN](TEST_ONLY_AT32F415RBT7-7_v1.bin) · [HEX](../TEST_ONLY_AT32F415RBT7-7_v1.hex) |
| AT32L021C8T7 | 64 | 77ADCE23 | [BIN](TEST_ONLY_AT32L021C8T7_v1.bin) · [HEX](../TEST_ONLY_AT32L021C8T7_v1.hex) |
| AT32F425R8T7-7 | 64 | 5BDD6A07 | [BIN](TEST_ONLY_AT32F425R8T7-7_v1.bin) · [HEX](../TEST_ONLY_AT32F425R8T7-7_v1.hex) |
| MC96F6432A | 32 | DBA4B186 | [BIN](TEST_ONLY_MC96F6432A_v1.bin) · [HEX](../TEST_ONLY_MC96F6432A_v1.hex) |
| MC96F6332A | 32 | 13F1CD8D | [BIN](TEST_ONLY_MC96F6332A_v1.bin) · [HEX](../TEST_ONLY_MC96F6332A_v1.hex) |
| TC801 | 38 | 34687982 | [BIN](TEST_ONLY_TC801_v1.bin) · [HEX](../TEST_ONLY_TC801_v1.hex) |
| MC96F7864S | 64 | 7D697B80 | [BIN](TEST_ONLY_MC96F7864S_v1.bin) · [HEX](../TEST_ONLY_MC96F7864S_v1.hex) |
