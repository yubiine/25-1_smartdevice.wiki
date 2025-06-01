## ⭐️ 목표
ESP32를 이용하여 NTP 서버로부터 시간 정보를 가져와 OLED 디스플레이에 표시하는 방법을 학습한다.

## 📌OLED란?
* 유기 발광 다이오드 - 백라이트가 필요없어 더 얇고 전력소모가 적으며 선명한 화질 구현 가능
* 크기: 일반적으로 0.96인치, 1.3인치, 1.5인치 등이 널리 사용된다.
* 해상도: 128x64, 128x32 해상도가 대표적이다.
* 색상: 단색(흰색, 파랑 등) 또는 컬러 OLED가 있으며, 본 실습에서는 단색 OLED를 사용한다.

## 📌I2C 인터페이스란?
직렬 통신 방식으로 아두이노와 같은 마이크로 컨트롤러와 센서, 디스플레이, 메모리 등 여러 장치를 두개의 선(SCL, SDA) 만으로 연결할 수 있게 해주는 통신 규격이다.


### 🔹I2C 인터페이스의 주요 특징
항목 | 설명
-- | --
선 개수 | 2개 (SCL: 클록 신호, SDA: 데이터 신호)
통신 방식 | 마스터-슬레이브 방식
속도 | 일반적으로 100kbps (표준), 400kbps (패스트 모드), 최대 3.4Mbps (하이스피드)
주소 방식 | 각 장치에 고유 주소 부여 (7비트 또는 10비트 주소)
장점 | 선이 적고 구조가 단순해 공간 절약 및 배선 간소화
단점 | 속도가 상대적으로 느리고 거리 제한이 있음

### 🔹통신 원리 요약

1. ESP32는 SDA/SCL 라인을 통해 OLED에 명령과 데이터를 전송한다.
2. OLED는 받은 데이터를 디스플레이에 출력한다.
3. I2C 주소(기본값 0x3C)로 슬레이브를 식별한다.

### 🔹주의사항
I2C 통신 문제(데이터 출력 오류, "SSD1306 오류") 발생 시, SDA/SCL 연결 및 I2C 주소를 점검.
I2C 주소는 OLED 모듈에 따라 다를 수 있으므로 데이터시트를 확인.
전원 공급은 안정적인 3.3V 또는 5V를 사용.

![image](https://github.com/user-attachments/assets/13a6c0a0-2d8e-4431-8fd6-f9b3b6f01f85)
```c++
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("Hello, World");

  display.display();
  delay(2000);
}

```