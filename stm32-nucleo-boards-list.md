# STM32 Nucleo 보드 라인업

> 조사일: 2026-12-13
> 기준 문서: ST 데이터브리프 — Nucleo-32 (DB2638 Rev 9, 2026-04), Nucleo-64 (DB2196 Rev 23, 2026-10), Nucleo-144 (DB3171 Rev 21, 2026-10), 무선 보드는 각 제품 페이지
> 센서 확장 보드는 별도 문서(`x-nucleo-sensor-boards.md`) 참고

> ✅ = 보유, ✅? = 보유했을 가능성이 있으나 정확한 모델 확인 필요

## 0. 보유 보드 현황

입력하신 13개 항목은 고유 모델 12종입니다 (F767ZI는 이름이 두 번 나와 2개로 보임).

| 보유 목록 표기 | 대응 주문 코드 | 비고 |
|---|---|---|
| NUCLEO-F767ZI | NUCLEO-F767ZI | |
| NUCLEO-STM32F767 | NUCLEO-F767ZI | 위와 같은 모델, 2개 보유로 보임 |
| NUCLEO-H753ZI | NUCLEO-H753ZI | |
| NUCLEO-N657X0-Q | NUCLEO-N657X0-Q | |
| NUCLEO-STM32F429 | NUCLEO-F429ZI | F429 Nucleo는 ZI 한 종류뿐 |
| NUCLEO-STM32F446 | NUCLEO-F446RE 또는 F446ZE | **확인 필요** (RE=Nucleo-64, ZE=Nucleo-144) |
| NUCLEO-STM32F722 | NUCLEO-F722ZE | |
| NUCLEO-STM32F743ZI2 | NUCLEO-H743ZI2 | F743이 아니라 STM32H743 (표기 오타로 추정) |
| NUCLEO-STM32G474RE | NUCLEO-G474RE | |
| NUCLEO-STM32WB55 | NUCLEO-WB55RG | |
| NUCLEO-WL55JC1 | NUCLEO-WL55JC1 | 865~928MHz 고대역 버전 |
| NUCLEO_F103RB | NUCLEO-F103RB | |
| NUCLEO_F411RE | NUCLEO-F411RE | |

## 1. 폼팩터 개요

| 구분 | MCU 핀 수 | 확장 커넥터 | 사용자 LED/버튼 | 플래시 범위(참고) |
|---|---|---|---|---|
| **Nucleo-32** | 32핀 | Arduino Nano V3 | LED 1, 리셋 1 | 16KB ~ 256KB |
| **Nucleo-64** | 64핀 (일부 48핀 등) | Arduino Uno V3 + ST morpho | LED 1 (일부 2), 사용자 버튼 1, 리셋 1 | 32KB ~ 2MB |
| **Nucleo-144** | 144핀 (일부 BGA) | Arduino Uno V3 또는 ST Zio + ST morpho | LED 3, 사용자 버튼 1, 리셋 1 | 64KB ~ 4MB |

- 모든 보드에 **ST-LINK 디버거/프로그래머**가 내장되어 별도 프로브가 필요 없다 (Mass storage, Virtual COM port, 디버그 포트).
- 개발 도구: STM32CubeIDE, IAR Embedded Workbench, Keil MDK-ARM 등.
- 플래시 용량 열은 위키성 요약 자료를 참고한 값이므로 정확한 값은 보드별 데이터시트를 확인할 것.

## 2. 명명 규칙

`NUCLEO-XXYYZT[-P|-Q]`

| 부분 | 의미 | 예 (NUCLEO-L452RE) |
|---|---|---|
| XX | MCU 시리즈 | L4 |
| YY | 시리즈 내 제품군 | L452 |
| Z | 핀/볼 수 | K=32핀, C=48핀, R=64핀, Z=144핀, I=201핀, L=225핀, X=264핀 |
| T | 플래시 크기 | 4=16KB, 6=32KB, 8=64KB, B=128KB, C=256KB, E=512KB, G=1MB, H=1.5MB, I=2MB, J=4MB |
| -P | 외부 SMPS 버전 | |
| -Q | 내부 SMPS 버전 | |

## 3. Nucleo-32 (10종)

공통: Arduino Nano V3, Micro-AB USB(ST-LINK), LED 1개, 리셋 버튼 1개.

| 주문 코드 | 타깃 MCU | 비고 | 보유 |
|---|---|---|---|
| NUCLEO-F031K6 | STM32F031K6T6 | ST-LINK/V2-1 |  |
| NUCLEO-F042K6 | STM32F042K6T6 | ST-LINK/V2-1 |  |
| NUCLEO-F301K8 | STM32F301K8T6 | ST-LINK/V2-1 |  |
| NUCLEO-F303K8 | STM32F303K8T6 | ST-LINK/V2-1 |  |
| NUCLEO-G031K8 | STM32G031K8T6 | ST-LINK/V2-1 |  |
| NUCLEO-G431KB | STM32G431KBT6 | STLINK-V3E, 24MHz 크리스털 |  |
| NUCLEO-L011K4 | STM32L011K4T6 | ST-LINK/V2-1 |  |
| NUCLEO-L031K6 | STM32L031K6T6 | ST-LINK/V2-1 |  |
| NUCLEO-L412KB | STM32L412KBU6 | ST-LINK/V2-1 |  |
| NUCLEO-L432KC | STM32L432KCU6 | ST-LINK/V2-1 |  |

## 4. Nucleo-64 (42종, 무선 보드 제외)

공통: LQFP64 또는 LQFP48, Arduino Uno V3 + ST morpho, 32.768kHz 크리스털.

### 4.1 STM32C

| 주문 코드 | 타깃 MCU | 주요 특징 | 보유 |
|---|---|---|---|
| NUCLEO-C031C6 | STM32C031C6T6 | ST-LINK/V2-1(Micro-B), 48MHz HSE, LQFP48 |  |
| NUCLEO-C051C8 | STM32C051C8T6 | ST-LINK/V2-1(Micro-B), 48MHz HSE, LQFP48 |  |
| NUCLEO-C071RB | STM32C071RBT6 | USB FS 디바이스(Type-C), STLINK-V2EC, LED 2개, 부트 버튼, MIPI 디버그 |  |
| NUCLEO-C092RC | STM32C092RCT6 | CAN FD, STLINK-V2EC(Type-C), LED 2개, 부트 버튼, MIPI 디버그 |  |
| NUCLEO-C542RC | STM32C542RCT6 | USB SNK(FS) Type-C, CAN FD, STLINK-V3EC, MIPI, 24MHz HSE, 암호 |  |
| NUCLEO-C562RE | STM32C562RET6 | C542RC와 동일 구성 |  |

### 4.2 STM32F

| 주문 코드 | 타깃 MCU | 주요 특징 | 보유 |
|---|---|---|---|
| NUCLEO-F030R8 | STM32F030R8T6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-F070RB | STM32F070RBT6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-F072RB | STM32F072RBT6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-F091RC | STM32F091RCT6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-F103RB | STM32F103RBT6 | ST-LINK/V2-1 (Mini-B) | ✅ |
| NUCLEO-F302R8 | STM32F302R8T6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-F303RE | STM32F303RET6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-F334R8 | STM32F334R8T6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-F401RE | STM32F401RET6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-F410RB | STM32F410RBT6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-F411RE | STM32F411RET6 | ST-LINK/V2-1 (Mini-B) | ✅ |
| NUCLEO-F446RE | STM32F446RET6 | ST-LINK/V2-1 (Mini-B) | ✅? |

### 4.3 STM32G

| 주문 코드 | 타깃 MCU | 주요 특징 | 보유 |
|---|---|---|---|
| NUCLEO-G070RB | STM32G070RBT6 | ST-LINK/V2-1 (Micro-B) |  |
| NUCLEO-G071RB | STM32G071RBT6 | ST-LINK/V2-1 (Micro-B) |  |
| NUCLEO-G0B1RE | STM32G0B1RET6 | ST-LINK/V2-1 (Micro-B) |  |
| NUCLEO-G431RB | STM32G431RBT6 | STLINK-V3E (Micro-B), 24MHz HSE, MIPI 디버그 |  |
| NUCLEO-G474RE | STM32G474RET6 | STLINK-V3E (Micro-B), 24MHz HSE, MIPI 디버그 | ✅ |
| NUCLEO-G491RE | STM32G491RET6 | STLINK-V3E (Micro-B), 24MHz HSE, MIPI 디버그 |  |
| NUCLEO-G564RE | STM32G564RET3 | USB SNK(FS) Type-C, CAN FD, STLINK-V3EC, MIPI, 24MHz HSE, 암호 |  |

### 4.4 STM32H

| 주문 코드 | 타깃 MCU | 주요 특징 | 보유 |
|---|---|---|---|
| NUCLEO-H503RB | STM32H503RBT6 | USB FS 디바이스(Type-C), STLINK-V3EC, MIPI 디버그 |  |
| NUCLEO-H533RE | STM32H533RET6 | USB FS 디바이스(Type-C), STLINK-V3EC, MIPI 디버그, 암호 |  |

### 4.5 STM32L

| 주문 코드 | 타깃 MCU | 주요 특징 | 보유 |
|---|---|---|---|
| NUCLEO-L010RB | STM32L010RBT6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-L053R8 | STM32L053R8T6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-L073RZ | STM32L073RZT6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-L152RE | STM32L152RET6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-L412RB-P | STM32L412RBT6P | ST-LINK/V2-1 (Micro-B), 외부 SMPS |  |
| NUCLEO-L433RC-P | STM32L433RCT6P | ST-LINK/V2-1 (Micro-B), 외부 SMPS |  |
| NUCLEO-L452RE | STM32L452RET6 | ST-LINK/V2-1 (Mini-B) |  |
| NUCLEO-L452RE-P | STM32L452RET6P | ST-LINK/V2-1 (Micro-B), 외부 SMPS |  |
| NUCLEO-L476RG | STM32L476RGT6 | ST-LINK/V2-1 (Mini-B) |  |

### 4.6 STM32U

| 주문 코드 | 타깃 MCU | 주요 특징 | 보유 |
|---|---|---|---|
| NUCLEO-U031R8 | STM32U031R8T6 | STLINK-V2EC(Type-C), MIPI 디버그 |  |
| NUCLEO-U083RC | STM32U083RCT6 | STLINK-V2EC(Type-C), MIPI 디버그, 암호 |  |
| NUCLEO-U345RC-Q | STM32U345RCT6Q | USB SNK/UFP(FS) Type-C, STLINK-V3EC, 암호, 내부 SMPS |  |
| NUCLEO-U366RE-Q | STM32U366RET6Q | 동일 구성 |  |
| NUCLEO-U385RG-Q | STM32U385RGT6Q | 동일 구성 |  |
| NUCLEO-U545RE-Q | STM32U545RET6Q | 동일 구성 |  |

## 5. Nucleo-144 (35종)

공통: LED 3개, 사용자 버튼 1개, ST morpho, SWD. 아래 표의 "커넥터" 열은 **Zio** = ST Zio(Arduino Uno V3 포함), **Uno** = Arduino Uno V3만 제공.

| 주문 코드 | 타깃 MCU | 커넥터 | 주요 특징 | 보유 |
|---|---|---|---|---|
| NUCLEO-C5A3ZG | STM32C5A3ZGT6 | Uno | 이더넷, M.2 Key A, USB SNK(FS) Type-C, STLINK-V3EC, 암호, 부트 버튼 |  |
| NUCLEO-F207ZG | STM32F207ZGT6 | Zio | 이더넷, USB OTG FS, ST-LINK/V2-1 |  |
| NUCLEO-F303ZE | STM32F303ZET6 | Zio | USB 디바이스, ST-LINK/V2-1 |  |
| NUCLEO-F412ZG | STM32F412ZGT6 | Zio | USB OTG FS, ST-LINK/V2-1 |  |
| NUCLEO-F413ZH | STM32F413ZHT6 | Zio | USB OTG FS, ST-LINK/V2-1 |  |
| NUCLEO-F429ZI | STM32F429ZIT6 | Zio | 이더넷, USB OTG FS | ✅ |
| NUCLEO-F439ZI | STM32F439ZIT6 | Zio | 이더넷, USB OTG FS, 암호 |  |
| NUCLEO-F446ZE | STM32F446ZET6 | Zio | USB OTG FS | ✅? |
| NUCLEO-F722ZE | STM32F722ZET6 | Zio | USB OTG FS | ✅ |
| NUCLEO-F746ZG | STM32F746ZGT6 | Zio | 이더넷, USB OTG FS |  |
| NUCLEO-F756ZG | STM32F756ZGT6 | Zio | 이더넷, USB OTG FS, 암호 |  |
| NUCLEO-F767ZI | STM32F767ZIT6 | Zio | 이더넷, USB OTG FS | ✅ (2개?) |
| NUCLEO-H553ZG | STM32H553ZGT6 | Uno | 이더넷, M.2 Key A, USB SNK(FS) Type-C, STLINK-V3EC, 부트 버튼 |  |
| NUCLEO-H563ZI | STM32H563ZIT6 | Zio | 이더넷, USB SNK(FS) Type-C, STLINK-V3EC |  |
| NUCLEO-H5E5ZJ | STM32H5E5ZJT6 | Uno | 이더넷, M.2 Key A, USB SNK(HS) Type-C, STLINK-V3EC, 부트 버튼 |  |
| NUCLEO-H723ZG | STM32H723ZGT6 | Zio | 이더넷, USB OTG FS, STLINK-V3E |  |
| NUCLEO-H743ZI | STM32H743ZIT6 | Zio | 단종 대체: NUCLEO-H743ZI2로 교체됨 |  |
| NUCLEO-H743ZI2 | STM32H743ZIT6 | Zio | 이더넷, USB OTG FS, STLINK-V3E | ✅ |
| NUCLEO-H745ZI-Q | STM32H745ZIT6 | Zio | 듀얼코어, 내부 SMPS, 이더넷, STLINK-V3E |  |
| NUCLEO-H753ZI | STM32H753ZIT6 | Zio | 이더넷, 암호, STLINK-V3E | ✅ |
| NUCLEO-H755ZI-Q | STM32H755ZIT6 | Zio | 듀얼코어, 내부 SMPS, 이더넷, 암호 |  |
| NUCLEO-H7A3ZI-Q | STM32H7A3ZIT6Q | Zio | 내부 SMPS, USB OTG FS, STLINK-V3E |  |
| NUCLEO-H7P5II | STM32H7P5IIK6 | Uno | M.2 Key A, USB SNK(FS) Type-C, CAN FD, 암호, 부트 버튼, UFBGA201, 2026-10 데이터브리프에 추가 |  |
| NUCLEO-H7S3L8 | STM32H7S3L8H6 | Zio | 이더넷, USB SNK(HS) Type-C, 암호, TFBGA225 |  |
| NUCLEO-L496ZG | STM32L496ZGT6 | Zio | USB OTG FS, ST-LINK/V2-1 |  |
| NUCLEO-L496ZG-P | STM32L496ZGT6P | Zio | 외부 SMPS |  |
| NUCLEO-L4A6ZG | STM32L4A6ZGT6 | Zio | 암호 |  |
| NUCLEO-L4P5ZG | STM32L4P5ZGT6 | Zio | USB OTG FS |  |
| NUCLEO-L4R5ZI | STM32L4R5ZIT6 | Zio | USB OTG FS |  |
| NUCLEO-L4R5ZI-P | STM32L4R5ZIT6P | Zio | 외부 SMPS |  |
| NUCLEO-L552ZE-Q | STM32L552ZET6Q | Zio | 내부 SMPS, USB SNK(FS) Type-C |  |
| NUCLEO-N657X0-Q | STM32N657X0H3Q | Uno | 카메라 FPC, 이더넷, USB SNK(HS) Type-C, STLINK-V3EC, 내부 SMPS, 암호, VFBGA264 | ✅ |
| NUCLEO-U3C5ZI-Q | STM32U3C5ZIT6Q | Uno | M.2 Key A, CAN FD, USB SNK(FS) Type-C, 내부 SMPS, 암호, 부트 버튼 |  |
| NUCLEO-U575ZI-Q | STM32U575ZIT6Q | Zio | USB SNK(FS) Type-C, STLINK-V3E, 내부 SMPS |  |
| NUCLEO-U5A5ZJ-Q | STM32U5A5ZJT6Q | Zio | USB SNK(HS) Type-C, 내부 SMPS, 암호 |  |

## 6. 무선(Wireless) Nucleo-64 보드

Nucleo-64 폼팩터이며, 별도 문서로 관리된다. Arduino Uno V3와 ST morpho 커넥터를 지원한다.

| 주문 코드 | MCU | 특징 | 상태 | 보유 |
|---|---|---|---|---|
| NUCLEO-WB55RG | STM32WB55RG | BLE 5.2 + IEEE 802.15.4 (1MB 플래시, 256KB SRAM, VFQFPN68) | Active | ✅ |
| NUCLEO-WB15CC | STM32WB15CC | BLE 5.2 (320KB 플래시, 48KB SRAM, VFQFPN48) | ST 목록 등재 |  |
| NUCLEO-WBA25CE1 | STM32WBA25CE | BLE, 802.15.4(Thread/Matter/Zigbee), SMPS, USB Type-C | Active |  |
| NUCLEO-WBA52CG | STM32WBA52CG | BLE, 1MB 플래시, 128KB SRAM, USB Micro-B | **NRND** (신규 설계 비권장) |  |
| NUCLEO-WBA55CG | STM32WBA55CG | BLE + 802.15.4, 1MB 플래시, 128KB SRAM, USB Type-C | Active |  |
| NUCLEO-WBA65RI | STM32WBA65RI | BLE + 802.15.4, 2MB 플래시, 512KB SRAM, USB Type-C | Active |  |
| NUCLEO-WB09KE | STM32WB09KE | SMPS 포함 | ST 목록 등재 |  |
| NUCLEO-WB07CC | STM32WB07CC | Nucleo-64, Arduino + morpho | ST 목록 등재 |  |
| NUCLEO-WB05KZ | STM32WB05KZ | Nucleo-64, Arduino + morpho | ST 목록 등재 |  |
| NUCLEO-WL55JC1 | STM32WL55JC | LoRa 등 서브-GHz, **고대역 865~928MHz** (868/915/923MHz), SMPS | Active | ✅ |
| NUCLEO-WL55JC2 | STM32WL55JC | LoRa 등 서브-GHz, **저대역 433~510MHz** (433/470~510MHz), SMPS | Active |  |
| NUCLEO-WL33CC1 | STM32WL33CC | 서브-GHz, 868/915MHz | ST 목록 등재 |  |
| NUCLEO-WL33CC2 | STM32WL33CC | 서브-GHz, 433MHz | ST 목록 등재 |  |
| NUCLEO-WL3RKB1 | STM32WL3RKB | 서브-GHz, 868/915MHz | ST 목록 등재 |  |
| NUCLEO-WL3RKB2 | STM32WL3RKB | 서브-GHz, 413/479MHz | ST 목록 등재 |  |

참고: WBA 계열 보드에는 PCB 안테나, 사용자 LED 3개, 사용자 버튼 3개 + 리셋 1개가 있다.

## 7. 선택 가이드

| 목적 | 후보 |
|---|---|
| 입문·교육, 자료 풍부 | NUCLEO-F401RE, F411RE, F446RE, L476RG |
| 초소형·저비용 프로토타입 | Nucleo-32 (G031K8, L432KC 등) |
| 모터 제어·아날로그 | NUCLEO-G474RE, G431RB |
| 초저전력 | NUCLEO-L4xx, U5xx, U3xx 및 -P/-Q SMPS 버전 |
| 이더넷·고성능·RTOS | NUCLEO-H563ZI, H723ZG, H743ZI2, F767ZI |
| 듀얼코어 | NUCLEO-H745ZI-Q, H755ZI-Q |
| BLE / Thread / Matter | NUCLEO-WBA55CG, WBA65RI, WB55RG |
| 엣지 AI(NPU)·카메라 | NUCLEO-N657X0-Q |
| 최신 보안·Type-C ST-LINK | NUCLEO-C562RE, U385RG-Q, H5E5ZJ |

## 8. 유의사항

- 이 문서는 ST 데이터브리프의 최신 판본 기준이며, 신제품 추가와 단종은 계속 이어진다. 구매 전 ST 제품 페이지의 상태(Active / NRND)를 확인할 것.
- 일부 보드 사양은 같은 시리즈 안에서도 USB 커넥터(Mini-B, Micro-B, Type-C)와 ST-LINK 버전이 다르므로 케이블을 확인할 것.
- 일부 "U" 마킹 MCU를 쓰는 보드는 상용 스택 번들용이며 별도 판매되지 않는다.
- 폼팩터별 플래시 범위는 보조 자료 기준이다.
- 무선 보드 중 WB05KZ, WB07CC, WB09KE, WB15CC, WL33/WL3R 계열은 ST 제품 목록의 한 줄 설명만 확인했고 상세 사양은 확인하지 못했다.
- WL55JC1과 JC2는 같은 MCU지만 RF 하드웨어 대역이 다르다. 반대 대역에서도 동작은 하나 출력이 크게 떨어질 수 있다 (ST 커뮤니티 답변 기준 20dB 이상 감쇠).

## 9. 시중 판매 목록 대조

사용자가 제공한 판매 목록 41개 항목을 ST 공식 자료와 맞춰 본 결과이다.

### 9.1 분류 요약

| 분류 | 개수 | 내용 |
|---|---|---|
| Nucleo가 아닌 평가·어댑터 보드 | 3 | STEVAL-MKI221V1, EVL62XX-MAIN, EVL6207-PLUG |
| STM8 Nucleo | 1 | NUCLEO-8S208RB |
| STM32 Nucleo-32 | 3 | F303K8, L031K6, L432KC |
| STM32 Nucleo-64 | 22 | 무선 WL55JC2 1종 포함 |
| STM32 Nucleo-144 | 12 | |

### 9.2 Nucleo가 아닌 항목

| 항목 | 정체 | 상태 |
|---|---|---|
| STEVAL-MKI221V1 | LSM6DSO32X 6축 IMU용 어댑터 보드. 표준 DIL24 소켓에 꽂으며 X-NUCLEO-IKS4A1·IKS02A1(및 IKS01A2/A3)에 장착 가능 | ST 목록 Active, eStore 약 $16.98 |
| EVL62XX-MAIN | L62xx 계열 듀얼 브러시 DC·스테퍼 모터 드라이버 평가용 메인 보드, Arduino UNO R3 호환. 단독으로는 못 쓰고 PLUG 보드가 필요하다 | Active |
| EVL6207-PLUG | L6207용 플러그인 보드. EVL62XX-MAIN에 장착. 같은 계열로 EVL6205/6206/6208/6225~6228-PLUG가 있다. 위 두 개는 한 세트로 구매해야 한다 | Active, eStore 약 $24.83 |

- 모터 구동 용량: L6205~L6208 사용 시 상 전류 최대 2.8A rms, L6225~L6228 사용 시 1.4A rms.
- 센서 확장 보드 문서(`x-nucleo-sensor-boards.md`)의 IKS4A1/IKS02A1과 연결되는 부속품이 STEVAL-MKI221V1이다.

### 9.3 NUCLEO-8S208RB (STM8)

- STM32가 아니라 8비트 STM8S208RBT6(128KB 플래시, 24MHz)를 쓰는 Nucleo-64 보드이다. STM8 Nucleo는 이 보드와 NUCLEO-8L152R8 두 종류이다.
- ST 제품 페이지의 마케팅 상태는 **NRND**(신규 설계 비권장, 기존 양산 지원용)이다. 일부 유통사는 Active로 표기하며 납기가 길다.
- Arduino Uno V3 + ST morpho, ST-LINK/V2-1(SWIM 커넥터) 구성이다.

### 9.4 판매 목록의 표기 오류 3건

| 판매 목록 표기 | 실제 |
|---|---|
| NUCLEO-H7A3ZI-Q "Nucleo-32" | **Nucleo-144** |
| NUCLEO-L053R8 "Nucleo-144" | **Nucleo-64** |
| NUCLEO-F072RB "Nucleo-144" | **Nucleo-64** |

이 외 STM32 Nucleo 항목의 폼팩터 표기는 ST 자료와 일치한다. NUCLEO-L432KC와 L4R5ZI-P의 "(175-0683)" 같은 번호는 판매처 자체 코드로 보인다.

### 9.5 "이전 버전" 여부

- 판매 목록 STM32 Nucleo 37종 중 ST 데이터브리프로 확인되는 36종(WL55JC2 제외)은 데이터브리프 개정 이력상 모두 **2014~2020년경에 추가된 보드**이다. 2021년 이후 보드(C·H5·U 시리즈, N6, H7S/H7P 등)는 목록에 하나도 없다.
- ST-LINK 세대: STLINK-V3E 탑재는 **G474RE, H723ZG, H7A3ZI-Q 3종**뿐이고, 나머지 33종은 ST-LINK/V2-1이다.
- 구형 Nucleo-64(F0·F3·F4·L0·L1·L4 일부)는 USB Mini-B, 일부는 Micro-B 커넥터를 쓴다.
- ST가 공식적으로 "대체됨"으로 표시한 것은 NUCLEO-H743ZI → H743ZI2이다 (판매 목록에는 없음). NRND는 8S208RB와 WBA52CG이다.
- 판매 목록의 STM32 보드 대부분은 ST 공식 제품 목록에 현재도 등재되어 있다. 단, 재고품이 구 PCB 리비전일 수 있는지는 목록만으로 알 수 없고, 보드 스티커의 `MBxxxx-Variant-yzz`로 확인해야 한다.

### 9.6 판매 목록에 없는 ST 보드 (더 많은 부분)

ST 데이터브리프 기준 STM32 Nucleo-32/64/144는 87종(10+42+35)이고, 무선 보드 약 15종과 STM8 2종, 팩 제품이 더 있다. 판매 목록은 이 중 약 3분의 1을 덮는다.

| 폼팩터 | 판매 목록에 없는 보드 |
|---|---|
| Nucleo-32 (7종) | F031K6, F042K6, F301K8, G031K8, G431KB, L011K4, L412KB |
| Nucleo-64 (21종) | C031C6, C051C8, C071RB, C092RC, C542RC, C562RE, F030R8, F103RB, F411RE, G431RB, G491RE, G564RE, H503RB, H533RE, L452RE-P, U031R8, U083RC, U345RC-Q, U366RE-Q, U385RG-Q, U545RE-Q |
| Nucleo-144 (23종) | C5A3ZG, F412ZG, F429ZI, F722ZE, F746ZG, F767ZI, H553ZG, H563ZI, H5E5ZJ, H743ZI(구), H743ZI2, H745ZI-Q, H753ZI, H755ZI-Q, H7P5II, H7S3L8, L496ZG, L4A6ZG, L4P5ZG, N657X0-Q, U3C5ZI-Q, U575ZI-Q, U5A5ZJ-Q |
| 무선 | WB55RG, WB15CC, WB05KZ, WB07CC, WB09KE, WBA25CE1, WBA52CG, WBA55CG, WBA65RI, WL55JC1, WL33CC1/CC2, WL3RKB1/2 |

- 최신 세대(C5, H5, U3/U5, N6, H7S/H7P)와 무선 보드가 통째로 빠져 있다.
- 참고로 ST 제품 페이지에서 가져온 목록은 93항목이었으나, 데이터브리프에 있는 H743ZI2, F429ZI, F746ZG, L496ZG 등이 빠져 있어 웹 목록 자체가 일부만 보여 준 것으로 보인다. 목록에 없다고 해서 단종으로 판단하면 안 된다.

### 9.7 보유 보드와 겹치는 항목

| 판매 목록 항목 | 보유 상태 |
|---|---|
| NUCLEO-G474RE | 이미 보유 |
| NUCLEO-F446RE / F446ZE | 보유한 F446이 어느 쪽인지 확인 필요 |
| NUCLEO-WL55JC2 | JC1 보유. JC2는 433~510MHz용 저대역 버전이라 대역이 다르다 |

- 920MHz대 LoRa(한국 대역으로 알고 있음)를 쓸 계획이면 JC1(865~928MHz)이 맞는 대역이다. JC2는 고대역에서 출력이 크게 감쇠한다는 ST 커뮤니티 답변이 있다.

## 10. 참고 자료

- ST Nucleo 보드 목록: https://www.st.com/en/evaluation-tools/stm32-nucleo-boards.html
- Nucleo-64 데이터브리프 (DB2196): https://www.st.com/resource/en/data_brief/nucleo-g564re.pdf
- Nucleo-144 데이터브리프 (DB3171): https://www.st.com/resource/en/data_brief/nucleo-h5e5zj.pdf
- Nucleo-32 데이터브리프 (DB2638): https://www.st.com.cn/resource/en/data_brief/nucleo-l412kb.pdf
- STM32WBA Nucleo: https://www.st.com/en/evaluation-tools/nucleo-wba55cg.html
- STM32WB Nucleo: https://st.com/en/evaluation-tools/nucleo-wb55rg.html
- NUCLEO-WL55JC1/JC2: https://www.st.com/en/evaluation-tools/nucleo-wl55jc.html
- NUCLEO-8S208RB: https://www.st.com/en/evaluation-tools/nucleo-8s208rb.html
- EVL62XX-MAIN: https://st.com/en/evaluation-tools/evl62xx-main.html
- STEVAL-MKI221V1: https://www.st.com/en/evaluation-tools/steval-mki221v1.html
