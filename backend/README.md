# backend — 백엔드 서버와 웹 UI

[← 메인 README](../README.md) · [문서 인덱스](../docs/README.md)

웹 화면과 로봇을 잇는 부분이다. 파이썬 서버 하나와 정적 웹 페이지 두 개로 이뤄져 있고, 셋은 Firebase Realtime Database의 같은 경로를 통해서만 대화한다.

| 파일 | 역할 |
|------|------|
| [`robot_backend.py`](robot_backend.py) | Firebase 명령을 받아 공정을 실행하고, 로봇 상태를 감시해 Firebase에 올린다. 정지 복구를 수행한다 |
| [`index.html`](index.html) + [`index.css`](index.css) | 관리자 대시보드 |
| [`user_interface.html`](user_interface.html) + [`user_interface.css`](user_interface.css) | 고객 키오스크 |
| `팬케이크요정.png` | 키오스크 캐릭터 이미지 |
| [`firebase URL.txt`](firebase%20URL.txt) | 웹 앱 설정 스니펫 메모 |
| 서비스 계정 키 (`*.json`) | 백엔드 인증용. 저장소에 포함되지 않는다 |

실행 방법은 [설치·운영 가이드](../docs/05-operations.md#a-웹-ui--백엔드)에, 정지와 복구의 설계는 [안전·복구 설계서](../docs/04-safety-recovery.md)에 있다.
이 문서는 **데이터 규약**과 **각 파일의 내부 구조**를 다룬다.

---

## 1. Firebase 데이터 규약

### 1.1 경로 구조

```
/
├── robot_status                      ← 백엔드가 쓰고, UI가 구독한다
│   ├── is_running              bool    공정 진행 중
│   ├── is_paused               bool    일시정지 또는 정지 상태
│   ├── is_collided             bool    충돌(보호정지) 감지
│   ├── is_safety_stopped       bool    보호정지 또는 서보 OFF
│   ├── is_emergency_stopped    bool    비상정지
│   ├── status_text             string  현재 단계 또는 상태 문구
│   ├── selected_source         string  주문의 소스 선택값
│   ├── selected_powder         string  주문의 가루 선택값
│   └── last_update_timestamp   number  갱신 시각 (Unix 초)
│
└── robot_commands                    ← UI가 push하고, 백엔드가 읽은 뒤 지운다
    ├── start_requests
    │   └── {pushId}: { source, powder, requested_at, ... }
    └── control_requests
        └── {pushId}: { command, requested_at, ... }
```

**방향이 한쪽으로만 흐른다.** UI는 `robot_status`에 쓰지 않고, 백엔드는 `robot_commands`에 쓰지 않는다(지우기만 한다).
화면의 버튼 상태는 버튼을 눌렀다는 사실이 아니라 `robot_status`에 반영된 결과로 바뀐다. 화면을 여러 개 띄워도 모두 같은 상태를 보는 이유다.

### 1.2 시작 요청

| 필드 | 값 | 설명 |
|------|----|------|
| `source` | `선택없음` 또는 `블루베리맛 소스` | `선택없음`이 아니면 소스 단계를 수행한다 |
| `powder` | `선택없음` 또는 `팝핑 캔디 가루` | `선택없음`이 아니면 가루 단계를 수행한다 |
| `requested_at` | 서버 타임스탬프 | |
| `requested_from` | `user-kiosk` 또는 `web-button` | 보낸 화면. 키오스크 / 대시보드 |

백엔드는 공정이 돌고 있지 않을 때만 이 큐를 본다. 큐의 첫 항목을 꺼내 지우고 태스크 스레드를 만든다.
공정 중에 들어온 요청은 큐에 남아 있다가 현재 공정이 끝난 뒤 처리된다.

### 1.3 제어 명령

| `command` | 보내는 곳 | 백엔드의 처리 |
|-----------|-----------|---------------|
| `pause` | 대시보드 `일시 정지` | `pause` 이벤트 set, `MovePause` 호출 |
| `resume` | 대시보드 `재개` | `pause`·`collide` 이벤트 clear, `MoveResume` 호출 |
| `resume_collision` | 대시보드 충돌 모달 | 보호정지 상태면 4단계 복구, 아니면 `MoveResume`만 |
| `release_safety_stop` | 대시보드 안전 제어 영역, 안전정지 모달 | 4단계 복구 (`SetRobotControl(2)`) |
| `release_emergency_stop` | 대시보드 안전 제어 영역, 비상정지 모달 | 4단계 복구 (`SetRobotControl(3)`) |
| `simulate_collision` | (현재 UI에 버튼 없음) | `collide`·`pause` 이벤트 set, `MoveStop` 즉시 정지 |

제어 큐는 공정 진행 여부와 관계없이 0.1초마다 확인한다. 한 번에 읽힌 명령은 모두 순서대로 처리하고 하나씩 지운다. 알 수 없는 명령은 경고를 남기고 지운다.

### 1.4 `status_text`가 가질 수 있는 값

| 값 | 쓰는 시점 |
|----|-----------|
| `대기 중` | 백엔드 시작 직후, 공정 없이 대기 상태로 복귀했을 때 |
| `작동 준비 중` | 주문을 받아 태스크 스레드가 시작됐을 때 |
| `작업 1/6: 반죽 집기` ~ `작업 6/6: 가루 뿌리기` | 각 단계 진입 시 |
| `완료 - 대기 중` | 공정 정상 종료 |
| `오류 발생: <예외 메시지>` | 단계에서 예외 발생 |
| `일시 정지됨` | `pause` 명령 처리, 단계 사이 대기 중 |
| `작동 재개 중...` | `resume` 명령 처리, 공정 중 대기 상태로 복귀 |
| `충돌 감지됨!` | 보호정지 감지, `simulate_collision` |
| `충돌/오류 발생 - 조치 필요` | 단계 사이에서 충돌 상태로 대기 중 |
| `충돌 해제 - 작동 재개 중...` | `resume_collision` 처리 |
| `안전정지 해제 - 작동 재개` | `release_safety_stop` 처리 |
| `비상정지 발생 (빨간불)` | 비상정지 감지 |
| `비상정지 해제 - 작동 재개` | `release_emergency_stop` 처리 |
| `서보 OFF - 복구 필요` | 서보 OFF 감지 |
| `서버 종료됨` | `Ctrl+C`로 종료 |

키오스크는 이 문자열에 `작업 1`, `완료`, `충돌` 같은 낱말이 들어 있는지를 보고 화면을 바꾼다. 문구를 고칠 때는 `user_interface.html`의 조건문도 함께 봐야 한다.

---

## 2. `robot_backend.py`

### 2.1 구성

| 구역 | 주요 함수 | 내용 |
|------|-----------|------|
| 설정 | `SIMULATION_MODE`, `SERVICE_ACCOUNT_KEY_PATH`, `DATABASE_URL` | 실행 모드와 Firebase 접속 정보 |
| 상태 | `is_running`, `threading.Event` 4개 | 스레드 사이의 공유 상태 |
| 제어 서비스 | [`call_control_service()`](robot_backend.py#L47) | 제어 노드로 서비스를 호출하고 완료를 기다린다 |
| 복구 보조 | [`_restore_gripper()`](robot_backend.py#L73), [`_reinitialize_robot()`](robot_backend.py#L101) | 그리퍼 재출력, 모드 재설정 |
| Firebase | `init_firebase()`, `update_status()` | 연결과 상태 갱신 |
| 상태 감시 | [`_process_robot_state()`](robot_backend.py#L161), [`_poll_robot_state_loop()`](robot_backend.py#L202) | 로봇 상태 폴링과 이벤트 설정 |
| 공정 실행 | [`run_robot_task()`](robot_backend.py#L249) | 단계 목록 구성과 순차 실행 |
| 진입점 | [`main()`](robot_backend.py#L327) | 초기화와 명령 처리 루프 |

### 2.2 시작 순서

```mermaid
flowchart TD
    A["Firebase 연결"] --> B["남은 명령 큐 삭제<br/>이벤트 4개 clear"]
    B --> C["rclpy.init<br/>DR_init에 로봇 ID · 모델 지정"]
    C --> D["태스크 노드 robot_backend 생성<br/>DR_init.__dsr__node = node"]
    D --> E["IOManager 생성<br/>pause_check · interrupt_check 콜백 연결"]
    E --> F["로봇 초기화<br/>MANUAL → Tool/TCP 설정 → AUTONOMOUS"]
    F --> G["제어 노드 robot_control 생성<br/>서비스 클라이언트 8개"]
    G --> H["제어 노드 spin 스레드 시작"]
    H --> I["상태 폴링 스레드 시작"]
    I --> J["status_text = 대기 중<br/>명령 처리 루프 진입"]
```

이전 실행에서 남은 명령을 먼저 지우는 이유는, 백엔드가 꺼져 있는 동안 누군가 누른 시작 버튼이 서버를 켜자마자 실행되는 일을 막기 위해서다.

### 2.3 명령 처리 루프

메인 스레드는 0.1초마다 다음을 반복한다.

1. `control_requests`를 읽어 모든 명령을 처리하고 지운다.
2. 공정이 돌고 있지 않으면 `start_requests`를 읽는다. 항목이 있으면 첫 번째를 꺼내 지우고, `pause`·`collide` 이벤트를 내린 뒤 태스크 스레드를 만든다.

Firebase 읽기가 실패하면 로그를 남기고 빈 큐로 간주해 다음 주기로 넘어간다. 네트워크가 잠깐 끊겨도 서버가 죽지 않는다.

### 2.4 공정 실행 — `run_robot_task()`

단계는 `(상태 문구, 실행 함수)` 쌍의 목록으로 구성된다.

```python
steps = [
    ("작업 1/6: 반죽 집기",     lambda: (tool_mgr.pick_tool('tongs'),
                                         dough.place_dough_with_tongs(),
                                         tool_mgr.return_tool('tongs'))),
    ("작업 2/6: 프레스 누르기", ...),
    ("작업 3/6: 접시 배치",     ...),
    ("작업 4/6: 뒤집개 작업",   ...),
]
if source != "선택없음": steps.append(("작업 5/6: 소스 뿌리기", ...))
if powder != "선택없음": steps.append(("작업 6/6: 가루 뿌리기", ...))
```

각 단계를 시작하기 전에 `pause` 또는 `collide` 이벤트가 서 있으면 내려갈 때까지 0.5초 간격으로 기다린다.
단계 안에서 예외가 나면 스택 트레이스를 로그에 남기고 `status_text`를 `오류 발생: ...`으로 바꾼 뒤 공정을 끝낸다. 어느 경우든 `is_running`은 `False`로 돌아간다.

`ToolManager`와 `ObjectManager`는 주문마다 새로 만든다. 이전 주문에서 남은 "들고 있는 도구"나 "접시 배치 완료" 상태가 다음 주문에 넘어가지 않는다.

### 2.5 제어 서비스 호출 — `call_control_service()`

```python
future = client.call_async(request)
start = time.time()
while not future.done() and (time.time() - start) < timeout:
    time.sleep(0.05)
```

`spin_until_future_complete`를 쓰지 않는다. 제어 노드는 이미 전용 스레드에서 spin되고 있으므로, 호출한 쪽은 future가 끝나기만 기다리면 된다.
서비스가 1초 안에 준비되지 않거나 응답이 제한 시간(기본 3초)을 넘으면 `False`를 돌려주고 넘어간다. 복구 절차의 한 단계가 실패해도 다음 단계를 시도한다.

### 2.6 설정값

| 이름 | 기본값 | 의미 |
|------|--------|------|
| `SIMULATION_MODE` | `False` | `True`면 ROS 2 초기화를 건너뛴다. 제어 명령과 상태 갱신만 로봇 없이 확인할 수 있다 ([KI-16](../docs/07-retrospective.md#3-알려진-이슈)) |
| 명령 큐 폴링 간격 | 0.1초 | 메인 루프 끝의 `time.sleep(0.1)` |
| 상태 폴링 간격 | 0.1초 | `_poll_robot_state_loop()` 끝의 `time.sleep(0.1)` |
| 제어 서비스 제한 시간 | 3초 (복구 절차는 5초, 그리퍼 출력은 2초) | `call_control_service(timeout=...)` |

---

## 3. 관리자 대시보드 — `index.html`

### 3.1 화면 구성

| 영역 | 요소 | 동작 |
|------|------|------|
| 상태 | 현재 상태 문구, 남은 시간 | `status_text`를 그대로 표시 |
| 주문 | 소스 선택, 가루 선택, `시작` | `start_requests`에 push |
| 제어 | `일시 정지`, `재개` | `control_requests`에 push |
| 표시등 | 안전정지(노란색), 비상정지(빨간색) | `is_safety_stopped`, `is_emergency_stopped` |
| 안전 제어 | `안전정지(노란불) 해제`, `비상정지(빨간불) 해제` | `control_requests`에 push |
| 모달 | 충돌, 안전정지, 비상정지 | 해당 플래그가 서면 자동으로 뜬다 |

### 3.2 버튼 활성화 규칙

모든 버튼의 활성 상태는 `updateButtonStates()` 한 곳에서, Firebase에서 받은 다섯 플래그로 계산한다.

| 버튼 | 활성 조건 |
|------|-----------|
| `시작`, 소스·가루 선택 | 공정 중이 아니고, 어떤 정지 상태도 아닐 때 |
| `일시 정지` | 공정 중이고, 일시정지·충돌·안전정지·비상정지가 아닐 때 |
| `재개` | 공정 중이고 일시정지 상태이며, 충돌·안전정지·비상정지가 아닐 때 |
| `안전정지 해제` | 안전정지 상태일 때만 |
| `비상정지 해제` | 비상정지 상태일 때만 |

보호정지 상태에서는 `재개`가 비활성이다. 보호정지는 `MoveResume`만으로 풀리지 않으므로, 4단계 절차를 수행하는 버튼만 누를 수 있게 한 것이다.

### 3.3 모달 우선순위

보호정지가 감지되면 `is_collided`와 `is_safety_stopped`가 함께 선다. 이때는 충돌 모달만 띄우고 안전정지 모달은 숨긴다.
서보 OFF처럼 `is_safety_stopped`만 선 경우에 안전정지 모달이 뜬다.

---

## 4. 고객 키오스크 — `user_interface.html`

<p align="center">
  <img src="../docs/assets/01_kiosk_robot_sync.gif" alt="키오스크 화면과 로봇 공정의 연동 시연" width="720"><br>
  <sub>키오스크 진행 화면(오른쪽 아래)과 로봇 공정의 연동. 집게로 반죽을 놓고 프레스로 누르는 동안 화면의 팬케이크 그림이 함께 바뀐다.</sub>
</p>

### 4.1 화면 흐름

```mermaid
flowchart LR
    W["환영 화면<br/>먹고가기 · 포장하기"] --> O["토핑 선택<br/>시럽 · 마법 가루"]
    O -->|"굽기 시작"| P["진행 화면<br/>단계별 애니메이션"]
    P -->|"완료"| C["완성 모달<br/>30초 카운트다운"]
    C --> W
    P -.->|"정지 감지"| E["오류 모달"]
    E -.->|"닫기"| P
    O -.->|"🏠"| W
    P -.->|"🏠"| W
```

한 페이지 안에서 `.page` 요소 세 개의 `active` 클래스를 바꿔 화면을 전환한다.

### 4.2 진행 화면의 애니메이션

그릴과 접시가 그려진 장면 위에서 팬케이크 요소의 CSS 클래스를 바꿔 장면을 진행한다.

| `status_text`에 포함된 말 | 팬케이크 클래스 | 그 밖의 효과 |
|----------------------------|-----------------|--------------|
| `작업 1` | `state-drop` | 반죽이 그릴에 나타난다 |
| `작업 2` | `state-drop state-press` | 납작해진다 |
| `작업 3` | `… state-flip` | 뒤집힌다 |
| `작업 4` | 1.8초 뒤 `state-move` | 화살표가 나타나고 접시로 이동한다 |
| `작업 5` | — | 소스 레이어(SVG 경로)가 그려진다. 블루베리맛이면 보라색 |
| `작업 6` | — | 가루 입자 45개가 떨어진다 |
| `완료` | — | 1.5초 뒤 완성 문구, 다시 1초 뒤 완성 모달 |

소스는 SVG `<path>`에 광택 필터를 입힌 것이고, 가루는 무작위 크기·위치·지연 시간을 가진 `div` 입자다.

### 4.3 음성 안내

Web Speech API(`speechSynthesis`)로 한국어 음성을 재생한다.

| 시점 | 안내 |
|------|------|
| 주문 방식 선택 | 선택한 방식과 다음 할 일 |
| 토핑 선택 | 선택한 항목 이름 |
| 각 단계 진입 | 단계 설명 (단계마다 한 번만) |
| 완료 | 완성 안내 |
| 충돌 감지 | 주의 안내 |

같은 `status_text`가 여러 번 들어와도 반복해서 읽지 않도록 `lastSpokenTask`로 마지막에 읽은 단계를 기억한다. 새 음성을 시작할 때는 이전 음성을 끊는다.

### 4.4 새로 고침 복원

진행 중에 브라우저를 새로 고치거나 대시보드에 다녀와도 진행 화면이 유지된다.

- 저장: 현재 페이지, 선택한 토핑, 팬케이크 클래스, 화살표 표시 여부, 마지막 단계 문구를 `localStorage`에 둔다.
- 복원: 페이지를 열 때 `robot_status/is_running`을 한 번 읽는다. 공정 중이고 저장된 페이지가 진행 화면이면 저장된 상태로 되돌린다. 아니면 저장값을 지우고 환영 화면에서 시작한다.

### 4.5 정지 상태의 표시

| 플래그 | 화면 반응 |
|--------|-----------|
| `is_collided` | 오류 모달, 애니메이션 정지, 음성 안내. 해제되면 모달이 닫히고 애니메이션이 이어진다 |
| `is_safety_stopped` | 오류 모달, 애니메이션 정지 |
| `is_emergency_stopped` | 오류 모달, 애니메이션 정지 |
| `is_paused` | 애니메이션 정지. 해제되면 이어진다 |

오류 모달의 `닫기`는 모달만 닫는다. 복구는 화면 구석의 ⚙️ 버튼으로 들어가는 대시보드에서만 할 수 있다.

---

## 5. 두 화면의 차이

| | 키오스크 | 대시보드 |
|---|----------|----------|
| 사용자 | 고객 | 관리자 |
| 할 수 있는 것 | 주문 | 주문, 일시정지, 재개, 정지 해제 |
| 상태 표시 | 순화한 문구, 애니메이션, 음성 | 백엔드 문구 그대로, 표시등 |
| 정지 시 | 알림만 | 알림과 해제 버튼 |
| 시작 요청의 `requested_from` | `user-kiosk` | `web-button` |

---

## 6. 알려진 제약

이 디렉토리와 관련된 항목만 추렸다. 전체 목록과 설명은 [회고 문서](../docs/07-retrospective.md#3-알려진-이슈)에 있다.

| ID | 내용 |
|----|------|
| KI-03 | 키오스크 단계 문구가 백엔드 단계와 한 칸 어긋난다 |
| KI-05 | 남은 시간 표시가 동작하지 않는다 |
| KI-12 | 웹 UI에 인증이 없다 |
| KI-16 | `SIMULATION_MODE`에서는 공정을 실행할 수 없다 |
