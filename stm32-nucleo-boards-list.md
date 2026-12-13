# STM32 Nucleo 보드 라인업

> 조사일: 2026-12-13
> 기준 문서: ST 데이터브리프 — Nucleo-32 (DB2638 Rev 9, 2026-04), Nucleo-64 (DB2196 Rev 23, 2026-10), Nucleo-144 (DB3171 Rev 21, 2026-10), 무선 보드는 각 제품 페이지
> 센서 확장 보드는 별도 문서(`x-nucleo-sensor-boards.md`) 참고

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

| 주문 코드 | 타깃 MCU | 비고 |
|---|---|---|
| NUCLEO-F031K6 | STM32F031K6T6 | ST-LINK/V2-1 |
| NUCLEO-F042K6 | STM32F042K6T6 | ST-LINK/V2-1 |
| NUCLEO-F301K8 | STM32F301K8T6 | ST-LINK/V2-1 |
| NUCLEO-F303K8 | STM32F303K8T6 | ST-LINK/V2-1 |
| NUCLEO-G031K8 | STM32G031K8T6 | ST-LINK/V2-1 |
| NUCLEO-G431KB | STM32G431KBT6 | STLINK-V3E, 24MHz 크리스털 |
| NUCLEO-L011K4 | STM32L011K4T6 | ST-LINK/V2-1 |
| NUCLEO-L031K6 | STM32L031K6T6 | ST-LINK/V2-1 |
| NUCLEO-L412KB | STM32L412KBU6 | ST-LINK/V2-1 |
| NUCLEO-L432KC | STM32L432KCU6 | ST-LINK/V2-1 |

## 4. Nucleo-64 (42종, 무선 보드 제외)

공통: LQFP64 또는 LQFP48, Arduino Uno V3 + ST morpho, 32.768kHz 크리스털.

### 4.1 STM32C

| 주문 코드 | 타깃 MCU | 주요 특징 |
|---|---|---|
| NUCLEO-C031C6 | STM32C031C6T6 | ST-LINK/V2-1(Micro-B), 48MHz HSE, LQFP48 |
| NUCLEO-C051C8 | STM32C051C8T6 | ST-LINK/V2-1(Micro-B), 48MHz HSE, LQFP48 |
| NUCLEO-C071RB | STM32C071RBT6 | USB FS 디바이스(Type-C), STLINK-V2EC, LED 2개, 부트 버튼, MIPI 디버그 |
| NUCLEO-C092RC | STM32C092RCT6 | CAN FD, STLINK-V2EC(Type-C), LED 2개, 부트 버튼, MIPI 디버그 |
| NUCLEO-C542RC | STM32C542RCT6 | USB SNK(FS) Type-C, CAN FD, STLINK-V3EC, MIPI, 24MHz HSE, 암호 |
| NUCLEO-C562RE | STM32C562RET6 | C542RC와 동일 구성 |

### 4.2 STM32F

| 주문 코드 | 타깃 MCU | 주요 특징 |
|---|---|---|
| NUCLEO-F030R8 | STM32F030R8T6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-F070RB | STM32F070RBT6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-F072RB | STM32F072RBT6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-F091RC | STM32F091RCT6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-F103RB | STM32F103RBT6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-F302R8 | STM32F302R8T6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-F303RE | STM32F303RET6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-F334R8 | STM32F334R8T6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-F401RE | STM32F401RET6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-F410RB | STM32F410RBT6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-F411RE | STM32F411RET6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-F446RE | STM32F446RET6 | ST-LINK/V2-1 (Mini-B) |

### 4.3 STM32G

| 주문 코드 | 타깃 MCU | 주요 특징 |
|---|---|---|
| NUCLEO-G070RB | STM32G070RBT6 | ST-LINK/V2-1 (Micro-B) |
| NUCLEO-G071RB | STM32G071RBT6 | ST-LINK/V2-1 (Micro-B) |
| NUCLEO-G0B1RE | STM32G0B1RET6 | ST-LINK/V2-1 (Micro-B) |
| NUCLEO-G431RB | STM32G431RBT6 | STLINK-V3E (Micro-B), 24MHz HSE, MIPI 디버그 |
| NUCLEO-G474RE | STM32G474RET6 | STLINK-V3E (Micro-B), 24MHz HSE, MIPI 디버그 |
| NUCLEO-G491RE | STM32G491RET6 | STLINK-V3E (Micro-B), 24MHz HSE, MIPI 디버그 |
| NUCLEO-G564RE | STM32G564RET3 | USB SNK(FS) Type-C, CAN FD, STLINK-V3EC, MIPI, 24MHz HSE, 암호 |

### 4.4 STM32H

| 주문 코드 | 타깃 MCU | 주요 특징 |
|---|---|---|
| NUCLEO-H503RB | STM32H503RBT6 | USB FS 디바이스(Type-C), STLINK-V3EC, MIPI 디버그 |
| NUCLEO-H533RE | STM32H533RET6 | USB FS 디바이스(Type-C), STLINK-V3EC, MIPI 디버그, 암호 |

### 4.5 STM32L

| 주문 코드 | 타깃 MCU | 주요 특징 |
|---|---|---|
| NUCLEO-L010RB | STM32L010RBT6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-L053R8 | STM32L053R8T6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-L073RZ | STM32L073RZT6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-L152RE | STM32L152RET6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-L412RB-P | STM32L412RBT6P | ST-LINK/V2-1 (Micro-B), 외부 SMPS |
| NUCLEO-L433RC-P | STM32L433RCT6P | ST-LINK/V2-1 (Micro-B), 외부 SMPS |
| NUCLEO-L452RE | STM32L452RET6 | ST-LINK/V2-1 (Mini-B) |
| NUCLEO-L452RE-P | STM32L452RET6P | ST-LINK/V2-1 (Micro-B), 외부 SMPS |
| NUCLEO-L476RG | STM32L476RGT6 | ST-LINK/V2-1 (Mini-B) |

### 4.6 STM32U

| 주문 코드 | 타깃 MCU | 주요 특징 |
|---|---|---|
| NUCLEO-U031R8 | STM32U031R8T6 | STLINK-V2EC(Type-C), MIPI 디버그 |
| NUCLEO-U083RC | STM32U083RCT6 | STLINK-V2EC(Type-C), MIPI 디버그, 암호 |
| NUCLEO-U345RC-Q | STM32U345RCT6Q | USB SNK/UFP(FS) Type-C, STLINK-V3EC, 암호, 내부 SMPS |
| NUCLEO-U366RE-Q | STM32U366RET6Q | 동일 구성 |
| NUCLEO-U385RG-Q | STM32U385RGT6Q | 동일 구성 |
| NUCLEO-U545RE-Q | STM32U545RET6Q | 동일 구성 |

## 5. Nucleo-144 (35종)

공통: LED 3개, 사용자 버튼 1개, ST morpho, SWD. 아래 표의 "커넥터" 열은 **Zio** = ST Zio(Arduino Uno V3 포함), **Uno** = Arduino Uno V3만 제공.

| 주문 코드 | 타깃 MCU | 커넥터 | 주요 특징 |
|---|---|---|---|
| NUCLEO-C5A3ZG | STM32C5A3ZGT6 | Uno | 이더넷, M.2 Key A, USB SNK(FS) Type-C, STLINK-V3EC, 암호, 부트 버튼 |
| NUCLEO-F207ZG | STM32F207ZGT6 | Zio | 이더넷, USB OTG FS, ST-LINK/V2-1 |
| NUCLEO-F303ZE | STM32F303ZET6 | Zio | USB 디바이스, ST-LINK/V2-1 |
| NUCLEO-F412ZG | STM32F412ZGT6 | Zio | USB OTG FS, ST-LINK/V2-1 |
| NUCLEO-F413ZH | STM32F413ZHT6 | Zio | USB OTG FS, ST-LINK/V2-1 |
| NUCLEO-F429ZI | STM32F429ZIT6 | Zio | 이더넷, USB OTG FS |
| NUCLEO-F439ZI | STM32F439ZIT6 | Zio | 이더넷, USB OTG FS, 암호 |
| NUCLEO-F446ZE | STM32F446ZET6 | Zio | USB OTG FS |
| NUCLEO-F722ZE | STM32F722ZET6 | Zio | USB OTG FS |
| NUCLEO-F746ZG | STM32F746ZGT6 | Zio | 이더넷, USB OTG FS |
| NUCLEO-F756ZG | STM32F756ZGT6 | Zio | 이더넷, USB OTG FS, 암호 |
| NUCLEO-F767ZI | STM32F767ZIT6 | Zio | 이더넷, USB OTG FS |
| NUCLEO-H553ZG | STM32H553ZGT6 | Uno | 이더넷, M.2 Key A, USB SNK(FS) Type-C, STLINK-V3EC, 부트 버튼 |
| NUCLEO-H563ZI | STM32H563ZIT6 | Zio | 이더넷, USB SNK(FS) Type-C, STLINK-V3EC |
| NUCLEO-H5E5ZJ | STM32H5E5ZJT6 | Uno | 이더넷, M.2 Key A, USB SNK(HS) Type-C, STLINK-V3EC, 부트 버튼 |
| NUCLEO-H723ZG | STM32H723ZGT6 | Zio | 이더넷, USB OTG FS, STLINK-V3E |
| NUCLEO-H743ZI | STM32H743ZIT6 | Zio | 단종 대체: NUCLEO-H743ZI2로 교체됨 |
| NUCLEO-H743ZI2 | STM32H743ZIT6 | Zio | 이더넷, USB OTG FS, STLINK-V3E |
| NUCLEO-H745ZI-Q | STM32H745ZIT6 | Zio | 듀얼코어, 내부 SMPS, 이더넷, STLINK-V3E |
| NUCLEO-H753ZI | STM32H753ZIT6 | Zio | 이더넷, 암호, STLINK-V3E |
| NUCLEO-H755ZI-Q | STM32H755ZIT6 | Zio | 듀얼코어, 내부 SMPS, 이더넷, 암호 |
| NUCLEO-H7A3ZI-Q | STM32H7A3ZIT6Q | Zio | 내부 SMPS, USB OTG FS, STLINK-V3E |
| NUCLEO-H7P5II | STM32H7P5IIK6 | Uno | M.2 Key A, USB SNK(FS) Type-C, CAN FD, 암호, 부트 버튼, UFBGA201, 2026-10 데이터브리프에 추가 |
| NUCLEO-H7S3L8 | STM32H7S3L8H6 | Zio | 이더넷, USB SNK(HS) Type-C, 암호, TFBGA225 |
| NUCLEO-L496ZG | STM32L496ZGT6 | Zio | USB OTG FS, ST-LINK/V2-1 |
| NUCLEO-L496ZG-P | STM32L496ZGT6P | Zio | 외부 SMPS |
| NUCLEO-L4A6ZG | STM32L4A6ZGT6 | Zio | 암호 |
| NUCLEO-L4P5ZG | STM32L4P5ZGT6 | Zio | USB OTG FS |
| NUCLEO-L4R5ZI | STM32L4R5ZIT6 | Zio | USB OTG FS |
| NUCLEO-L4R5ZI-P | STM32L4R5ZIT6P | Zio | 외부 SMPS |
| NUCLEO-L552ZE-Q | STM32L552ZET6Q | Zio | 내부 SMPS, USB SNK(FS) Type-C |
| NUCLEO-N657X0-Q | STM32N657X0H3Q | Uno | 카메라 FPC, 이더넷, USB SNK(HS) Type-C, STLINK-V3EC, 내부 SMPS, 암호, VFBGA264 |
| NUCLEO-U3C5ZI-Q | STM32U3C5ZIT6Q | Uno | M.2 Key A, CAN FD, USB SNK(FS) Type-C, 내부 SMPS, 암호, 부트 버튼 |
| NUCLEO-U575ZI-Q | STM32U575ZIT6Q | Zio | USB SNK(FS) Type-C, STLINK-V3E, 내부 SMPS |
| NUCLEO-U5A5ZJ-Q | STM32U5A5ZJT6Q | Zio | USB SNK(HS) Type-C, 내부 SMPS, 암호 |

## 6. 무선(Wireless) Nucleo-64 보드

Nucleo-64 폼팩터이며, 별도 문서로 관리된다. Arduino Uno V3와 ST morpho 커넥터를 지원한다.

| 주문 코드 | MCU | 특징 | 상태 |
|---|---|---|---|
| NUCLEO-WB55RG | STM32WB55RG | BLE 5.2 + IEEE 802.15.4 (1MB 플래시, 256KB SRAM, VFQFPN68) | Active |
| NUCLEO-WB15CC | STM32WB15CC | BLE 5.2 (320KB 플래시, 48KB SRAM, VFQFPN48) | 목록 확인 |
| NUCLEO-WBA25CE1 | STM32WBA25CE | BLE, 802.15.4(Thread/Matter/Zigbee), SMPS, USB Type-C | Active |
| NUCLEO-WBA52CG | STM32WBA52CG | BLE, 1MB 플래시, 128KB SRAM, USB Micro-B | **NRND** (신규 설계 비권장) |
| NUCLEO-WBA55CG | STM32WBA55CG | BLE + 802.15.4, 1MB 플래시, 128KB SRAM, USB Type-C | Active |
| NUCLEO-WBA65RI | STM32WBA65RI | BLE + 802.15.4, 2MB 플래시, 512KB SRAM, USB Type-C | Active |
| NUCLEO-WB09KE | STM32WB09KE | SMPS 포함 | 목록 확인 |
| NUCLEO-WB07CC | STM32WB07CC | - | 목록 확인 |
| NUCLEO-WB05KZ | STM32WB05KZ 추정 | ST 포트폴리오 표에 이름만 확인 | 상세 미확인 |
| NUCLEO-WL55JC | STM32WL55JC | ST 포트폴리오 표에 이름만 확인 (서브-GHz 무선 계열) | 상세 미확인 |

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
- 무선 보드 중 WB05KZ, WL55JC, WB07CC, WB09KE, WB15CC는 이번 조사에서 상세 사양을 직접 확인하지 못했다.

## 9. 참고 자료

- ST Nucleo 보드 목록: https://www.st.com/en/evaluation-tools/stm32-nucleo-boards.html
- Nucleo-64 데이터브리프 (DB2196): https://www.st.com/resource/en/data_brief/nucleo-g564re.pdf
- Nucleo-144 데이터브리프 (DB3171): https://www.st.com/resource/en/data_brief/nucleo-h5e5zj.pdf
- Nucleo-32 데이터브리프 (DB2638): https://www.st.com.cn/resource/en/data_brief/nucleo-l412kb.pdf
- STM32WBA Nucleo: https://www.st.com/en/evaluation-tools/nucleo-wba55cg.html
- STM32WB Nucleo: https://st.com/en/evaluation-tools/nucleo-wb55rg.html
