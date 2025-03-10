# 1주차 목표
* IoT와 스마트 디바이스의 기본 개념 이해
* 스마트디바이스의 구성 요소 및 역할 학습

# 스마트 디바이스

## 스마트 디바이스의 정의

스마트 디바이스(Smart Device)는 인터넷 연결을 통해 데이터를 주고받으며, 사용자와 상호작용할 수 있는 지능형 전자 기기이다. 이 기기들은 센서, 네트워크 연결, 프로세서 등을 포함하여 다양한 기능을 수행할 수 있다.

## 스마트 디바이스의 예시

* 스마트폰(Smartphone): 다양한 센서를 활용하여 통신, 인터넷 사용, 애플리케이션 실행이 가능한 기기

* 스마트 워치(Smart Watch): 헬스케어, 피트니스 트래킹, 알림 기능 등을 제공하는 웨어러블 디바이스

* 스마트 스피커(Smart Speaker): 음성 인식을 활용하여 음악 재생, 스마트홈 제어, 정보 제공 등을 수행하는 기기

* 스마트 TV(Smart TV): 인터넷 연결을 통해 스트리밍 서비스 및 애플리케이션 사용이 가능한 TV

* 스마트 냉장고(Smart Refrigerator): 식품 관리, 온도 조절, 사용자 맞춤형 알림 기능을 제공하는 가전제품


<img width="684" alt="Image" src="https://github.com/user-attachments/assets/fe98230f-1d1f-432f-a401-27b4053c76ae" />


## 스마트 디바이스의 구성 요소

1. 센서(Sensor)
* 환경 정보를 측정하는 장치 (온도, 습도, 조도, 가속도, 거리 등)
* 예: 온도 센서, 모션 센서, 카메라

2. 마이크로프로세서(Microprocessor) / 마이크로컨트롤러(MCU)
* 데이터를 처리하고 장치를 제어하는 역할 , 엑츄에이터 제어
* 예: Arduino, Raspberry Pi, ESP32

3. 통신 모듈(Communication Module)
* 네트워크 연결 및 데이터 송수신
* 예: Wi-Fi, Bluetooth, Zigbee, LoRa, 5G

4. 액츄에이터(Actuator)
* 물리적 동작을 수행하는 장치
* 예: 모터, 서보모터, 스피커, 디스플레이, 전자밸브


## 스마트 디바이스의 역할
* 데이터 수집: 센서를 통해 환경 정보를 측정
* 데이터 처리: 내장된 마이크로프로세서로 기본 처리 수행
* 제어: 액츄에이터를 통해 물리적 동작 수행
* 통신: 네트워크를 통해 데이터 송수신

# IoT (Internet of Things)

## IoT의 정의

IoT(사물인터넷, Internet of Things)는 인터넷을 통해 다양한 기기들이 서로 연결되어 데이터를 공유하고 상호작용하는 기술을 의미한다. 이를 통해 자동화, 원격 제어 및 데이터 분석이 가능해진다.

## IoT의 활용 사례

* 스마트홈(Smart Home): 조명, 난방, 가전제품을 원격으로 제어하여 편리한 생활 제공

* 스마트 헬스케어(Smart Healthcare): 웨어러블 기기를 통한 실시간 건강 모니터링 및 응급 대응

* 스마트 시티(Smart City): 교통, 환경, 에너지 관리 시스템을 최적화하여 도시 생활의 효율성 증가

* 산업 IoT(Industrial IoT, IIoT): 공장 자동화, 예측 유지보수를 통해 생산성 향상

* 스마트 농업(Smart Agriculture): 센서를 활용한 토양 분석, 자동 급수 시스템 등 농업 효율 개선

## IoT의 구성 요소 (핵심 구조)
1. 디바이스(Device): IoT 네트워크에 연결되는 물리적 기기 (센서, 스마트 기기 등)

2. 네트워크(Network): IoT 기기 간 데이터 전송을 담당하는 통신 인프라 (Wi-Fi, 5G, LoRa 등)

3. 클라우드(Cloud): 수집된 데이터를 저장하고 분석하는 플랫폼

4. 데이터 처리(Data Processing): 머신러닝, AI 등을 활용한 데이터 분석 및 의사 결정

5. 사용자 인터페이스(User Interface): 웹, 모바일 앱 등을 통해 IoT 시스템과 사용자 간의 상호작용 제공

![Image](https://github.com/user-attachments/assets/4048f347-054d-4fd2-ab15-0e70ba71d252)

# IoT와 스마트 디바이스의 관계

## 상호작용
스마트디바이스는 IoT 시스템 내에서 데이터를 수집하고 제어하여 전체 시스템이 원활히 작동하도록 하는 핵심 역할을 수행함.

## 장점
* 실시간 데이터 처리 가능성 증가
* 사용자 편의성 향상 및 자동화 기능 제공으로 효율성 증대

## 단점, 한계
* 보안 문제 발생 가능성
* 네트워크 의존성
* 초기 구축 비용 부담

## 미래 전망
* 5G 기반 IoT 확장
* 스마트 시티와 연결
* AI와 통합된 스마트디바이스

# 스마트디바이스와 ESP32

## ESP32란?
ESP32는 Espressif Systems에서 개발한 강력한 **IoT용 SoC(System on Chip)**이다.
ESP32 기반 제품은 크게 세 가지로 구분할 수 있다.

1️⃣ ESP32 SoC (칩 자체)
2️⃣ ESP32 모듈 (SoC + 주변 부품이 포함된 모듈)
3️⃣ ESP32 개발 보드 (모듈을 탑재한 사용하기 편리한 보드)

## ESP32 Soc
ESP32 SoC는 단독으로 사용하기 어려우며, 전원 회로, 안테나, 플래시 메모리 등 추가 부품이 필요하다.
따라서, 이를 포함한 ESP32 모듈이 일반적으로 사용된다.

* 듀얼 코어 프로세서: Xtensa LX6 (최대 240MHz)
* Wi-Fi 802.11 b/g/n + Bluetooth 4.2 (BLE 포함)
* 저전력 설계 (Deep Sleep, Light Sleep 지원)
* GPIO (최대 34개), ADC (12-bit, 18채널)
* SPI, I2C, UART, PWM 등 다양한 인터페이스 지원

## ESP32 모듈 (ESP32-WROOM-32 등)
ESP32 모듈은 ESP32 SoC에 필요한 주변 회로(안테나, 플래시 메모리, 크리스털, 전원 조절기 등)를 포함한 형태로 제공된다.
ESP32 모듈은 일반적으로 기기 내부에 탑재되며, 단독으로 개발하기 어렵다.
그래서 개발자가 쉽게 사용할 수 있도록 "개발 보드" 형태로 출시된 제품이 있다.

## ESP32 개발 보드
ESP32 개발 보드는 ESP32 모듈을 탑재하고, 개발에 필요한 기능(USB-UART 변환기, 전원 조절기, GPIO 핀, 버튼 등)을 추가한 보드다.
개발자가 쉽게 프로토타이핑할 수 있도록 설계되었다.
<div class="markdown-heading" style="box-sizing: border-box; position: relative; color: rgb(240, 246, 252); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h3 class="heading-element" style="box-sizing: border-box; margin-top: var(--base-size-24); margin-bottom: var(--base-size-16); font-size: 1.25em; font-weight: var(--base-text-weight-semibold, 600); line-height: 1.25;"><strong style="box-sizing: border-box; font-weight: var(--base-text-weight-semibold, 600);">주요 ESP32 개발 보드</strong></h3><a id="user-content--주요-esp32-개발-보드" class="anchor" aria-label="Permalink: ✅ 주요 ESP32 개발 보드" href="https://github.com/dhryu60/SmartDevice_2025-1/wiki/1%EC%A3%BC%EC%B0%A8_%EC%B0%B8%EA%B3%A0-:-ESP32-SoC,-ESP32-%EB%AA%A8%EB%93%88,-ESP32-%EA%B0%9C%EB%B0%9C-%EB%B3%B4%EB%93%9C%EC%9D%98-%EC%B0%A8%EC%9D%B4%EC%A0%90#-%EC%A3%BC%EC%9A%94-esp32-%EA%B0%9C%EB%B0%9C-%EB%B3%B4%EB%93%9C" style="box-sizing: border-box; background-color: transparent; color: var(--fgColor-accent, var(--color-accent-fg)); text-decoration: underline; float: left; padding-right: var(--base-size-4); margin: auto; line-height: 1; position: absolute; top: 12.5px; left: -28px; display: flex; width: 28px; height: 28px; border-radius: var(--borderRadius-medium); opacity: 0; justify-content: center; align-items: center; transform: translateY(-50%); text-underline-offset: 0.2rem;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
개발 보드 | 내장 모듈 | 특징
-- | -- | --
ESP32 DEVKIT V1 | ESP32-WROOM-32 | 가장 많이 사용되는 표준 개발 보드
NodeMCU ESP32 | ESP32-WROOM-32 | NodeMCU 펌웨어 지원, Lua 스크립트 가능
ESP32-CAM | ESP32-WROVER | 카메라 모듈 지원, AIoT 프로젝트
ESP32-S3-DevKitC | ESP32-S3-WROOM | 고성능 AI, 머신러닝 프로젝트
LilyGO T-Display ESP32 | ESP32-WROOM-32 | 내장 OLED 디스플레이 포함











