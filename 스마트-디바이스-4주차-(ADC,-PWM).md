## ⭐목표 
* PWM과 ADC개념 이해하고 활용하는 실습 
<hr>

## 📌PWM이란?  

### 🔹 개념 및 정의  
PWM은 디지털 신호를 이용하여 아날로그 값을 모방하는 방식입니다.  
즉, 일정한 주파수를 가진 사각파 신호의 **ON(높음)과 OFF(낮음)의 비율(Duty Cycle)** 을 조절하여 평균 전압을 조절하는 기법입니다.  
<hr>

### 🔹 PWM의 특징
✔ 듀티 사이클(Duty Cycle, %)  
* 켜져 있는 시간의 비율을 조절
* 0% → 전구 꺼짐  

* 50% → 전구 반쯤 밝음  

* 100% → 전구 완전히 밝음  

✔ 주파수(Frequency, Hz)  

* 켜졌다 꺼졌다를 1초에 몇 번 반복하는지

* 너무 낮으면 깜빡이는 게 보이고, 높으면 부드럽게 조절됨
<hr>

### 🔹 PWM의 장점과 단점  

✅ 장점  
✔ 전력 낭비 없이 전압 조절 가능 → 배터리를 절약할 수 있음  
✔ 단순한 전자 부품으로 구현 가능 → 비용이 저렴함  
✔ 디지털 신호로 제어 가능 → 마이크로컨트롤러(아두이노, ESP32)에서 쉽게 사용 가능  
<br>
❌ 단점  
✘ 완벽한 아날로그 신호가 아님 → LED가 깜빡이거나, 모터에서 소음이 발생할 수 있음  
✘ 고주파 노이즈 발생 → PWM 주파수가 너무 낮으면 화면이 깜빡이거나 노이즈가 생길 수 있음  
<hr>

### 🔹PWM 활용 예시
* LED 밝기 조절 (예: 스마트폰 화면 밝기)
*  모터 속도 조절 (예: 선풍기 속도 조절)
*  스피커 소리 조절 (예: PWM 오디오 신호)

## 📌ADC(Analog to Digital Converter, 아날로그-디지털 변환기)란?

### 🔹 개념 및 정의  

ADC는 연속적인 아날로그 신호(전압, 전류 등)를 디지털 데이터(이진수)로 변환하는 장치입니다.  
센서에서 읽은 아날로그 값(05V, 03.3V 등)을 MCU가 처리할 수 있도록 변환합니다.  
<hr>

### 🔹 ADC의 특징  
✔ 분해능(Resolution, 비트 수)  

* 10비트 → 0 ~ 1023 (2¹⁰)

* 12비트 → 0 ~ 4095 (2¹²)

* 비트 수가 높을수록 더 정밀하게 측정 가능

✔ 샘플링 속도(Sampling Rate)  

* 초당 몇 번 데이터를 변환하는지
<hr>

### 🔹 ADC의 장점과 단점

🔹 장점  
✅ 아날로그 신호를 디지털로 변환 가능: 센서(온도, 습도, 조도 등) 데이터를 마이크로컨트롤러에서 처리 가능  
✅ 고해상도 센서 데이터 활용 가능: 12비트, 16비트 ADC는 정밀한 측정이 가능  

🔹 단점  
❌ 노이즈 영향이 큼: 센서 데이터가 잡음에 민감할 수 있음  
❌ 변환 속도가 느릴 수 있음: 높은 분해능일수록 변환 속도가 느려질 수 있음  

<hr>

### 🔹 ADC 활용 예시  
* 온도, 습도, 조도 센서 데이터 읽기  

* 마이크 오디오 신호 변환  

* 배터리 전압 측정  



<hr>

### ✅ PWM vs. ADC 비교 정리


항목 | PWM (펄스 폭 변조) | ADC (아날로그-디지털 변환)
-- | -- | --
기능 | 디지털 신호를 이용해 아날로그 값을 모방 | 아날로그 신호를 디지털로 변환
출력 | 펄스 신호 (0 또는 1) | 디지털 숫자 값 (0~1023 등)
장점 | 전력 효율이 높고 단순 | 센서 데이터를 디지털로 변환 가능
단점 | 고주파 노이즈 발생 가능 | 변환 속도가 느릴 수 있음
사용 예 | LED 밝기 조절, 모터 속도 제어 | 온도/습도 센서 데이터 읽기

<hr>

### 🔹 결론 
 
✔ PWM은 "디지털 방식으로 아날로그처럼 조절"하는 기술 (LED 밝기, 모터 속도 조절)  
✔ ADC는 "아날로그 신호를 디지털로 변환"하는 기술 (센서 데이터 읽기)  

🔹 PWM은 출력을 조절할 때, ADC는 입력을 읽을 때 사용됩니다!  
<hr>

## 📌실습
### 아날로그 출력 실습 (PWM)
```c++
const int ledPin = 4;
int brightness = 0;


void setup() {
  ledcAttach(ledPin, 5000, 8); 
}

void loop() {


  for (brightness = 0; brightness <= 255; brightness++) {
    ledcWrite(ledPin, brightness); 
    delay(10);
  }
  for (brightness = 255; brightness >= 0; brightness--) {
    ledcWrite(ledPin, brightness); 
    delay(10);
  }
}
```
https://github.com/user-attachments/assets/ee9c67b3-c580-4701-b5f4-ebae235e6978

### 아날로그 입력 실습(ADC, 가변저항)

```c++

const int potPin = 34;
const int ledPin = 4;
int potValue = 0;

void setup() {
  ledcAttach(ledPin, 5000, 8); 
}

void loop() {
  potValue = analogRead(potPin);
  int brightness = map(potValue, 0, 4095, 0, 255);
  ledcWrite(ledPin, brightness); 
  delay(10);
}
```


https://github.com/user-attachments/assets/28c0c068-5ad9-4b09-895d-784c10593582



