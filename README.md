<div align="center">

<img src="backend/%ED%8C%AC%EC%BC%80%EC%9D%B4%ED%81%AC%EC%9A%94%EC%A0%95.png" alt="팬케이크 요정" width="150">

# 요정의 팬케이크 공방

**Doosan M0609 협동 로봇 기반 팬케이크 공정 자동화 시스템**

고객이 키오스크에서 토핑을 고르면, 로봇 한 대가 도구 다섯 가지를 스스로 바꿔 가며<br>
반죽 배치부터 토핑까지 여섯 단계를 수행한다.

![ROS 2](https://img.shields.io/badge/ROS%202-Humble-22314E?logo=ros&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420?logo=ubuntu&logoColor=white)
![Robot](https://img.shields.io/badge/Robot-Doosan%20M0609-005EB8)
![Firebase](https://img.shields.io/badge/Firebase-Realtime%20DB-FFCA28?logo=firebase&logoColor=black)
![License](https://img.shields.io/badge/License-Apache%202.0-green)

<br>

<a href="https://youtu.be/jMjsvoHvxIU">
  <img src="docs/assets/00_demo_video_thumbnail.jpg" alt="요정의 팬케이크 공방 시연 영상 (YouTube)" width="720">
</a>

<sub>▶ 그림을 누르면 YouTube에서 시연 영상이 열린다.</sub>

<br><br>

<img src="docs/assets/01_kiosk_robot_sync.gif" alt="키오스크 화면과 로봇 공정의 연동 시연" width="720">

<sub>키오스크 진행 화면(오른쪽 아래)과 로봇 공정이 함께 진행된다. 시연에는 노란색 점토로 만든 모형 팬케이크를 썼다.</sub>

</div>

---

## 목차

1. [프로젝트 요약](#1-프로젝트-요약)
2. [제품 개요](#2-제품-개요)
3. [시스템 구성](#3-시스템-구성)
4. [공정 흐름](#4-공정-흐름)
5. [핵심 기술](#5-핵심-기술)
6. [설계 결정](#6-설계-결정)
7. [빠른 시작](#7-빠른-시작)
8. [검증 현황](#8-검증-현황)
9. [한계와 다음 단계](#9-한계와-다음-단계)
10. [개발 이력](#10-개발-이력)
11. [문서 지도](#11-문서-지도)
12. [저장소 구조](#12-저장소-구조)

---

## 1. 프로젝트 요약

| 항목 | 내용 |
|------|------|
| 과제 | ROKEY 7기 협동 로봇 프로젝트 (저장소명 기준) |
| 기간 | 2026년 4월 (개발 커밋 04-20 ~ 04-22, 단독 저장소 공개 04-28) |
| 로봇 | Doosan M0609 (6축, 가반하중 6 kg, 작업반경 900 mm) + 디지털 I/O 그리퍼 |
| 플랫폼 | Ubuntu 22.04 · ROS 2 Humble · Python 3.10 · `doosan-robot2` |
| 연동 | Firebase Realtime Database · HTML / CSS / JavaScript · Web Speech API |
| 규모 | 파이썬 약 3,800줄 (공정 코드 1,550 · 백엔드 640 · 레거시 1,520 · 보조 도구 130) · 웹 UI 약 1,600줄 |
| 발표 · 시연 | 프로젝트 발표 「Fairy Rokey Cakey」 (A-2조) · [시연 영상 (YouTube)](https://youtu.be/jMjsvoHvxIU) |

발표 자료에서 가져온 그림과 내용은 설명에 "발표 자료"라고 적었다. 원본 그림은 [`docs/assets/presentation/`](docs/assets/presentation/)에 있다.

### 이 프로젝트가 푼 문제

협동 로봇으로 조리 공정을 자동화할 때 부딪히는 문제는 세 가지였다.

| 문제 | 접근 | 결과 |
|------|------|------|
| **도구가 여러 개다.** 집고, 누르고, 뒤집고, 짜고, 뿌리는 동작은 한 가지 말단 장치로 할 수 없다 | 그리퍼가 도구를 직접 집어 쓰고 돌려놓는다. 도구마다 파지 폭과 접근 방법을 따로 정의하고, 지금 든 도구를 추적한다 | 도구 5종 자동 교환, 별도 툴 체인저 없음 |
| **대상이 무르고 매번 다르다.** 반죽은 위치 제어만으로 다룰 수 없다 | 프레스는 목표 힘으로 누르고, 뒤집개는 낮은 강성으로 그릴 면에 밀착시키고, 반납은 힘으로 걸림을 감지해 보정한다 | 힘 제어 2종, 힘 감지 재시도 1종 |
| **사람 옆에서 돈다.** 멈추는 것은 컨트롤러가 하지만, 멈춘 뒤에 이어 가는 것은 소프트웨어의 몫이다 | 로봇 상태를 폴링해 정지를 감지하고, 4단계 절차로 복구하며, 끊긴 모션을 같은 목표로 다시 실행한다 | 공정을 처음부터 다시 하지 않고 재개 |

---

## 2. 제품 개요

### 기획 배경

발표에서는 조리 로봇 시장 전망과 Miso Robotics의 조리 로봇 사례를 먼저 살폈고, 팬케이크를 굽는 매장을 대상으로 아래와 같이 문제를 잡았다.

| 구분 | 내용 |
|------|------|
| 이해당사자 | 요리사(이용자이자 관리자), 고객(사용자) |
| 문제 | 도구가 한두 개가 아니다. 토핑이 붙으면 조리 과정이 더 복잡해진다. 뜨거운 불판은 위험하다. 팬케이크를 굽는 자리에 사람이 늘 붙어 있어야 한다 |
| 해결 | 버튼만 누르면 팬케이크가 완성되는 로봇 셀 |

### 요구사항과 해결 수단

발표 자료는 요구사항 일곱 가지를 세우고, 각각을 V 모델의 테스트 단계에 대응시켰다. 단계별 검증 내용은 [8. 검증 현황](#8-검증-현황)에 있다.

| 요구사항 | 해결 수단 | 확인한 단계 |
|----------|-----------|-------------|
| R1 주문 접수 | 키오스크 UI | 상세 설계 (화면 흐름) |
| R2 실시간 피드백 | UI에서 진행 단계 확인 | 상세 설계 (화면 흐름) |
| R3 도구 사용 | 협동 로봇 + 그리퍼 + 도구 | 단위 · 통합 테스트 |
| R4 반복 작업 | 자동화 공정 알고리즘 | 단위 · 통합 테스트 |
| R5 추가 작업 | 메뉴 선택에 따른 추가 로봇 동작 (소스, 가루) | 단위 · 통합 테스트 |
| R6 예외 대응 | UI를 통한 알림과 수동 개입 절차 | 시스템 테스트 |
| R7 안전 | 작업 환경에 맞춘 안전 구역 설정 | 인수 테스트 |

### 사용자와 화면

| 사용자 | 화면 | 할 수 있는 일 |
|--------|------|---------------|
| 고객 | 키오스크 [`user_interface.html`](backend/user_interface.html) | 토핑 선택, 주문, 진행 상황 보기 (애니메이션 + 음성 안내) |
| 관리자 | 대시보드 [`index.html`](backend/index.html) | 주문, 일시정지·재개, 보호정지·비상정지 해제 |
| 개발자 | 명령행 | 전체 공정 실행, 단계 단독 실행, 좌표 수정 |

고객 화면에서는 로봇을 재개시킬 수 없다. 복구 버튼은 관리자 화면에만 있다.

<p align="center">
  <img src="docs/assets/presentation/kiosk_order.jpg" alt="키오스크 주문 화면: 시작 화면과 토핑 선택 화면" width="820"><br>
  <sub>R1 주문 접수 — 시작 화면에서 먹고가기·포장하기를 고르고, 다음 화면에서 시럽과 가루를 고른다. (발표 자료)</sub>
</p>

<p align="center">
  <img src="docs/assets/presentation/kiosk_progress.jpg" alt="키오스크 진행 화면 일곱 장면" width="820"><br>
  <sub>R2 실시간 피드백 — 주문 확인, 반죽 배치, 누르기, 뒤집기, 접시로 이동, 소스, 가루 순서로 화면의 그림과 문구가 바뀐다. (발표 자료)</sub>
</p>

### 주요 기능

| 분류 | 기능 | 상세 문서 |
|------|------|-----------|
| 공정 | 반죽 배치 → 프레스 → 접시 세팅 → 뒤집기·플레이팅 → 소스 → 가루. 소스와 가루는 선택 | [공정 워크플로우](docs/03-workflow.md) |
| 도구 | 집게, 프레스, 뒤집개, 소스병, 가루통의 자동 pick / return | [managers](cobot1/managers/README.md) |
| 원격 제어 | 웹에서 주문, 실시간 상태 동기화, 일시정지·재개 | [backend](backend/README.md) |
| 안전 | 보호정지·비상정지 자동 감지, 버튼 하나로 복구, 정지 시 그리퍼 유지 | [안전·복구](docs/04-safety-recovery.md) |
| 개발 지원 | 단계 단독 실행, 좌표 중앙 관리, Tool/TCP 자동 검증, 로봇 모니터 GUI | [helpers](cobot1/helpers/README.md) · [script](script/README.md) |

요구사항 전체와 구현 추적표는 [요구사항 명세서](docs/01-requirements.md)에 있다.

---

## 3. 시스템 구성

<p align="center">
  <img src="docs/assets/Pancake_System_Architecture_Monochrome.svg" alt="시스템 아키텍처 개요" width="900"><br>
  <sub>웹 화면, Firebase, ROS 2 백엔드, 로봇 사이의 명령과 상태 흐름.</sub>
</p>

<p align="center">
  <img src="docs/assets/presentation/system_architecture.jpg" alt="발표 자료의 시스템 구성도: 웹, Firebase, ROS 2 제어 PC, 로봇" width="760"><br>
  <sub>같은 구성을 장비 기준으로 그린 발표 자료의 구성도. 웹 화면과 제어 PC는 Firebase를 사이에 두고 무선으로, 제어 PC와 Doosan M0609 · OnRobot RG2 그리퍼는 이더넷으로 이어진다.</sub>
</p>

위 그림이 큰 줄기이고, 아래는 같은 구성을 파일과 노드 단위로 풀어 쓴 것이다.

```mermaid
flowchart TB
    subgraph WEB["UI 단말 — 브라우저"]
        K["고객 키오스크<br/>user_interface.html"]
        A["관리자 대시보드<br/>index.html"]
    end

    FB[("Firebase Realtime Database<br/>robot_status · robot_commands")]

    subgraph PC["제어 PC — Ubuntu 22.04 / ROS 2 Humble"]
        subgraph BE["robot_backend.py"]
            direction LR
            TN["태스크 노드<br/>공정 실행"]
            CN["제어 노드<br/>일시정지 · 복구 · 상태 감시"]
        end
        subgraph PKG["cobot1 패키지"]
            direction LR
            MG["managers<br/>순서 · 도구"]
            TK["tasks<br/>단계별 동작"]
            HP["helpers<br/>모션 · 그리퍼 · 좌표"]
            MG --> TK --> HP
        end
        DRV["dsr_bringup2 드라이버"]
    end

    ROBOT["Doosan M0609 + 그리퍼"]

    K -->|"주문"| FB
    A -->|"주문 · 제어 명령"| FB
    FB -->|"상태"| K
    FB -->|"상태"| A
    BE -->|"명령 수신 · 상태 갱신"| FB
    TN --> PKG
    HP --> DRV
    CN --> DRV
    DRV --> ROBOT
```

브라우저와 로봇 사이에 직접 연결은 없다. 화면은 Firebase에 명령을 쓰고 상태를 읽을 뿐이므로, UI 단말에는 브라우저만 있으면 된다.

| 계층 | 위치 | 책임 |
|------|------|------|
| 표현 | [`backend/*.html`](backend/) | 주문 입력, 상태 표시, 관리자 명령 |
| 연동 | [`backend/robot_backend.py`](backend/robot_backend.py) | Firebase ↔ 로봇, 정지 감지와 복구 |
| 조율 | [`cobot1/managers/`](cobot1/managers/) | 단계 순서, 도구 교환 |
| 작업 | [`cobot1/tasks/`](cobot1/tasks/) | 도구를 든 상태에서의 한 단계 동작 |
| 장치 추상화 | [`cobot1/helpers/`](cobot1/helpers/) | 모션·그리퍼 호출, 일시정지 대기, 재시도, 좌표 |

<p align="center">
  <img src="docs/assets/presentation/node_architecture.png" alt="발표 자료의 노드 구성도" width="720"><br>
  <sub>노드 구성도 (발표 자료). 태스크 노드 아래에 도구 관리자와 태스크 여섯 개가 있고, 모든 로봇 호출은 IOManager를 거친다. 제어 노드는 상태 확인과 일시정지, 재개, 안전정지 해제를 맡는다.</sub>
</p>

컴포넌트, ROS 2 인터페이스, 스레드 모델은 [아키텍처 설계서](docs/02-architecture.md)에 있다.

---

## 4. 공정 흐름

```mermaid
flowchart LR
    S(["주문"]) --> P1["① 반죽 배치<br/>집게"]
    P1 --> P2["② 프레스<br/>프레스 도구"]
    P2 --> P3["③ 접시 세팅<br/>그리퍼"]
    P3 --> P4["④ 뒤집기 · 플레이팅<br/>뒤집개"]
    P4 --> P5["⑤ 소스<br/>소스병"]
    P5 --> P6["⑥ 가루<br/>가루통"]
    P6 --> E(["완료"])
    P4 -.->|"소스 · 가루 미선택"| E
```

| 단계 | 도구 | 핵심 제어 | 사용 API |
|:----:|------|-----------|----------|
| ① 반죽 배치 | 집게 | 그리퍼 폭 전환(65 ↔ 50 mm)으로 집게 개폐 | `movel` |
| ② 프레스 | 프레스 | 컴플라이언스 + 목표 힘 150 N, 누른 뒤 도구 털기 | `task_compliance_ctrl` · `set_desired_force` · `move_periodic` |
| ③ 접시 세팅 | 없음 | 원호 경로로 접시에 접근 | `movec` |
| ④ 뒤집기 | 뒤집개 | 낮은 강성 + 20 N 밀착, 0.6초 고속 스윙, 스플라인 스윕, 힘 감지 반납 | `movel(time=)` · `movesx` · `amovel` · `get_tool_force` |
| ⑤ 소스 | 소스병 | 그리퍼로 병을 조여 분출(40 → 20 mm), 나선 5회전 | `move_spiral` |
| ⑥ 가루 | 가루통 | 통을 뒤집어 3축 동시 진동 5회 | `move_periodic` |

각 단계는 **도구 pick → 핵심 동작 → 도구 return**으로 구성된다. 모션 하나하나의 순서와 좌표는 [공정 워크플로우 상세](docs/03-workflow.md)에 표로 정리했다.

<p align="center">
  <img src="docs/assets/presentation/flow_chart.jpg" alt="발표 자료의 공정 순서도" width="460"><br>
  <sub>발표 자료의 순서도. 웹 주문에서 시작해 반죽 배치, 누르기, 접시 세팅, 뒤집기, 옮기기, 접시에 놓기, 소스, 가루를 거쳐 서빙 완료로 끝난다.</sub>
</p>

### 시연 장면

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/02_flip_to_plate.gif" alt="뒤집기와 플레이팅 시연"><br><sub>④ 뒤집기 · 플레이팅 — 뒤집개로 팬케이크를 떠서 뒤집고 접시로 옮긴다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/03_topping.gif" alt="가루 토핑 시연"><br><sub>⑥ 가루 — 가루통을 접시 위에서 기울여 흔든다. 소스는 앞 단계에서 뿌려진 상태다.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/assets/Pancake_Final_Plate.jpg" alt="완성된 접시" width="420"><br>
  <sub>공정이 끝난 접시. 모형 팬케이크 위에 소스와 가루가 올라가 있다.</sub>
</p>

---

## 5. 핵심 기술

### 5.1 그리퍼 하나로 도구 다섯 개를 다룬다

그리퍼는 컨트롤러 디지털 출력 세 개의 조합으로 여섯 가지 폭을 낸다. 이 폭이 도구를 쥐는 수단이자 도구를 **조작하는** 수단이다.

| 프리셋 | 핀 (3, 2, 1) | 쓰임 |
|--------|:------------:|------|
| `grip_12mm` | OFF, ON, ON | 접시, 뒤집개 파지 |
| `grip_20mm` | OFF, OFF, ON | 프레스 파지, **소스병 압착** |
| `grip_40mm` | ON, OFF, ON | 소스병 파지 |
| `grip_50mm` | ON, ON, OFF | **집게를 오므려 반죽 집기** |
| `release_65mm` | OFF, ON, OFF | 집게·가루통 파지, 반죽 놓기 |
| `release_90mm` | ON, OFF, OFF | 완전 개방 |

집게는 65 mm로 쥐고 50 mm로 조이면 오므려진다. 소스병은 40 mm로 쥐고 20 mm로 조이면 소스가 나온다. 별도 구동기가 없다.
[`ToolManager`](cobot1/managers/tool_manager.py)는 지금 든 도구를 기억해, 도구를 든 채 다른 도구를 집으려는 요청을 거부한다.

→ [helpers: 그리퍼 프리셋](cobot1/helpers/README.md#13-그리퍼-프리셋) · [managers: ToolManager](cobot1/managers/README.md#toolmanager)

### 5.2 힘으로 누르고, 힘으로 밀착한다

| | 프레스 | 뒤집기 |
|---|--------|--------|
| 강성 `stx` | `[3000, 3000, 3000, 200, 200, 200]` | `[3000, 3000, 100, 100, 100, 100]` |
| 목표 힘 | Z 150 N | Z 20 N |
| 목적 | 단단히 버티며 반죽을 편다 | Z와 회전을 풀어 뒤집개 날이 그릴 면을 따라가게 한다 |

같은 컴플라이언스 제어를 정반대로 쓴다. 프레스는 반죽 크기가 달라도 같은 힘으로 눌리게 하고, 뒤집기는 티칭 높이와 실제 그릴 높이의 차이를 흡수한다.

<p align="center">
  <img src="docs/assets/presentation/press_force_profile.png" alt="프레스 구간의 Z축 힘 기록 그래프" width="760"><br>
  <sub>프레스 구간의 Z축 힘 기록 (발표 자료). 반죽에 닿은 뒤 목표 힘 −150 N까지 내려가 유지되고, 뗀 다음에는 도구를 터는 주기 운동이 이어진다.</sub>
</p>

→ [tasks: PressTask](cobot1/tasks/README.md#22-presstask--위치가-아니라-힘으로-누른다) · [tasks: FlipTask](cobot1/tasks/README.md#24-fliptask--네-가지-모션을-구간마다-골라-쓴다)

### 5.3 걸리면 느끼고, 옮겨서 다시 꽂는다

뒤집개는 뒤집기를 거치며 그리퍼 안에서 조금 밀린다. 티칭 좌표가 정확해도 거치대 홈에 걸린다.
정밀도를 올리는 대신 **실패를 감지해 보정**하는 쪽을 택했다.

```mermaid
flowchart LR
    A["거치대 위로 이동"] --> B["기준 힘 측정"]
    B --> C["비동기 하강<br/>amovel"]
    C --> D{"Fz 증가 > 7 N ?"}
    D -->|"아니오: 바닥 도달"| E["그리퍼 열기 — 완료"]
    D -->|"예: 걸림"| F["위로 복귀<br/>X −4 mm 보정"]
    F -->|"최대 10회"| A
```

하강을 비동기로 시작해 놓고 0.1초마다 힘을 읽는 것이 요점이다. 동기 호출은 끝날 때까지 돌아오지 않아 도중에 힘을 볼 수 없다.

→ [공정 워크플로우 5.3: 뒤집개 return](docs/03-workflow.md#53-뒤집개-return--힘-감지-재시도)

### 5.4 멈춘 자리에서 이어 간다

```mermaid
sequenceDiagram
    participant R as 로봇 컨트롤러
    participant B as 백엔드
    participant U as 관리자 대시보드
    participant T as 태스크 스레드

    Note over R: 충돌 감지 → 보호정지
    B->>R: 상태 폴링 (0.1초)
    R-->>B: 상태 5
    B->>R: 그리퍼 출력 재적용
    B-->>U: 충돌 알림
    U-->>B: 충돌 해제 및 재개
    B->>R: ① DrlStop — 남은 모션 호출 해제
    B->>R: ② SetRobotControl — 보호정지 리셋
    B->>R: ③ 모드 재설정 + 그리퍼 복원
    B->>R: ④ MoveResume
    B-->>T: 정지 이벤트 해제
    T->>R: 끊긴 모션을 같은 목표로 다시 실행
```

복구를 떠받치는 장치는 네 가지다.

| 장치 | 하는 일 | 위치 |
|------|---------|------|
| 상태 폴링 | 보호정지·비상정지·서보 OFF를 0.1초 간격으로 감지 | `robot_backend.py` |
| 그리퍼 복원 | 마지막 프리셋을 기억해 두었다가 정지 즉시 다시 출력. 도구를 떨어뜨리지 않는다 | `IOManager` + `robot_backend.py` |
| 모션 재시도 | 모든 래퍼 모션이 끝난 뒤 "중단이었는가"를 확인하고, 그랬다면 같은 목표로 다시 간다 | `IOManager.move_*_safe()` |
| Tool/TCP 재검증 | 복구 후 첫 모션 전에 설정을 다시 확인한다. 틀리면 움직이지 않는다 | `IOManager._ensure_tool_tcp()` |

현장에서 사람이 밟는 절차는 발표 자료에 일곱 단계로 정리했다.

| 순서 | 긴급 복구 절차 |
|:----:|----------------|
| 1 | 충돌 감지 |
| 2 | 키오스크에 오류 팝업 표시 |
| 3 | 관리자 호출 |
| 4 | 관리자 버튼으로 관리자 화면 진입 |
| 5 | 수동 조작이 필요하면 티치 펜던트로 안전하게 복구 |
| 6 | 오류 팝업 해제, 시스템 재개 |
| 7 | 고객 화면으로 복귀 |

<p align="center">
  <img src="docs/assets/presentation/admin_recovery.jpg" alt="키오스크 오류 팝업, 충돌 감지 알림, 관리자 화면" width="560"><br>
  <sub>왼쪽 위는 고객 키오스크의 오류 팝업, 왼쪽 아래는 충돌 감지 알림과 해제 버튼, 오른쪽은 관리자 화면이다. (발표 자료)</sub>
</p>

→ [안전·복구 설계서](docs/04-safety-recovery.md)

### 5.5 모션 중에도 명령이 들어간다

로봇 모션은 블로킹 호출이다. 그 호출이 노드를 붙잡고 있는 동안 같은 노드로 일시정지를 보내면 executor가 충돌한다.
백엔드는 노드를 **호출 스레드 기준으로** 둘로 나눴다.

| 노드 | spin하는 곳 | 용도 |
|------|-------------|------|
| 태스크 노드 `robot_backend` | 태스크 스레드 (모션 호출 내부) | 모션, 그리퍼 |
| 제어 노드 `robot_control` | 전용 스레드 (상시) | 일시정지, 재개, 상태 조회, 복구, 그리퍼 복원 |

발표에서는 이 구조를 "노드 둘, 스레드 넷"으로 설명했다.

| 노드 | 스레드 | 하는 일 |
|------|--------|---------|
| 태스크 노드 | Main | Firebase 명령 큐를 읽고 전체 흐름을 지시한다 |
| 태스크 노드 | Robot Task | 로봇 작업 명령을 ROS 2로 보낸다 |
| 제어 노드 | Control Spin | 제어 노드를 계속 spin해 긴급 명령이 지나갈 길을 열어 둔다 |
| 제어 노드 | Status Polling | 로봇 상태를 주기적으로 묻는다. 토픽 구독이 아니라 서비스 호출이다 |

<p align="center">
  <img src="docs/assets/presentation/backend_threads.png" alt="robot_backend.py의 스레드와 노드 구성" width="860"><br>
  <sub><code>robot_backend.py</code> 안의 스레드와 노드 (발표 자료).</sub>
</p>

상태를 토픽 대신 서비스로 읽은 이유와 모션 래퍼가 하는 일도 발표 자료에 정리되어 있다.

| 주제 | 내용 |
|------|------|
| 폴링 + 서비스 | 명령을 보낸 뒤 로봇의 응답을 확인해야 다음 단계로 간다. 로봇의 실제 상태(표시등 색)와 소프트웨어 변수를 맞춘다. 응답이 없으면 통신 장애로 보고 안전 정지로 이끈다 |
| 모션 래퍼 | 모션 실행 중 정지 신호를 짧은 주기로 살핀다. 작업 전에 Tool/TCP가 맞는지 확인한다. 비동기 명령이 엉키지 않게 실행 순서를 지킨다. 모든 움직임의 시작과 끝을 기록한다. 그리퍼는 로봇 API와 별도의 I/O 경로로 조작한다 |

<p align="center">
  <img src="docs/assets/presentation/backend_flows.png" alt="폴링, 스핀, 래핑의 역할 구분" width="860"><br>
  <sub>폴링, 스핀, 래핑이 각각 어느 스레드와 함수에 놓이는지 나눈 그림 (발표 자료).</sub>
</p>

<p align="center">
  <img src="docs/assets/presentation/sequence.png" alt="웹 UI에서 Doosan 드라이버까지의 시퀀스 다이어그램" width="860"><br>
  <sub>웹 UI에서 드라이버까지 명령이 흐르는 순서 (발표 자료). 일시정지와 충돌 이벤트는 태스크 스레드와 별개로 제어 노드를 거친다.</sub>
</p>

→ [아키텍처 설계서 5절: 스레드 모델](docs/02-architecture.md#5-실행-구조--robot_backendpy의-스레드-모델)

### 5.6 상태는 한 방향으로만 흐른다

```
UI  ──push──▶  robot_commands  ──읽고 삭제──▶  백엔드
UI  ◀──구독──  robot_status    ◀──────쓰기───  백엔드
```

화면의 버튼은 "눌렀다"는 사실이 아니라 백엔드가 올린 상태로 바뀐다. 화면을 몇 개 띄워도 같은 것을 본다.

→ [backend: Firebase 데이터 규약](backend/README.md#1-firebase-데이터-규약)

---

## 6. 설계 결정

| # | 결정 | 다른 선택지 | 근거 |
|:-:|------|-----------|------|
| 1 | 단일 노드 + 클래스 구조 | 기능별 노드 분리 | 로봇 팔이 하나라 공정이 순차적이다. 병렬성으로 얻을 것이 없고, 도구 상태를 공유해야 한다 |
| 2 | 태스크 노드와 제어 노드 분리 | 노드 하나로 모든 호출 | 모션이 블로킹 중일 때도 제어 명령이 나가야 한다 |
| 3 | 로봇 상태를 서비스 폴링으로 읽는다 | 상태 토픽 구독 | 사용 환경에서 상태 토픽이 발행되지 않았다 |
| 4 | 그리퍼를 서비스 클라이언트로 직접 제어 | `DSR_ROBOT2`의 I/O API | API 쪽 문제를 피하고, 제어 노드에서도 같은 서비스를 쓸 수 있다 |
| 5 | 좌표를 함수 안에서 만든다 | 모듈 상수 | `posx()`는 노드가 지정된 뒤에만 쓸 수 있다 |
| 6 | UI와 백엔드 사이에 Firebase | 브라우저와 제어 PC의 직접 통신 | UI 단말에 설치가 필요 없고 네트워크 구성에 묶이지 않는다 |

각 결정의 배경과 대가는 [아키텍처 설계서 6절](docs/02-architecture.md#6-주요-설계-결정)에 있다.

---

## 7. 빠른 시작

```bash
# 1. 워크스페이스에 드라이버와 이 저장소를 둔다
mkdir -p ~/cobot_ws/src && cd ~/cobot_ws/src
git clone -b humble https://github.com/doosan-robotics/doosan-robot2.git   # 설치는 공식 안내를 따른다
git clone https://github.com/jinw00ch01/ROKEY7_FIRST_PROJECT.git cobot1

# 2. 의존성과 빌드
pip install -r cobot1/requirements.txt
cd ~/cobot_ws && colcon build --packages-select cobot1 && source install/setup.bash

# 3. 드라이버 (가상 로봇)
ros2 launch dsr_bringup2 dsr_bringup2_rviz.launch.py mode:=virtual host:=127.0.0.1 port:=12345 model:=m0609
```

드라이버가 뜬 뒤, 새 터미널에서 목적에 맞는 방법을 고른다.

| 목적 | 명령 |
|------|------|
| 한 단계만 실행 | `ros2 run cobot1 run_task --ros-args -p task:=press` |
| 전체 공정 (CLI) | `ros2 run cobot1 task_manager --ros-args -p source:=source1 -p powder:=powder1` |
| 웹 UI로 운영 | `cd ~/cobot_ws/src/cobot1/backend && python3 robot_backend.py` → 브라우저에서 `user_interface.html` |

웹 UI로 운영하려면 Firebase 서비스 계정 키가 필요하다. 키 준비, 실제 로봇 연결, 2대 운영, 문제 해결은 [설치·운영 가이드](docs/05-operations.md)에 있다.

---

## 8. 검증 현황

| 수준 | 수단 | 상태 |
|------|------|------|
| 단위 동작 | `run_task`로 단계별 단독 실행 | 수동 |
| 통합 | `task_manager`로 전체 공정 | 수동 |
| 시스템 | 웹 UI에서 주문부터 완료까지 | 수동 |
| 예외 시나리오 | 일시정지, 실제 접촉, E-STOP 후 복구 | 수동 |
| 코드 스타일 | `ament_flake8`, `ament_pep257` | 자동 — 현재 통과하지 못함 (248건, 175건) |
| 로직 단위 테스트 | — | 없음 |

실행에 영향을 주는 정적 분석 항목(구문 오류, 정의되지 않은 이름)은 0건이다.
점검 시나리오 23건과 로봇 없이 자동화할 수 있는 범위는 [테스트·검증](docs/06-testing.md)에 정리했다.

### V 모델로 본 개발과 검증

발표는 V 모델 순서로 진행했다. 왼쪽의 설계 단계마다 오른쪽의 테스트 단계가 짝을 이룬다.

| 설계 단계 | 짝이 되는 테스트 | 다룬 요구사항 | 발표에서 보인 것 |
|-----------|------------------|---------------|------------------|
| 비즈니스 요구사항 | 인수 테스트 | R7 안전 | 안전 구역 설정 |
| 시스템 요구사항 | 시스템 테스트 | R6 예외 대응 | 관리자 화면과 긴급 복구 절차 |
| 상위 설계 (시스템 구성) | 통합 테스트 | R3 · R4 · R5 | 웹 화면과 로봇의 연결 |
| 상세 설계 (순서도, 화면) | 단위 테스트 | R3 · R4 · R5 | 공정 단계별 동작 |
| 구현 | | | 노드 구성과 백엔드 흐름 |

### 단위 테스트: 단계마다 걸린 지점

| 단계 | 발표에서 짚은 관건과 대응 |
|:----:|---------------------------|
| ① 집게 | 모양이 일정하지 않은 반죽을 잡을 수 있는 그립과, 그 그립이 나오는 집게 배치 |
| ② 프레스 | 누르는 힘의 설정. 반죽은 눌리되 안전 영역 설정 때문에 충돌로 멈추지는 않아야 한다 |
| ③ 접시 | 접시를 놓는 모션이 커서 로봇이나 접시가 다른 도구에 부딪혔다. 접시가 제대로 놓일 만큼만 크고 나머지는 간결한 모션으로 바꿨다 |
| ④ 뒤집개 | 좌표 17개를 썼다. 뒤집기, 들어 올리기, 접시에 놓기에서 여러 번 실패했고 도구 위치도 여러 번 바꿨다. 제자리로 돌려놓는 동작에는 조건문을 썼다 |
| ⑤ 소스 | 병을 누르는 힘의 조절과 수평 원형 모션 |
| ⑥ 가루 | 주기 운동의 축을 둘에서 셋으로 늘렸다. 범위는 좁게, 주기는 길게 잡고 반복 횟수는 그대로 두었다 |

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/plate_good_case.jpg" alt="접시 세팅이 잘 된 경우"><br><sub>③ 접시 — 모션을 고친 뒤 접시가 다른 도구에 닿지 않고 놓인 장면. (발표 자료)</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/spatula_coordinates.jpg" alt="뒤집개 좌표를 잡기 위해 격자 위에 찍은 점"><br><sub>④ 뒤집개 — 좌표를 잡으려고 격자 위에서 시도한 지점을 표시했다. (발표 자료)</sub></td>
  </tr>
</table>

### 통합 테스트: 화면과 로봇 연결

화면의 시작 버튼 하나로 전체 공정이 이어지는지 확인했다.

<p align="center">
  <img src="docs/assets/presentation/ui_cobot_integration.jpg" alt="관리자 화면을 띄운 노트북과 로봇" width="520"><br>
  <sub>웹 화면에서 보낸 주문으로 로봇이 움직이는지 확인하는 장면. (발표 자료)</sub>
</p>

### 인수 테스트: 안전 구역

작업 공간을 세 구역으로 나눠 설정했다.

| 구역 | 설정 |
|------|------|
| 충돌 민감도 감소 구역 | 반죽을 누르는 동안에만 쓴다. 충돌 감지 민감도를 낮춰 누르는 힘이 충돌로 잡히지 않게 한다 |
| 공간 제한 구역 | 로봇의 동작 범위를 엄격하게 제한한다 |
| 협업 작업 공간 | 사람과 로봇이 함께 쓰는 공간이다. 충돌 감지 민감도를 높여 사람과의 충돌에 빠르게 반응한다 |

| 제한치 | 단독 작업 공간 | 협동 작업 공간 |
|--------|:--------------:|:--------------:|
| TCP 힘 | 125 N | 80 N |
| 충돌 민감도 | 45 % | 85 % |

<p align="center">
  <img src="docs/assets/presentation/safety_zones.jpg" alt="작업대 위에서 본 안전 구역 설정" width="720"><br>
  <sub>작업대를 위에서 본 안전 구역 (발표 자료). 파란색은 충돌 민감도 감소 구역, 빨간색은 공간 제한 구역, 노란색은 협업 작업 공간이다.</sub>
</p>

---

## 9. 한계와 다음 단계

코드를 다시 읽으며 확인한 결함과 제약을 숨기지 않고 적는다. 18건을 찾았고, 그중 웹 UI 결함 2건은 고쳤다. 남은 16건의 목록과 설명은 [회고 문서](docs/07-retrospective.md#3-알려진-이슈)에 있다.

| 구분 | 내용 | 다음 단계 |
|------|------|-----------|
| 결함 | 키오스크 단계 문구가 백엔드 단계와 한 칸 어긋난다 (KI-03) | 문구 대응 정렬 |
| 견고성 | 힘 제어·주기·나선 모션과 시간 지정 이동은 중단 후 재시도 대상이 아니다 (KI-10, KI-15) | 힘 제어 구간을 감싸는 래퍼 추가 |
| 견고성 | 도구 pick / return의 실패가 위로 전달되지 않는다 (KI-09) | 실패를 예외로 올려 공정 중단 |
| 보안 | 웹 UI에 인증이 없다 (KI-12) | Firebase Authentication, 명령 경로의 쓰기 제한 |
| 품질 | 단위 테스트와 CI가 없다 (KI-13) | 순수 로직부터 pytest로 옮기고 CI 구성 |
| 범위 | 모든 위치가 티칭 좌표다 | 비전 기반 위치 보정 |

---

## 10. 개발 이력

| 단계 | 시기 | 내용 |
|:----:|------|------|
| 0 | ~ 04-20 | 공정 단계마다 독립 스크립트로 좌표와 동작을 잡았다 |
| 1 | 04-20 | 스크립트를 `main.py`로 통합했다 |
| 2 | 04-20 ~ 04-22 | Firebase 백엔드, 대시보드, 키오스크를 붙였다. 소스·가루 단계를 추가했다 |
| 3 | 04-22 | `helpers` / `managers` / `tasks` 구조로 다시 짰다 |
| 4 | 04-22 | 일시정지와 재개를 실제 로봇 동작에 적용했다 |
| 5 | 04-23 ~ 04-24 | 상태 폴링, 4단계 복구, 그리퍼 복원, 모션 재시도를 넣었다 |
| 6 | 04-28 | `cobot1` 패키지를 단독 저장소로 공개했다 |

3단계의 리팩터링이 5단계를 가능하게 했다. 로봇 호출이 `IOManager` 한 곳에 모여 있었기 때문에, 일시정지 대기와 재시도를 그곳에만 넣어 전 공정에 적용할 수 있었다.

개발 당시의 커밋 25건은 `personal-workspace` 브랜치에 있다. 단계별 근거, 기술적 난제 6건과 해결 과정, 기여 내역은 [개발 이력과 회고](docs/07-retrospective.md)에 정리했다.

---

## 11. 문서 지도

### 주제별 문서

| 문서 | 내용 |
|------|------|
| 📋 [01. 요구사항 명세서](docs/01-requirements.md) | 제품 정의, 유스케이스, 기능·비기능 요구사항, 구현 추적표 |
| 🏗️ [02. 아키텍처 설계서](docs/02-architecture.md) | 계층 구조, 컴포넌트, ROS 2 인터페이스, 스레드 모델, 설계 결정 |
| 🥞 [03. 공정 워크플로우 상세](docs/03-workflow.md) | 6단계의 모션 단위 순서표, 좌표, 제어 파라미터 |
| 🛑 [04. 안전·복구 설계서](docs/04-safety-recovery.md) | 정지 감지, 4단계 복구 절차, 모션 재시도, 그리퍼 복원 |
| 🔧 [05. 설치·운영 가이드](docs/05-operations.md) | 설치, Firebase 설정, 실행, 2대 운영, 좌표 수정, 문제 해결 |
| ✅ [06. 테스트·검증](docs/06-testing.md) | 검증 전략, 시나리오, 자동화 현황 |
| 📝 [07. 개발 이력과 회고](docs/07-retrospective.md) | 개발 단계, 기술적 난제, 알려진 이슈, 로드맵 |

### 디렉토리별 상세 문서

| 디렉토리 | 문서 | 내용 |
|----------|------|------|
| [`backend/`](backend/) | [백엔드 서버와 웹 UI](backend/README.md) | Firebase 데이터 규약, `robot_backend.py` 구조, 대시보드·키오스크 동작 |
| [`cobot1/helpers/`](cobot1/helpers/) | [장치 추상화 계층](cobot1/helpers/README.md) | `IOManager`, 그리퍼 프리셋, 래퍼 모션, 좌표 체계 |
| [`cobot1/managers/`](cobot1/managers/) | [조율 계층](cobot1/managers/README.md) | `ToolManager`, `ObjectManager`, `TaskManagerNode`, 단계 단독 실행 |
| [`cobot1/tasks/`](cobot1/tasks/) | [작업 계층](cobot1/tasks/README.md) | 태스크 6종의 제어 기법과 선택 이유 |
| [`cobot1/requirement/`](cobot1/requirement/) | [원본 요구사항 메모](cobot1/requirement/README.md) | 개발 중 작성한 메모와 대응 구현 |
| [`script/`](script/) | [보조 도구](script/README.md) | 로봇 모니터 GUI |

### 발표와 시연

| 자료 | 내용 |
|------|------|
| 🎬 [시연 영상 (YouTube)](https://youtu.be/jMjsvoHvxIU) | 프로젝트 시연 영상 |
| 🖼️ [`docs/assets/presentation/`](docs/assets/presentation/) | 프로젝트 발표 「Fairy Rokey Cakey」에서 가져온 구성도, 화면, 그래프, 현장 사진 |

읽는 순서와 용어 정리는 [문서 인덱스](docs/README.md)에 있다.

---

## 12. 저장소 구조

```
cobot1/                              ← 저장소 루트 = ROS 2 패키지
├── README.md                        이 문서
├── docs/                            주제별 기술 문서 (01 ~ 07)
│   └── assets/                      시연 GIF, 도식, 결과 사진
│       └── presentation/            발표 자료에서 가져온 그림
│
├── cobot1/                          파이썬 패키지
│   ├── helpers/
│   │   ├── io_manager.py            모션·그리퍼·센서 래퍼, 일시정지 대기, 재시도
│   │   └── pose_manager.py          로봇 설정, 관절 좌표 5개, 작업 좌표 47개
│   ├── managers/
│   │   ├── task_manager_node.py     전체 공정 실행 노드
│   │   ├── run_single_task.py       단계 단독 실행
│   │   ├── tool_manager.py          도구 5종 pick / return
│   │   └── object_manager.py        접시 pick & place
│   ├── tasks/
│   │   ├── dough_task.py            ① 반죽 배치
│   │   ├── press_task.py            ② 프레스
│   │   ├── plate_setting_task.py    ③ 접시 세팅
│   │   ├── flip_task.py             ④ 뒤집기 · 플레이팅
│   │   ├── source_task.py           ⑤ 소스
│   │   └── powder_task.py           ⑥ 가루
│   ├── requirement/                 원본 요구사항 메모
│   ├── main.py                      레거시 전체 공정
│   └── *_test.py                    레거시 단계별 스크립트 6개
│
├── backend/
│   ├── robot_backend.py             Firebase 연동 서버, 정지 감지와 복구
│   ├── index.html · index.css       관리자 대시보드
│   └── user_interface.html · .css   고객 키오스크
│
├── script/
│   └── robot_gui.py                 로봇 모니터 GUI
│
├── test/                            코드 스타일 검사
├── setup.py · package.xml           ROS 2 패키지 설정
├── requirements.txt                 파이썬 의존성
└── LICENSE                          Apache License 2.0
```

---

<div align="center">

**라이선스** — [Apache License 2.0](LICENSE)

</div>
