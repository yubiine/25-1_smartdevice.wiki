### 📌 Node-RED 란?
Node-RED는 시각적 프로그래밍 도구로, 주로 IoT(사물인터넷) 시스템, API 통합, 자동화 워크플로우 설계 등에 사용됩니다.  
브라우저 기반 에디터에서 “노드(Node)” 블록을 끌어다 놓고 선으로 연결해
데이터 흐름(Flow)을 구성하면, 복잡한 이벤트 처리·통합·자동화를
코딩 없이 빠르게 구현할 수 있습니다.

<br>

## 🔹 주요 특징

**1. 시각적 플로우 디자인**

* 브라우저에서 드래그&드롭으로 노드를 연결

* 실시간으로 배치·수정·재실행 가능

**2. 경량·확장성**

* Node.js 기반으로 가볍고, 수천 개의 커뮤니티 노드를 npm으로 설치 가능

**3. 다양한 프로토콜·서비스 지원**

* MQTT, HTTP, WebSocket, TCP/UDP, Kafka, Database(MySQL/MongoDB) 등

**4. JSON 메시지 처리**

* 노드 간 메시지는 표준 JSON 객체(msg.payload 등) 형태

**5. 플러그인 구조**

* 사용자 정의 함수 노드, 대시보드(UI) 노드, 인증·보안 노드 등을 자유롭게 추가

<br>

## 🔹 동작 원리

**1. Runtime(런타임) 시작**

* 터미널에서 node-red 명령 실행 → 내부적으로 Node.js 서버 구동

* 기본 포트(1880)로 HTTP 서버 열고 에디터·API·플로우 런타임 서비스 제공

**2. 에디터 접속 & 플로우 설계**

* 브라우저로 http://localhost:1880 접속 → 시각적 에디터 로딩

* 노드를 배치, 노드 속성 설정(JSON 편집), 노드 간 선 연결

**3. 플로우 배포(Deploy)**

* “Deploy” 버튼 클릭 → 설계한 플로우(JSON 객체) → 런타임에 전송

**4. 메시지 전달 및 처리**

* Inject/Input 노드가 트리거 → msg 객체 생성

* 연결된 노드를 따라 msg가 순차적으로 전달

* 각 노드(Function 노드 등)가 msg 가공/전송 → Output 노드로 최종 출력

<br>

## 🔹 주요 구성요소

구성 요소 | 역할
-- | --
Editor | 브라우저 기반 시각적 플로우 설계 툴
Runtime | Node.js 서버, 플로우 실행 엔진
노드(Node) | 입력(Input)/출력(Output)/처리(Function)/제어(Control) 기능 블록
플로우(Flow) | 노드들이 메시지로 연결된 그래프(흐름)
Context | 플로우별 또는 전역 변수 저장소 (메시지 간 상태 유지)
Palette | 설치 가능한 노드 라이브러리 목록(기본·추가 노드)


<br>

### 📌실습

> `sudo npm install -g --unsafe-perm node-red` 실행 후  
> `node-red` 실행

<img width="568" alt="image" src="https://github.com/user-attachments/assets/a2883274-03e7-4771-983d-6073069ce52d" />


> url 접속

<img width="1532" alt="스크린샷 2025-06-22 오전 2 24 19" src="https://github.com/user-attachments/assets/5c110e05-e65d-4ef2-9b4d-0cbbad76c3b4" />

> 값 설정 (타입선택 및 반복설정 가능)


<img width="907" alt="image" src="https://github.com/user-attachments/assets/1a63f845-5a1a-488b-b23a-c5637a46e399" />

<img width="900" alt="image" src="https://github.com/user-attachments/assets/24d3c54b-3bd0-4048-98fa-875fa0bbace4" />

<br>

## 🔹메시지 객체 출력
> 객체 생성
<img width="599" alt="image" src="https://github.com/user-attachments/assets/d98386c5-4c0a-4bf0-848a-821c68fca603" />  

<img width="509" alt="image" src="https://github.com/user-attachments/assets/41389505-1cac-41a9-91ad-3141ecb8877c" />

> 실습 결과

<img width="271" alt="image" src="https://github.com/user-attachments/assets/594d8b50-8a22-4a0b-9685-ba259ba99326" />

<br>

## 🔹각 속성값 전달

> 노드설정

<img width="610" alt="image" src="https://github.com/user-attachments/assets/32e997db-f27f-47fe-93fa-bb3e5a6ecf7a" />   <br>

<img width="500" alt="image" src="https://github.com/user-attachments/assets/e05c2ea9-833e-4278-aa41-b51089fa2ffc" />

<img width="506" alt="image" src="https://github.com/user-attachments/assets/59cba10f-8a45-41dd-9e44-4609758357e8" />

> 실습 결과

<img width="656" alt="image" src="https://github.com/user-attachments/assets/04e74dbe-f28a-4e4a-ac83-50973f252cd7" />

<img width="278" alt="image" src="https://github.com/user-attachments/assets/406eb1f4-90ee-40f9-80b5-9013ce8ad7ab" />

<br>

## 🔹function 노드

<img width="606" alt="image" src="https://github.com/user-attachments/assets/c9df345b-b676-4dca-9b89-e3ac6f78f1a6" />

> 노드설정

<img width="606" alt="image" src="https://github.com/user-attachments/assets/d9ec3442-e94a-4aed-a396-9932b4aaf004" />

<img width="643" alt="image" src="https://github.com/user-attachments/assets/3669320c-2e38-46fd-8370-18c9b125c94f" />

<img width="510" alt="image" src="https://github.com/user-attachments/assets/99c35e2f-14c4-485e-bad2-2bab35abf98f" />

> 실습 결과

<img width="239" alt="image" src="https://github.com/user-attachments/assets/e2ccdea0-84de-4586-a622-f83cc7655fee" />


<br>

## 🔹덧셈처리

<img width="655" alt="image" src="https://github.com/user-attachments/assets/fe64b091-712c-47fb-8f72-b9bb0a6dbab3" />

> 노드설정 (number로 바꾸기)

<img width="603" alt="image" src="https://github.com/user-attachments/assets/6a461a3a-b5ef-4dcd-a089-8457c568b5b4" />

<img width="645" alt="image" src="https://github.com/user-attachments/assets/44023dd8-d8f4-4133-a351-d31c1d4cb5dd" />

<img width="498" alt="image" src="https://github.com/user-attachments/assets/bdc738d7-2b35-4f9a-b64e-1a47d9dcf900" />

> 실습 결과

<img width="278" alt="image" src="https://github.com/user-attachments/assets/ec893a8b-743e-4e13-a05b-5a444d223da8" />
