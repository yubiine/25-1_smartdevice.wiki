## ⭐️목표  
ESP32에서 수집한 센서 데이터를 Firebase Realtime Database에 저장하고 이를 활용해 데이터를 시각화 및 제어하는 방법을 익힌다.

## 📌Firebase란?

* Firebase는 Google이 제공하는 모바일 및 웹 애플리케이션 개발 플랫폼입니다.
* 서버 없이 빠르게 앱을 개발하고, 사용자 데이터를 저장·분석하며, 실시간으로 기능을 확장할 수 있습니다.

### 🔹 Firebase의 특징

특징 | 설명
-- | --
BaaS (Backend-as-a-Service) | 서버 구축 없이 데이터 저장, 인증, 호스팅 등 백엔드 기능 제공
실시간 데이터 처리 | 데이터 변경을 클라이언트에 실시간으로 반영
크로스 플랫폼 지원 | Android, iOS, 웹 등 다양한 플랫폼 지원
구글 생태계와의 통합 | Google Cloud, Analytics, AdMob 등과 손쉽게 연동

### 🔹 Firebase의 흐름도

1. ESP32가 센서 데이터를 수집
2. Firebase Realtime Database에 저장
3. 웹앱에서 실시간 모니터링
4. Firebase Hosting을 통해 전 세계 어디서나 접근 가능

### 🔹 Firebase의 장점

* 서버 개발 없이 빠른 MVP 제작 가능
* 실시간 데이터 처리에 최적화
* 보안 규칙 설정이 유연함
* 다양한 라이브러리 및 SDK 제공
* IoT, 모바일, 웹 프로젝트에 모두 적합

## 📌Firebase 환경설정

### 프로젝트 생성
* [https://console.firebase.google.com/](https://console.firebase.google.com/) 접속
* ‘프로젝트 만들기’ 클릭 → 프로젝트 이름 설정 → 기본 설정 완료
<img width="636" alt="image" src="https://github.com/user-attachments/assets/4050b924-d02c-4e66-9be3-39066b8d6624" />

### Realtime Database 생성

* 메뉴에서 ‘Build > Realtime Database’ 선택
* 테스트 모드로 설정
<img width="1247" alt="image" src="https://github.com/user-attachments/assets/97f543dd-83a3-447b-843c-89e7978d6d8d" />

### 규칙 설정
<img width="997" alt="image" src="https://github.com/user-attachments/assets/88090a31-3247-436b-8c40-7bd5dcbb1de4" />

### Authentication
* 익명(Anonymous) 방식을 선택하고 사용 설정 On
<img width="976" alt="image" src="https://github.com/user-attachments/assets/23cc400c-cd45-40cd-b509-68229353d777" />

### 프로젝트 설정으로 이동
* 웹 API키를 확인하고 복사
<img width="997" alt="image" src="https://github.com/user-attachments/assets/906ba60f-a1c5-4b26-b07d-db2f23f971a7" />

### 라이브러리 다운
<img width="248" alt="image" src="https://github.com/user-attachments/assets/8aff084b-1e5c-4ef5-b24d-5f541d78efda" />

## 📌실습 1

✅ 코드
```c++
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "AlzaSyBPYUR4sYmlHqsaKul7H9TSLr9H7WTI5pg"
#define FIREBASE_AUTH "https://esp32-led-e866d-default-rtdb.firebaseio.com/"
#define WIFI_SSID "김유빈의 iPhone"
#define WIFI_PASSWORD "01010101"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.setInt(firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.getInt(firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}

```