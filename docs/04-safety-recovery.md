# 04. 안전·복구 설계서

[← 03. 공정 워크플로우](03-workflow.md) · [문서 인덱스](README.md) · 다음: [05. 설치·운영 가이드 →](05-operations.md)

협동 로봇은 사람과 같은 공간에서 움직인다. 이 시스템이 풀어야 했던 문제는 "멈추는 것"이 아니라 **"멈춘 뒤에 공정을 처음부터 다시 하지 않고 이어 가는 것"**이었다.
멈추는 일은 컨트롤러가 한다. 이 문서는 그 뒤에 소프트웨어가 하는 일을 설명한다.

관련 코드는 [`backend/robot_backend.py`](../backend/robot_backend.py)와 [`cobot1/helpers/io_manager.py`](../cobot1/helpers/io_manager.py)에 있다.

---

## 1. 정지의 종류

| 구분 | 원인 | 컨트롤러 LED | 누가 멈추는가 | 해제 방법 |
|------|------|:------------:|---------------|-----------|
| 일시정지 | 관리자가 대시보드에서 `일시 정지` 클릭 | 변화 없음 | 백엔드 (`MovePause`) | 대시보드 `재개` |
| 보호정지 (안전정지) | 충돌 등 외력 감지 | 노란색 | 컨트롤러 | 대시보드 `충돌 해제 및 재개` 또는 `안전정지 해제` |
| 비상정지 | E-STOP 버튼 | 빨간색 | 컨트롤러 (전원 차단) | 버튼을 물리적으로 푼 뒤 대시보드 `비상정지 해제` |
| 서보 OFF | 비상정지 버튼을 푼 직후 등 | 빨간색 | 컨트롤러 | 대시보드 `안전정지 해제` 또는 `비상정지 해제` |

일시정지만 소프트웨어가 시작한다. 나머지는 컨트롤러가 먼저 멈추고, 백엔드는 상태 폴링으로 그 사실을 **알아챈다**.

---

## 2. 감지 — 로봇 상태 폴링

상태 폴링 스레드([`_poll_robot_state_loop()`](../backend/robot_backend.py#L202))가 `GetRobotState` 서비스를 0.1초 간격으로 호출하고,
돌아온 상태 코드를 [`_process_robot_state()`](../backend/robot_backend.py#L161)가 처리한다.

| 상태 코드 | 코드의 해석 | 설정하는 이벤트 | 추가 동작 | `status_text` |
|-----------|-------------|------------------|-----------|---------------|
| 5, 10 | 보호정지 | `safety_stop` + `collide` + `pause` | 그리퍼 즉시 복원 | `충돌 감지됨!` |
| 6, 7 | 비상정지 | `emergency_stop` + `pause` | 그리퍼 즉시 복원 | `비상정지 발생 (빨간불)` |
| 3, 11 | 서보 OFF | `safety_stop` + `pause` | 그리퍼 즉시 복원 | `서보 OFF - 복구 필요` |
| 1 | 대기 (정상) | 서 있던 정지 이벤트를 모두 해제 | — | `작동 재개 중...` 또는 `대기 중` |

각 분기는 해당 이벤트가 아직 서 있지 않을 때만 실행된다. 같은 정지를 폴링할 때마다 다시 처리하지 않는다.
서보 OFF 분기는 보호정지나 비상정지 이벤트가 이미 서 있으면 건너뛴다. 비상정지 버튼을 풀면 상태가 6에서 3으로 바뀌는데, 이때 새 정지로 잘못 처리하지 않기 위해서다.

> **상태 코드에 관한 주의.** 참고 자료 [`crash_lecture.md`](../cobot1/requirement/crash_lecture.md)의 상태표는 9를 `STATE_SAFE_STOP2`, 10을 `STATE_SAFE_OFF2`, 7을 `STATE_HOMMING`으로 적고 있다.
> 현재 코드는 10을 보호정지로, 11을 서보 OFF로, 7을 비상정지로 묶는다. 실제 운용에서 확인된 5(보호정지), 6(비상정지), 3(서보 OFF), 1(대기)의 처리에는 문제가 없지만,
> 보조 코드의 묶음은 다시 확인할 필요가 있다 ([KI-04](07-retrospective.md#3-알려진-이슈)).

---

## 3. 이벤트 모델

정지 상태는 `threading.Event` 네 개로 표현된다. 네 개 모두 Firebase의 `robot_status`에 그대로 반영된다.

| 이벤트 | Firebase 필드 | 세우는 곳 | 내리는 곳 |
|--------|---------------|-----------|-----------|
| `pause_event` | `is_paused` | `pause` 명령, 모든 정지 감지 | `resume`, 각 해제 명령, 대기 상태 복귀, 새 주문 시작 |
| `collide_event` | `is_collided` | 보호정지 감지, `simulate_collision` 명령 | `resume`, `resume_collision`, 대기 상태 복귀, 새 주문 시작 |
| `safety_stop_event` | `is_safety_stopped` | 보호정지·서보 OFF 감지 | `resume_collision`, `release_safety_stop`, 대기 상태 복귀 |
| `emergency_stop_event` | `is_emergency_stopped` | 비상정지 감지 | `release_emergency_stop`, 대기 상태 복귀 |

```mermaid
stateDiagram-v2
    state "실행 중" as RUN
    state "일시정지" as PAUSE
    state "보호정지 (노란불)" as SAFE
    state "비상정지 (빨간불)" as ESTOP
    state "서보 OFF" as SOFF
    state "복구 절차 수행 중" as REC

    [*] --> RUN
    RUN --> PAUSE: pause 명령
    PAUSE --> RUN: resume 명령

    RUN --> SAFE: 상태 5 감지
    SAFE --> REC: resume_collision 또는 release_safety_stop

    RUN --> ESTOP: 상태 6 감지
    ESTOP --> SOFF: 사람이 버튼 해제 (상태 3)
    SOFF --> REC: release_emergency_stop

    REC --> RUN: 4단계 절차 완료
    RUN --> [*]: 공정 완료
```

태스크 스레드는 이 이벤트들을 두 시점에서 본다.

1. **단계와 단계 사이** — `run_robot_task()`의 루프가 `pause` 또는 `collide`가 서 있으면 다음 단계로 넘어가지 않는다.
2. **모션과 모션 사이** — `IOManager`가 모든 `move_*_safe()` 직전에 `pause_check()`를 호출한다. 네 이벤트가 모두 내려갈 때까지 여기서 멈춘다.

---

## 4. 일시정지와 재개

```mermaid
sequenceDiagram
    autonumber
    actor 관리자
    participant UI as index.html
    participant FB as Firebase
    participant MAIN as 백엔드 메인 스레드
    participant CN as 제어 노드
    participant DRV as 드라이버
    participant TASK as 태스크 스레드

    Note over TASK,DRV: movel 실행 중 (블로킹)
    관리자->>UI: 일시 정지 클릭
    UI->>FB: control_requests push {command: pause}
    MAIN->>FB: 큐 조회
    MAIN->>MAIN: pause_event.set()
    MAIN->>CN: MovePause
    CN->>DRV: /dsr01/motion/move_pause
    Note over DRV: 로봇이 경로 위에서 멈춘다
    MAIN->>FB: is_paused = true

    관리자->>UI: 재개 클릭
    UI->>FB: control_requests push {command: resume}
    MAIN->>FB: 큐 조회
    MAIN->>MAIN: pause_event.clear()
    MAIN->>CN: MoveResume
    CN->>DRV: /dsr01/motion/move_resume
    Note over DRV: 멈춘 지점부터 같은 모션을 이어 간다
    DRV-->>TASK: movel 반환
    TASK->>TASK: _was_interrupted() → False, 다음 모션으로
```

일시정지 동안 태스크 스레드의 `movel` 호출은 반환되지 않고 그대로 기다린다. 재개하면 같은 호출이 끝까지 진행된 뒤 반환된다.
일시정지와 재개 명령은 **제어 노드**를 거쳐 나가므로, 태스크 노드가 모션 호출에 묶여 있어도 전달된다 ([ADR-2](02-architecture.md#adr-2-백엔드에서-태스크-노드와-제어-노드를-분리)).

모션과 모션 사이에서 일시정지가 걸린 경우에는 `pause_check()`가 다음 모션의 시작을 막는다.

---

## 5. 보호정지 복구

### 5.1 4단계 절차

`resume_collision`(충돌 모달의 버튼)과 `release_safety_stop`(안전 제어 영역의 버튼)은 같은 절차를 수행한다.

```mermaid
sequenceDiagram
    autonumber
    actor 관리자
    participant UI as index.html
    participant MAIN as 백엔드 메인 스레드
    participant POLL as 상태 폴링 스레드
    participant CN as 제어 노드
    participant DRV as 드라이버 · 컨트롤러
    participant TASK as 태스크 스레드

    Note over DRV: 외력 감지 → 보호정지 (상태 5, 노란불)
    POLL->>CN: GetRobotState
    CN-->>POLL: 5
    POLL->>POLL: safety_stop · collide · pause 이벤트 set
    POLL->>CN: 그리퍼 핀 3개 재출력
    POLL-->>UI: is_collided = true (Firebase 경유)
    Note over UI: 충돌 모달 표시

    관리자->>관리자: 외력 원인 제거, 주변 확인
    관리자->>UI: 충돌 해제 및 재개 클릭
    UI-->>MAIN: resume_collision (Firebase 경유)

    MAIN->>CN: [1/4] DrlStop(stop_mode=0)
    Note over MAIN: 3초 대기
    MAIN->>CN: [2/4] SetRobotControl(2) — 보호정지 리셋
    Note over MAIN: 3초 대기
    MAIN->>MAIN: [3/4] 재초기화<br/>Tool/TCP 검증 플래그 리셋
    MAIN->>CN: SetRobotMode(MANUAL) → 0.5초 → SetRobotMode(AUTONOMOUS) → 2초
    MAIN->>CN: 그리퍼 핀 3개 재출력
    MAIN->>CN: [4/4] MoveResume

    MAIN->>MAIN: safety_stop · collide · pause 이벤트 clear
    Note over TASK: pause_check() 통과
    TASK->>DRV: 중단됐던 모션을 처음부터 다시 실행
```

| 단계 | 호출 | 목적 |
|------|------|------|
| 1/4 | `DrlStop` (`stop_mode = 0`), 3초 대기 | 보호정지로 멈춘 모션 호출이 드라이버 안에서 반환되지 않고 남아 있을 수 있다. 이를 풀어 준다 |
| 2/4 | `SetRobotControl(2)`, 3초 대기 | 컨트롤러의 보호정지를 리셋해 대기 상태로 돌린다 |
| 3/4 | [`_reinitialize_robot()`](../backend/robot_backend.py#L101) | 로봇 모드를 다시 AUTONOMOUS로 올리고 그리퍼 출력을 복원한다 |
| 4/4 | `MoveResume` | 모션 재개를 요청한다 |

### 5.2 재초기화가 하는 일

`_reinitialize_robot()`은 메인 스레드에서 실행되므로 태스크 노드를 건드리지 않는다. 모든 호출이 제어 노드를 거친다.

1. `IOManager.invalidate_tool_tcp()` — Tool/TCP 검증 플래그를 내린다. 다음 모션 직전에 태스크 스레드가 다시 검증하고, 값이 비어 있으면 다시 설정한다.
2. `SetRobotMode(0)` → 0.5초 → `SetRobotMode(1)` → 2초 — MANUAL을 거쳐 AUTONOMOUS로 전환한다.
3. `_restore_gripper()` — 마지막 그리퍼 프리셋의 핀 값을 다시 출력한다.

Tool/TCP를 여기서 직접 설정하지 않는 이유는 `set_tool` / `set_tcp`가 `DSR_ROBOT2` API이고, 이 API는 태스크 노드를 spin하기 때문이다.
메인 스레드에서 부르면 [ADR-2](02-architecture.md#adr-2-백엔드에서-태스크-노드와-제어-노드를-분리)에서 피하려던 충돌이 다시 생긴다.
그래서 플래그만 내려 두고, 실제 설정은 태스크 스레드가 다음 모션 직전에 하도록 미룬다.

### 5.3 시뮬레이션 충돌

`simulate_collision` 명령은 `collide`와 `pause` 이벤트를 세우고 `MoveStop`(`stop_mode = 1`, 즉시 정지)을 보낸다.
이 경우 `safety_stop` 이벤트는 서지 않으므로, `resume_collision`은 4단계 절차 없이 `MoveResume`만 호출한다.
현재 대시보드에는 이 명령을 보내는 버튼이 없다. 백엔드에만 남아 있는 테스트용 경로다.

---

## 6. 비상정지 복구

비상정지는 소프트웨어만으로 풀 수 없다. 사람이 버튼을 먼저 풀어야 한다.

```mermaid
sequenceDiagram
    autonumber
    actor 관리자
    participant BTN as E-STOP 버튼
    participant UI as index.html
    participant MAIN as 백엔드 메인 스레드
    participant POLL as 상태 폴링 스레드
    participant CN as 제어 노드
    participant DRV as 드라이버 · 컨트롤러

    관리자->>BTN: 누름
    Note over DRV: 비상정지 (상태 6, 빨간불)
    POLL->>POLL: emergency_stop · pause 이벤트 set
    POLL->>CN: 그리퍼 핀 3개 재출력
    Note over UI: 비상정지 모달 표시

    관리자->>BTN: 시계 방향으로 돌려 해제
    Note over DRV: 상태 6 → 3 (서보 OFF)
    관리자->>UI: 비상정지 해제 클릭
    UI-->>MAIN: release_emergency_stop

    MAIN->>CN: [1/4] DrlStop(stop_mode=0)
    Note over MAIN: 1초 대기
    MAIN->>CN: [2/4] SetRobotControl(3) — 서보 ON
    Note over MAIN: 3초 대기 (브레이크 해제)
    MAIN->>MAIN: [3/4] 재초기화 (5.2와 동일)
    MAIN->>CN: [4/4] MoveResume

    MAIN->>MAIN: emergency_stop · pause 이벤트 clear
```

보호정지 복구와 다른 점은 두 가지다.

| | 보호정지 | 비상정지 |
|---|----------|----------|
| 선행 조건 | 외력 제거 | 물리 버튼 해제 |
| 2단계 호출 | `SetRobotControl(2)` — 보호정지 리셋 | `SetRobotControl(3)` — 서보 ON |
| 1단계 뒤 대기 | 3초 | 1초 |

---

## 7. 모션 재시도 — `IOManager`

복구 절차가 끝나도, 정지 순간에 실행 중이던 모션은 목표에 도달하지 못한 채 끝나 있다. 이를 메우는 것이 `move_*_safe()`의 재시도 루프다.

```python
def move_line_safe(self, pos, ...):
    while True:
        self._wait_if_paused()        # ① 정지 중이면 풀릴 때까지 대기
        self._ensure_tool_tcp()       # ② Tool/TCP 검증 (필요하면 재설정)
        movel(pos, ...)
        mwait()
        if not self._was_interrupted():   # ③ 방금 모션이 중단된 것인가?
            break                         #    아니면 정상 종료
        # 중단됐다면 루프를 돌아 같은 목표로 다시 이동
```

`movej`, `movel`, `movec`, `movesx` 래퍼가 모두 같은 구조다.

### 7.1 중단 판정의 경쟁 조건

모션 호출이 반환됐을 때, 그것이 "목표에 도달해서"인지 "보호정지로 끊겨서"인지 호출 결과만으로는 알 수 없다. 그래서 정지 이벤트를 본다.
그런데 이벤트를 세우는 것은 다른 스레드(상태 폴링)이고 0.1초 간격으로 돈다. 모션이 끊긴 직후에 확인하면 폴링이 아직 감지하지 못했을 수 있다.

[`_was_interrupted()`](../cobot1/helpers/io_manager.py#L220)는 이를 두 번 확인으로 해결한다.

1. 즉시 확인한다. 이벤트가 서 있으면 해제될 때까지 기다린 뒤 `True`를 돌려준다.
2. 서 있지 않으면 0.15초(폴링 간격보다 조금 길게)를 기다린 뒤 다시 확인한다.
3. 두 번 모두 아니면 정상 종료로 본다.

이 0.15초는 `interrupt_check` 콜백이 설정된 경우, 즉 백엔드로 실행할 때만 모션마다 더해진다.

### 7.2 재시도가 안전한 이유

래퍼를 거치는 모션은 모두 절대 좌표를 목표로 한다. 중간에 끊긴 지점에서 같은 목표로 다시 이동해도 도착 위치는 같다.
상대 이동(`mod=1`)을 래퍼로 실행하면 이 성질이 깨지지만, 현재 코드에는 그런 호출이 없다.

---

## 8. 그리퍼 복원

그리퍼는 컨트롤러 디지털 출력 세 개의 조합으로 폭이 정해진다. 정지 과정에서 출력이 바뀌면 그리퍼가 풀려 들고 있던 도구가 떨어진다.

**대응.**

1. `IOManager`가 프리셋을 적용할 때마다 이름을 클래스 변수 `_last_gripper_preset`에 기록한다.
2. 정지를 감지한 **즉시** [`_restore_gripper()`](../backend/robot_backend.py#L73)가 그 프리셋의 핀 값을 다시 출력한다.
3. 복구 절차의 재초기화 단계에서 한 번 더 출력한다.

`IOManager.restore_gripper()`라는 같은 기능의 메서드가 있지만 백엔드는 이것을 쓰지 않는다. 이 메서드는 태스크 노드를 spin하므로 폴링 스레드나 메인 스레드에서 부를 수 없다.
대신 제어 노드에 만들어 둔 별도의 디지털 출력 클라이언트로 같은 값을 보낸다.

---

## 9. Tool/TCP 검증

Tool 무게와 TCP 설정이 틀리면 컨트롤러가 계산하는 외력이 틀어져, 가만히 있어도 충돌로 오인하거나 힘 제어가 엉뚱하게 동작한다.
[`_ensure_tool_tcp()`](../cobot1/helpers/io_manager.py#L248)는 모든 래퍼 모션 직전에 불리지만, 실제 조회는 검증 플래그가 내려가 있을 때만 한다.

| 조회 결과 | 판단 | 처리 |
|-----------|------|------|
| Tool 또는 TCP가 빈 문자열 | 모드 전환으로 초기화된 상태 | `Tool Weight` / `GripperDA_v1`로 다시 설정하고 통과 |
| 값이 있고 기대값과 같음 | 정상 | 통과, 플래그를 올린다 |
| 값이 있는데 기대값과 다름 | 컨트롤러 설정 오류 | `RuntimeError`를 던져 동작을 거부한다 |

플래그는 백엔드 시작 후 첫 모션에서 한 번, 그리고 복구 절차가 플래그를 내릴 때마다 다시 확인된다.
세 번째 경우에 자동으로 고치지 않는 것은 의도적이다. 누군가 다른 Tool을 등록해 둔 것일 수 있고, 그 상태로 움직이는 것보다 멈추고 알리는 편이 안전하다.

---

## 10. 사용자 화면의 반응

| 상황 | 키오스크 (`user_interface.html`) | 대시보드 (`index.html`) |
|------|----------------------------------|--------------------------|
| 일시정지 | 애니메이션 정지 | `재개` 버튼 활성화, 안내 문구 변경 |
| 보호정지 | 오류 모달, 애니메이션 정지, 음성 안내 | 충돌 모달 (`충돌 해제 및 재개`), 노란 표시등 |
| 비상정지 | 오류 모달, 애니메이션 정지 | 비상정지 모달, 빨간 표시등 |
| 복구 완료 | 충돌 해제 시 오류 모달이 닫히고 애니메이션 재개 | 모달 닫힘, 표시등 꺼짐 |

키오스크에서는 복구할 수 없다. 오류 모달의 `닫기`는 모달만 닫는다. 화면 구석의 ⚙️ 버튼으로 대시보드에 들어가야 해제 버튼이 있다.
고객이 실수로 로봇을 재개시키는 일을 막기 위한 분리다.

대시보드는 충돌 모달과 안전정지 모달이 동시에 뜨지 않게 한다. 보호정지가 감지되면 두 플래그가 함께 서는데, 이때는 충돌 모달만 보인다.

---

## 11. 보호 범위와 한계

일시정지 대기와 중단 후 재시도는 `IOManager`의 `move_*_safe()`를 거치는 모션에만 적용된다. 다음은 그 밖에 있다.

| 모션 | 위치 | 래퍼를 쓰지 않는 이유 |
|------|------|-----------------------|
| `movel(swing_3, time=0.6)` | `FlipTask` | 관성을 이용하는 동작이어서 도중에 끊긴 뒤 다시 실행해도 의미가 없다 |
| `movel(plate_down, time=0.5)` | `FlipTask` | 위와 같음 |
| `move_periodic(...)` | `PressTask`, `PowderTask` | `IOManager`에 대응 래퍼가 없다 |
| `move_spiral(...)` | `SourceTask` | 위와 같음 |
| `amovel(...)` + 힘 감시 루프 | `ToolManager._return_spatula()` | 힘을 보면서 직접 제어한다. 감시 루프는 정지 이벤트를 보지 않는다 |
| `movec(...)` | `ObjectManager` | 래퍼 도입 전 코드가 남아 있다 (`PlateSettingTask`는 래퍼를 쓴다) |

이 모션들이 정지로 끊기면 다시 실행되지 않고, 복구 후 공정은 그다음 모션부터 이어진다.

그 밖의 한계:

- **힘 제어 상태는 복원하지 않는다.** 프레스나 뒤집기 도중 정지하면 컴플라이언스와 목표 힘 설정이 복구 후 다시 적용되지 않는다. 래퍼는 위치 모션만 다시 실행한다.
- **공정 단계 수준의 되돌리기는 없다.** 반죽을 놓친 경우처럼 물리적 상태가 바뀐 상황은 감지하지 못한다. 복구는 "같은 모션을 다시 한다"는 수준이다.
- **CLI 진입점은 보호되지 않는다.** `task_manager`와 `run_task`는 콜백 없이 `IOManager`를 만들므로 일시정지와 재시도가 동작하지 않는다.
- **네트워크 의존.** 해제 명령은 Firebase를 거친다. 인터넷이 끊기면 대시보드로 복구할 수 없고, 티칭 펜던트로 직접 조치해야 한다.

이 항목들은 [07. 회고](07-retrospective.md#4-개선-로드맵)의 개선 로드맵으로 이어진다.
