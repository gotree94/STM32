# STM32 Nucleo용 센서 확장 보드 (X-NUCLEO) 조사

> 조사일: 2026-12-13 / 출처: ST 공식 페이지, Zephyr 문서, DigiKey, RS, Mouser 등
> 가격·재고는 시점에 따라 달라질 수 있음

## 1. 개요

- X-NUCLEO는 STM32 Nucleo 보드 위에 꽂아 쓰는 ST의 확장 보드 시리즈이다.
- 센서 계열은 모두 **Arduino UNO R3 커넥터** 규격이라, 해당 커넥터가 있는 Nucleo 보드에 장착할 수 있다.
- 센서 계열은 크게 **모션·환경 MEMS(IKS)** 와 **ToF 거리 센서(53Lx)** 로 나뉜다.
- 센서 1종씩 평가하는 **DIL24 어댑터 보드(STEVAL-MKI 계열)** 는 5장에 따로 정리했다.

## 2. 모션·환경 MEMS 계열 (IKS)

### 2.1 X-NUCLEO-IKS4A1 (현행 주력)

| 항목 | 내용 |
|---|---|
| 구성 | 메인 보드(X-NUCLEO-IQS4A1) + 분리형 애드온 보드 STEVAL-MKE001A (Qvar 스와이프 전극) |
| 센서 | LSM6DSO16IS, LSM6DSV16X (6축 IMU), LIS2DUXS12 (가속도), LIS2MDL (지자기), LPS22DF (기압), SHT40AD1B (습도·온도), STTS22H (온도) |
| 주요 기능 | 센서 허브 2종(LSM6DSO16IS, LSM6DSV16X), 카메라 모듈 연동, Qvar 터치/스와이프 제스처 |
| 확장 | DIL 24핀 소켓으로 외부 MEMS 어댑터·센서 추가 |
| 인터페이스 | MCU와 I²C, DIL24에 꽂은 외부 센서는 SPI |
| 모드 | J4/J5 점퍼로 5가지 동작 모드 선택 (Standard, SHUB1, SHUB2 등) |
| 전원 | 센서별 전원 분리 → 센서별 소비전류 측정 가능 |
| 소프트웨어 | X-CUBE-MEMS1 (STM32Cube), Arduino, Zephyr 지원 |
| 참고 가격 | DigiKey 표기 약 $34.97 (시점 변동 가능) |

Zephyr에는 Standard / SHUB1 / SHUB2 세 가지 DT 오버레이와 샘플 앱이 있다.

### 2.2 X-NUCLEO-IKS02A1 (산업용)

| 항목 | 내용 |
|---|---|
| 센서 | ISM330DHCX (가속도+자이로), IIS2MDC (지자기 ±50 gauss), IIS2DLPC (저전력 가속도), IMP34DT05 (디지털 MEMS 마이크) |
| 기능 | ISM330DHCX의 I²C 센서 허브, DIL 24핀 소켓 (I²C/SPI) |
| 모드 | JP7/JP8 점퍼로 Standard / SensorHub 전환 |
| 버스 | IIS2DLPC·ISM330DHCX는 I2C2, IIS2MDC는 I2C1 |
| 상태 | 양산 중 (Active) |
| Zephyr 샘플 | Standard, SensorHub, MEMS 마이크 |

### 2.3 기타
- X-NUCLEO-IKS01A3 등 이전 세대 보드도 존재한다 (이번 조사에서 상세 사양은 미확인).

## 3. ToF(거리) 센서 계열 (53Lx)

| 보드 | 센서 | 특징 | 상태 |
|---|---|---|---|
| X-NUCLEO-53L8A1 | VL53L8CX / VL53L8CH | 8x8 멀티존, 저전력, 최대 약 400cm, 히스토그램 기반, CH는 AI 지원형 | Active |
| X-NUCLEO-53L7A1 | VL53L7CX | 8x8 멀티존, 90° 시야각 | Active |
| X-NUCLEO-53L4A1 | VL53L4CD | 고정밀 근접 ToF | Active |
| X-NUCLEO-53L4A2 | VL53L4CX | 확장 거리 측정 | Active |
| X-NUCLEO-53L4A3 | VL53L4ED | 고정밀 근접, 확장 온도 범위 | Active |
| X-NUCLEO-53L9A1 | VL53L9CX | 신형 | Preview |
| X-NUCLEO-53L1A2, 53L3A2, 53L5A1 | VL53L1 / L3CX / L5CX | X-CUBE-TOF1 지원 목록에 포함 | - |

- **X-NUCLEO-53L8A1** 은 커버 글라스 홀더와 0.25 / 0.5 / 1mm 스페이서가 포함되어 에어갭 영향을 시험해 볼 수 있다.
- 패키지: **P-NUCLEO-53L8A1** (보드 + NUCLEO-F401RE 묶음), 브레이크아웃 **SATEL-VL53L8**, **SATEL-VL53L7** 등.
- 소프트웨어: **X-CUBE-TOF1** (VL53L1 ~ VL53L8CX 지원).

## 4. 소프트웨어 / 개발 환경

| 패키지 | 용도 |
|---|---|
| X-CUBE-MEMS1 | MEMS 센서 드라이버·예제, 온도/습도/기압/모션 데이터 수집 |
| X-CUBE-TOF1 | ToF 센서 드라이버·예제, 데이터 로깅·재생(.csv) GUI 연동 |
| Zephyr shields | IKS4A1, IKS02A1용 오버레이 및 샘플 |

## 5. DIL24 어댑터·평가 보드 (STEVAL-MKI 계열)

> 조사일: 2026-12-13 / 출처: ST MEMS 모션 센서 평가 보드 목록, 각 제품 페이지, RS·Mouser 상품 설명
> 상태(Active/NRND)는 STEVAL-MKI105V1, MKI174V1, MKI221V1만 직접 확인했다. 나머지는 ST 목록에 등재되어 있다는 뜻이며 현재 양산 상태는 제품 페이지에서 확인할 것.

### 5.1 개요

- STEVAL-MKI 어댑터 보드는 센서 1종의 핀 전체를 **표준 DIL24 소켓 규격**으로 빼낸 소형 보드다. VDD 디커플링 커패시터가 실장되어 있어 바로 쓸 수 있다.
- 어댑터 핀맵이 서로 호환되므로 보드 설계를 바꾸지 않고 센서를 갈아 끼우며 비교 평가할 수 있다.
- 연결 대상은 두 가지다.
  - **전문가용 마더보드 STEVAL-MKI109D / MKI109V3 / MKI109V2**: MCU가 센서와 PC 사이를 연결하고, PC에서 Unico GUI로 설정·측정한다.
  - **X-NUCLEO-IKS4A1, IKS02A1의 DIL24 소켓**: STEVAL-MKI221V1은 ST가 IKS4A1·IKS02A1 호환을 명시했고, Mouser 설명에는 IKS01A2·IKS01A3도 나온다. 다른 어댑터도 소켓 규격은 같지만, Nucleo에서 구동하려면 해당 센서 드라이버가 필요하다.
- 이름 규칙: `STEVAL-MKIxxxV1`은 구형 어댑터, 최근 어댑터는 `...A`(예: MKI239A), 어댑터와 부가 보드를 묶은 제품은 `...KA` 또는 `...V1K` 키트로 나온다.

### 5.2 요청하신 두 보드

| 보드 | 센서 | 내용 | 상태 |
|---|---|---|---|
| STEVAL-MKI105V1 | LIS3DH (3축 가속도) | DIL24 어댑터. 센서 전체 핀아웃과 VDD 디커플링 커패시터 실장. STEVAL-MKI109V2·V3 마더보드 지원 | Active (양산) |
| STEVAL-MKI174V1 | LIS2DS12 (초저전력 3축 가속도) | DIL24 어댑터. ±2/±4/±8/±16g, 자유낙하·웨이크업·단일/이중 탭 검출. STEVAL-MKI109V3 지원 | **NRND** (eStore 약 $16.83) |

두 보드 모두 **6축이 아니라 3축 가속도 센서**용이다. IKS 보드 소켓과의 호환은 ST가 이 두 보드에 대해서는 명시하지 않았다.

### 5.3 6축 IMU (가속도+자이로) 어댑터

| 센서 | 보드 | 비고 |
|---|---|---|
| LSM6DS3 | STEVAL-MKI160V1 | |
| LSM6DS3H | STEVAL-MKI176V1 | 소비전류 0.85mA(콤보 노멀) / 1.1mA(콤보 고성능) |
| LSM6DSL | STEVAL-MKI178V1, MKI178V2 | |
| LSM6DSM | STEVAL-MKI189V1 | |
| ISM330DLC | STEVAL-MKI182V1, MKI182V2 | |
| LSM6DSO | STEVAL-MKI196V1 | |
| LSM6DSOX | STEVAL-MKI197V1 | |
| LSM6DSOX + LIS2MDL | STEVAL-MKI217V1 | 센서 허브 모드 어댑터 |
| LSM6DSR / LSM6DSRX | STEVAL-MKI194V1 / MKI195V1 | |
| LSM6DSO32 | STEVAL-MKI215V1 | |
| LSM6DSO32X | STEVAL-MKI221V1 | IKS4A1·IKS02A1 호환 명시 |
| LSM6DSO16IS | STEVAL-MKI229A | **IKS4A1에 탑재된 센서** |
| ISM330DHCX | STEVAL-MKI207V1 (키트 MKI210V2K) | **IKS02A1에 탑재된 센서** |
| LSM6DSV | STEVAL-MKI239A | |
| LSM6DSV16X | 단독 어댑터는 못 찾음, 키트 STEVAL-MKI227KA (QVAR) | **IKS4A1에 탑재된 센서** |
| LSM6DSV32X | STEVAL-MKI240KA (QVAR 키트) | |
| LSM6DSV80X / LSM6DSV320X / LSM6DSK320X | STEVAL-MKI247A / MKI251A / MKI257A | 이름의 80·320으로 보아 고-g 가속도 탑재 계열로 보임 (사양 미확인) |
| LSM6DSV16B | STEVAL-MKI241KA | 골전도(bone conduction) 기능 |
| LSM6DSV16BX | STEVAL-MKI237KA (QVAR+골전도), MKI234KA (UI+골전도 모듈) | |
| ISM330IS / ISM330ISN | STEVAL-MKI230KA / MKI233KA | ISM330ISN은 ISPU 탑재, NanoEdge.AI Studio 사용 가능 |
| ISM330BX | STEVAL-MKI245KA | 광대역·저잡음 가속도, 센서 퓨전·AI, 산업용 |
| ISM6HG256X / ISM6HGK256X | STEVAL-MKI248KA / MKI258KA | 저-g와 고-g 가속도를 동시에 검출하는 IMU |
| ASM330LHH / LHHX / LHHXG1 / LHHG1 | STEVAL-MKI193V1 / MKI212V1 / MKI243A / MKI254A | 차량용(ASM) 6축 |
| 2×ASM330LHB / 2×ASM330LHBG1 | STEVAL-MKI236A / MKI244A | 센서 2개 탑재 보드 |
| LSM330DLC / LSM330D | STEVAL-MKI122V1 / MKI123V1 | 구형 가속도+자이로 조합 |

### 5.4 지자기(자기장) 센서·전자나침반·9축

| 구분 | 센서 | 보드 | 비고 |
|---|---|---|---|
| 지자기 단독 | LIS2MDL | STEVAL-MKI181V1 | **IKS4A1에 탑재된 센서** |
| | IIS2MDC | STEVAL-MKI185V1 | **IKS02A1에 탑재된 센서**, 산업용 |
| | LIS3MDL | STEVAL-MKI137V1 | |
| 가속도+지자기 (전자나침반) | LSM303AGR | STEVAL-MKI172V1 | |
| | LSM303AH | STEVAL-MKI173V1 | |
| | LSM303D | STEVAL-MKI133V1 | |
| | LSM303DLHC | STEVAL-MKI106V1 | |
| | ISM303DAC | STEVAL-MKI184V1 | 산업용 |
| 9축 (가속도+자이로+지자기) | LSM9DS1 | STEVAL-MKI159V1 | |
| | LSM9DS0 | STEVAL-MKI154V1 | MKI109V2 호환 |
| 6축+지자기 센서 허브 | LSM6DSOX + LIS2MDL | STEVAL-MKI217V1 | |
| 자기 스위치 | NMH1000 | STEVAL-MKI259KA (키트), FRDMSTBI-NMH1000 (쉴드) | 지자기 센서와는 다른 자기 **스위치** |

### 5.5 3축 가속도 어댑터

| 구분 | 센서 → 보드 |
|---|---|
| 범용·저전력 | LIS3DH → MKI105V1, LIS2DH12 → MKI151V1, IIS2DH → MKI168V1, LIS2DE12 → MKI175V1, LIS2DS12 → MKI174V1 (NRND), LIS2HH12 → MKI164V1, LIS3DSH → MKI134V1 |
| 신형 저전력 | LIS2DW12 → MKI179V1, LIS2DTW12 → MKI190V1, IIS2DLPC → MKI191V1 (**IKS02A1 탑재**), LIS2DU12 → MKI222V1, LIS2DUX12 → MKI238A, MIS2DU12 → MKI255A, LIS2DUXS12 → 키트 MKI235KA (QVAR, **IKS4A1 탑재**), IIS2DULPX → 키트 MKI246KA |
| 차량용 | AIS328DQ → MKI110V1, AIS3624DQ → MKI158V1, AIS2IH → MKI218V1, AIS25BA → 키트 MKI226KA |
| 고-g 등 | H3LIS331DL → MKI153V1, H3LIS100DL → MKI166V1, H3LIS200DL → MKI167V1, IIS328DQ → MKI170V1, LIS331DLH → MKI089V1 |
| 진동·경사 | IIS3DWB → 키트 MKI208V1K, IIS3DWBG1 → 키트 MKI252KA, IIS3DWB10IS(ISPU) → 키트 MKI253KA, IIS3DHHC → MKI186V1 (경사계 키트 MKI216V1K), IIS2ICLX → 경사계 키트 MKI209V1K |

### 5.6 자이로(3축) 어댑터

L3GD20 → MKI107V2, L3GD20H → MKI136V1, A3G4250D → MKI125V1, I3G4250D → MKI169V1. L3GD20 기반 초안정 3축 자이로 보드 STEVAL-MKI127V1도 있다.

### 5.7 압력·온도·기타

| 구분 | 내용 |
|---|---|
| 압력 어댑터 | LPS22HB → STEVAL-MET001V1, LPS22HH → MKI192V1, LPS25H → MKI142V1, LPS25HB → MKI165V1, LPS33HW → MKI183V1, LPS33K → MKI214V1, LPS35HW → MKI177V1, LPS27HHW → MKI213V1, LPS27HHTW → MKI220V1, LPS28DFW → MKI225A, LPS27DEWO → MKI256A |
| 압력 키트 | ILPS28QSW(QVAR) → MKI223V1K, ILPS22QS(QVAR) → MKI228KA, 배터리 압력 모니터 NBP8FD4S → MKI260KA |
| 온도 | STTS751 프로브 키트 → MKI198V1K, STTS22H 프로브 키트 → MKI200V1K (**STTS22H는 IKS4A1 탑재**), STHS34PF80(적외선) → MKI231KA |
| 생체신호 | ST1VAFE6AX → MKI242A(어댑터)·MKI249KA(키트), ST1VAFE3BX → MKI250KA |
| 마이크 | X-NUCLEO-CCA02M1 (MP34DT01-M), X-NUCLEO-CCA02M2 (MP34DT06J) — 둘 다 STM32 Nucleo용 디지털 MEMS 마이크 확장 보드. STEVAL-MIC005V1 (MP23DB02MM), STEVAL-MIC008A (MP23DB01HP 2개, STM32H7 Discovery용) |
| 타사 센서용 어댑터로 보이는 항목 | FXLS8961AF·8964AF·8967AF·8971CF·8974CF → MKI261A~MKI265A, FXPS7250DS4S/DI4S → MKI267A/MKI266A. 출처 표기가 없어 제조사는 확인하지 못했다 |

### 5.8 마더보드·다센서 키트

| 제품 | 설명 |
|---|---|
| STEVAL-MKI109D | 모든 ST MEMS 센서에 대응하는 프로페셔널 평가용 마더보드 (이전 세대 MKI109V3, V2) |
| STEVAL-MKSBOX1V1 / STEVAL-MKBOXPRO | SensorTile.box / SensorTile.box PRO, 무선 다센서 IoT 개발 키트 |
| STEVAL-MKIT01V1·V2 / MKIT02V1 / MKIT03V1 / MKIT04KA | MEMS 센서 샘플 키트 (일반 / 산업용 / 환경 / 3세대: LIS2DUXS12, LPS22DF, LSM6DSV16X) |
| STDES-MKI128V7 / STREF-MKI128V6 | Smart MEMS 멀티센서 모듈 |

## 6. 선택 가이드

| 목적 | 추천 |
|---|---|
| 범용 IMU·환경 센서, 센서 허브·Qvar·AI 기능 학습 | X-NUCLEO-IKS4A1 |
| 산업용 진동·자세 + 마이크 | X-NUCLEO-IKS02A1 |
| 장거리·다존 거리 감지, 제스처 | X-NUCLEO-53L8A1 |
| 근접·고정밀 거리 측정 | X-NUCLEO-53L4A* |
| 센서 1종만 갈아 끼우며 비교 평가 | IKS4A1/IKS02A1 DIL24 소켓 + STEVAL-MKI 어댑터 (또는 MKI109D 마더보드) |
| 6축 IMU 단독 평가 | STEVAL-MKI229A(LSM6DSO16IS), MKI207V1(ISM330DHCX), MKI221V1(LSM6DSO32X) 등 |
| 지자기 센서 단독 평가 | STEVAL-MKI181V1(LIS2MDL), MKI185V1(IIS2MDC), MKI137V1(LIS3MDL) |

## 7. 미조사 항목

- MEMS 마이크 보드의 상세 사양 (CCA02M1/M2는 이름과 탑재 마이크만 확인, MP23ABS1 아날로그 마이크 보드 등)
- NFC / RFID, GNSS 등 다른 X-NUCLEO 센서·통신 계열
- 보드별 핀맵·점퍼 상세 설정, 예제 코드
- STEVAL-MKI 어댑터 개별 보드의 현재 양산 상태와 센서 사양 (MKI105V1, MKI174V1, MKI221V1 외에는 목록 등재만 확인)
- IKS4A1/IKS02A1 소켓에서 각 어댑터를 실제로 구동할 때 필요한 드라이버·설정

## 8. 참고 링크

- IKS4A1: https://www.st.com/en/evaluation-tools/x-nucleo-iks4a1.html
- IKS4A1 사용자 매뉴얼 (UM3239): https://www.st.com/resource/en/user_manual/um3239-getting-started-with-the-xnucleoiks4a1-motion-mems-and-environmental-sensor-expansion-board-for-stm32-nucleo-stmicroelectronics.pdf
- IKS02A1: https://www.st.com/en/evaluation-tools/x-nucleo-iks02a1.html
- 53L8A1: https://www.st.com/en/evaluation-tools/x-nucleo-53l8a1.html
- X-CUBE-TOF1: https://www.st.com/en/embedded-software/x-cube-tof1.html
- Zephyr IKS4A1: https://docs.zephyrproject.org/latest/boards/shields/x_nucleo_iks4a1/doc/index.html
- Zephyr IKS02A1: https://docs.zephyrproject.org/latest/boards/shields/x_nucleo_iks02a1/doc/index.html
- STEVAL-MKI105V1: https://www.st.com/en/evaluation-tools/steval-mki105v1.html
- STEVAL-MKI174V1: https://www.st.com/en/evaluation-tools/steval-mki174v1.html
- STEVAL-MKI221V1: https://www.st.com/en/evaluation-tools/steval-mki221v1.html
- ST MEMS 모션 센서 평가 보드 전체 목록: https://www.st.com/en/evaluation-tools/mems-and-sensors-eval-boards/products.html
