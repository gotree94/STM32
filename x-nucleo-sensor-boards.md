# STM32 Nucleo용 센서 확장 보드 (X-NUCLEO) 조사

> 조사일: 2026-12-13 / 출처: ST 공식 페이지, Zephyr 문서, DigiKey, RS, Mouser 등
> 가격·재고는 시점에 따라 달라질 수 있음

## 1. 개요

- X-NUCLEO는 STM32 Nucleo 보드 위에 꽂아 쓰는 ST의 확장 보드 시리즈이다.
- 센서 계열은 모두 **Arduino UNO R3 커넥터** 규격이라, 해당 커넥터가 있는 Nucleo 보드에 장착할 수 있다.
- 센서 계열은 크게 **모션·환경 MEMS(IKS)** 와 **ToF 거리 센서(53Lx)** 로 나뉜다.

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

## 5. 선택 가이드

| 목적 | 추천 |
|---|---|
| 범용 IMU·환경 센서, 센서 허브·Qvar·AI 기능 학습 | X-NUCLEO-IKS4A1 |
| 산업용 진동·자세 + 마이크 | X-NUCLEO-IKS02A1 |
| 장거리·다존 거리 감지, 제스처 | X-NUCLEO-53L8A1 |
| 근접·고정밀 거리 측정 | X-NUCLEO-53L4A* |

## 6. 미조사 항목

- MEMS 마이크 전용 보드 (MP23ABS1 아날로그 마이크 등)
- NFC / RFID, GNSS 등 다른 X-NUCLEO 센서·통신 계열
- 보드별 핀맵·점퍼 상세 설정, 예제 코드

## 7. 참고 링크

- IKS4A1: https://www.st.com/en/evaluation-tools/x-nucleo-iks4a1.html
- IKS4A1 사용자 매뉴얼 (UM3239): https://www.st.com/resource/en/user_manual/um3239-getting-started-with-the-xnucleoiks4a1-motion-mems-and-environmental-sensor-expansion-board-for-stm32-nucleo-stmicroelectronics.pdf
- IKS02A1: https://www.st.com/en/evaluation-tools/x-nucleo-iks02a1.html
- 53L8A1: https://www.st.com/en/evaluation-tools/x-nucleo-53l8a1.html
- X-CUBE-TOF1: https://www.st.com/en/embedded-software/x-cube-tof1.html
- Zephyr IKS4A1: https://docs.zephyrproject.org/latest/boards/shields/x_nucleo_iks4a1/doc/index.html
- Zephyr IKS02A1: https://docs.zephyrproject.org/latest/boards/shields/x_nucleo_iks02a1/doc/index.html
