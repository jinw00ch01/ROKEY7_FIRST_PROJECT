# 02. 아키텍처 설계서

[← 01. 요구사항](01-requirements.md) · [문서 인덱스](README.md) · 다음: [03. 공정 워크플로우 →](03-workflow.md)

시스템을 구성하는 요소, 요소 사이의 인터페이스, 그리고 그렇게 나눈 이유를 설명한다.

---

## 1. 시스템 컨텍스트

<p align="center">
  <img src="assets/Pancake_System_Architecture_Monochrome.svg" alt="시스템 아키텍처 개요" width="900"><br>
  <sub>웹 화면, Firebase, ROS 2 백엔드, 로봇 사이의 명령과 상태 흐름.</sub>
</p>

위 그림은 명령과 상태가 흐르는 큰 줄기다. 아래 다이어그램은 같은 구성을 파일과 프로세스 단위로 나타낸다.

```mermaid
flowchart TB
    subgraph WEB["UI 단말 (브라우저)"]
        K["user_interface.html<br/>고객 키오스크"]
        A["index.html<br/>관리자 대시보드"]
    end

    FB[("Firebase Realtime Database<br/>robot_status · robot_commands")]

    subgraph PC["제어 PC — Ubuntu 22.04 / ROS 2 Humble"]
        BE["robot_backend.py<br/>태스크 노드 + 제어 노드"]
        DRV["dsr_bringup2<br/>Doosan ROS 2 드라이버"]
    end

    CTRL["Doosan 컨트롤러"]
    ARM["M0609 로봇 팔 + 그리퍼"]

    K -->|"시작 요청 push"| FB
    A -->|"시작 · 제어 명령 push"| FB
    FB -->|"상태 변경 이벤트"| K
    FB -->|"상태 변경 이벤트"| A
    BE -->|"큐 조회 · 삭제, 상태 갱신"| FB
    BE -->|"ROS 2 서비스 호출 /dsr01/..."| DRV
    DRV -->|"TCP 192.168.1.100:12345"| CTRL
    CTRL --> ARM
```

브라우저와 로봇 사이에는 직접 연결이 없다. 둘은 Firebase의 같은 경로를 읽고 쓰는 것으로만 이어진다.
이 구조 덕분에 UI 단말에는 ROS 2도, 로봇과 같은 네트워크도 필요하지 않다.

---

## 2. 계층 구조

```mermaid
flowchart TB
    subgraph L1["표현 계층"]
        UI1["user_interface.html"]
        UI2["index.html"]
    end
    subgraph L2["연동 계층"]
        RB["robot_backend.py"]
    end
    subgraph L3["조율 계층 — managers/"]
        TM["TaskManagerNode"]
        RST["run_single_task"]
        TOOL["ToolManager"]
        OBJ["ObjectManager"]
    end
    subgraph L4["작업 계층 — tasks/"]
        T1["DoughTask"]
        T2["PressTask"]
        T3["PlateSettingTask"]
        T4["FlipTask"]
        T5["SourceTask"]
        T6["PowderTask"]
    end
    subgraph L5["장치 추상화 계층 — helpers/"]
        IO["IOManager"]
        POSE["pose_manager"]
    end
    subgraph L6["드라이버"]
        DSR["DSR_ROBOT2 API · dsr_msgs2 서비스"]
    end

    L1 -.->|"Firebase"| L2
    L2 --> L3
    L2 --> L4
    L3 --> L4
    L3 --> L5
    L4 --> L5
    L5 --> L6
```

| 계층 | 책임 | 알아야 하는 것 | 몰라도 되는 것 |
|------|------|----------------|----------------|
| 표현 | 주문 입력, 상태 표시, 관리자 명령 | Firebase 경로와 값의 의미 | ROS 2, 로봇 |
| 연동 | Firebase 명령을 로봇 동작으로 바꾸고, 로봇 상태를 Firebase에 올린다. 정지·복구를 처리한다 | 공정 단계 목록, 제어 서비스 | 각 단계의 좌표와 모션 |
| 조율 | 단계 순서, 도구 교환, 단계 실패 처리 | 어떤 단계에 어떤 도구가 필요한지 | 로봇 API |
| 작업 | 도구를 이미 든 상태에서 수행하는 한 단계의 동작 | 해당 단계의 좌표와 제어 파라미터 | 도구를 어떻게 집고 놓는지 |
| 장치 추상화 | 모션·그리퍼·센서 호출, 일시정지 대기, 중단 후 재시도, Tool/TCP 검증 | ROS 2 서비스, DSR API | 공정 |

계층 경계가 완전히 지켜지는 것은 아니다. 힘 제어(`task_compliance_ctrl`, `set_desired_force`)와 주기·나선 모션(`move_periodic`, `move_spiral`)은 작업 계층이 `DSR_ROBOT2`를 직접 호출한다.
`IOManager`에 대응하는 래퍼가 없기 때문이며, 이로 인한 제약은 [04. 안전·복구 설계서](04-safety-recovery.md#11-보호-범위와-한계)에서 다룬다.

---

## 3. 컴포넌트

### 3.1 컴포넌트 목록

| 컴포넌트 | 파일 | 형태 | 역할 | 상세 문서 |
|----------|------|------|------|-----------|
| `IOManager` | [`helpers/io_manager.py`](../cobot1/helpers/io_manager.py) | 클래스 | 모션·그리퍼·센서 래퍼 | [helpers](../cobot1/helpers/README.md) |
| `pose_manager` | [`helpers/pose_manager.py`](../cobot1/helpers/pose_manager.py) | 모듈 (상수 + 함수) | 좌표와 로봇 설정 상수 | [helpers](../cobot1/helpers/README.md) |
| `ToolManager` | [`managers/tool_manager.py`](../cobot1/managers/tool_manager.py) | 클래스 | 도구 5종의 pick / return, 현재 도구 추적 | [managers](../cobot1/managers/README.md) |
| `ObjectManager` | [`managers/object_manager.py`](../cobot1/managers/object_manager.py) | 클래스 | 접시 pick & place, 중복 배치 방지 | [managers](../cobot1/managers/README.md) |
| `TaskManagerNode` | [`managers/task_manager_node.py`](../cobot1/managers/task_manager_node.py) | ROS 2 노드 | CLI용 전체 공정 실행기 | [managers](../cobot1/managers/README.md) |
| `run_single_task` | [`managers/run_single_task.py`](../cobot1/managers/run_single_task.py) | 실행 스크립트 | 한 단계 단독 실행 | [managers](../cobot1/managers/README.md) |
| `*Task` 6종 | [`tasks/`](../cobot1/tasks/) | 클래스 | 단계별 핵심 동작 | [tasks](../cobot1/tasks/README.md) |
| `robot_backend` | [`backend/robot_backend.py`](../backend/robot_backend.py) | 실행 스크립트 | Firebase 연동, 정지 감지, 복구 | [backend](../backend/README.md) |
| 웹 UI 2종 | [`backend/*.html`](../backend/) | 정적 페이지 | 주문, 모니터링, 제어 | [backend](../backend/README.md) |
| `robot_gui` | [`script/robot_gui.py`](../script/robot_gui.py) | 실행 스크립트 | 관절·TCP·토크 모니터 (보조 도구) | [script](../script/README.md) |

### 3.2 의존 관계

```mermaid
flowchart LR
    RB["robot_backend.py"]
    TMN["TaskManagerNode"]
    RST["run_single_task"]

    TOOL["ToolManager"]
    OBJ["ObjectManager"]
    PST["PlateSettingTask"]
    TASKS["DoughTask · PressTask · FlipTask<br/>SourceTask · PowderTask"]

    IO["IOManager"]
    POSE["pose_manager"]
    DSR["DSR_ROBOT2"]
    SRV["dsr_msgs2 서비스"]

    RB --> TOOL
    RB --> OBJ
    RB --> TASKS
    TMN --> TOOL
    TMN --> PST
    TMN --> TASKS
    RST --> TOOL
    RST --> PST
    RST --> TASKS

    TOOL --> IO
    OBJ --> IO
    PST --> IO
    TASKS --> IO
    TOOL --> POSE
    OBJ --> POSE
    PST --> POSE
    TASKS --> POSE

    IO --> DSR
    IO --> SRV
    POSE --> DSR
    TASKS -.->|"힘 제어 · 주기 모션 직접 호출"| DSR
    RB --> SRV
```

진입점은 세 가지이고, 모두 같은 매니저·태스크 클래스를 재사용한다.

| 진입점 | 용도 | 일시정지·복구 지원 | 접시 세팅에 쓰는 클래스 |
|--------|------|:------------------:|--------------------------|
| `robot_backend.py` | 웹 UI로 운영 | 지원 | `ObjectManager` |
| `ros2 run cobot1 task_manager` | CLI로 전체 공정 | 미지원 | `PlateSettingTask` |
| `ros2 run cobot1 run_task` | 한 단계 단독 실행 | 미지원 | `PlateSettingTask` |

일시정지·복구는 `IOManager`에 `pause_check`, `interrupt_check` 콜백을 넘겨야 동작하는데, 이 콜백을 넘기는 것은 `robot_backend.py`뿐이다.

### 3.3 의존성 주입 방식

매니저와 태스크는 모두 생성자에서 `node`와 `io`를 받는다.

```python
io = IOManager(node, pause_check=..., interrupt_check=...)   # 한 번만 생성
tool_mgr = ToolManager(node, io=io)
press    = PressTask(node, io=io)
```

`io`를 넘기지 않으면 각 클래스가 `_get_io()`에서 필요할 때 직접 만든다. 실제 진입점 세 곳은 모두 하나의 `IOManager`를 만들어 공유한다.
서비스 클라이언트를 한 벌만 두고, 일시정지 콜백을 한 곳에서만 설정하기 위해서다.

---

## 4. ROS 2 인터페이스

네임스페이스는 `dsr01`이다 ([`ROBOT_CONFIG['robot_id']`](../cobot1/helpers/pose_manager.py)).

### 4.1 이 패키지가 만드는 노드

| 노드 이름 | 만드는 곳 | 수명 |
|-----------|-----------|------|
| `/dsr01/robot_backend` | `robot_backend.py` | 백엔드 실행 동안. 모션과 그리퍼 호출에 쓰인다 |
| `/dsr01/robot_control` | `robot_backend.py` | 백엔드 실행 동안. 전용 스레드에서 spin한다 |
| `/dsr01/task_manager_node` | `task_manager_node.py` | 공정 1회 실행 후 종료 |
| `/dsr01/run_single_task` | `run_single_task.py` | 단계 1회 실행 후 종료 |
| `/dsr01/main_task` | `main.py` (레거시) | 공정 1회 실행 후 종료 |
| `/m0609_total_monitor` | `script/robot_gui.py` | GUI 실행 동안 |

### 4.2 호출하는 드라이버 서비스

| 서비스 | 타입 (`dsr_msgs2/srv`) | 호출 주체 | 용도 |
|--------|------------------------|-----------|------|
| `/dsr01/io/set_ctrl_box_digital_output` | `SetCtrlBoxDigitalOutput` | `IOManager`, 제어 노드 | 그리퍼 핀 제어, 정지 시 그리퍼 복원 |
| `/dsr01/io/get_ctrl_box_digital_input` | `GetCtrlBoxDigitalInput` | `IOManager` | 디지털 입력 읽기 |
| `/dsr01/force/check_force_condition` | `CheckForceCondition` | `IOManager` | 힘·토크 조건 확인 |
| `/dsr01/motion/move_pause` | `MovePause` | 제어 노드 | 일시정지 |
| `/dsr01/motion/move_resume` | `MoveResume` | 제어 노드 | 재개 |
| `/dsr01/motion/move_stop` | `MoveStop` | 제어 노드 | 충돌 시뮬레이션용 즉시 정지 |
| `/dsr01/system/set_robot_mode` | `SetRobotMode` | 제어 노드 | 복구 후 MANUAL → AUTONOMOUS |
| `/dsr01/system/set_robot_control` | `SetRobotControl` | 제어 노드 | 보호정지 리셋(2), 서보 ON(3) |
| `/dsr01/system/get_robot_state` | `GetRobotState` | 제어 노드 | 상태 폴링 |
| `/dsr01/drl/drl_stop` | `DrlStop` | 제어 노드 | 블로킹된 모션 호출 해제 |

모션 명령(`movej`, `movel`, `movec`, `movesx`, `amovel`, `move_periodic`, `move_spiral`)과 힘 제어 명령은 `DSR_ROBOT2` 파이썬 API를 거친다.
이 API는 내부적으로 `DR_init.__dsr__node`에 지정된 노드로 드라이버 서비스를 호출한다.

### 4.3 `TaskManagerNode`가 제공하는 인터페이스

| 종류 | 이름 | 타입 | 내용 |
|------|------|------|------|
| 토픽 (발행) | `/dsr01/workflow_status` | `std_msgs/String` | `작업 1/6: 집게로 반죽 배치` 형태의 단계 문구 |
| 서비스 (서버) | `/dsr01/start_workflow` | `std_srvs/Trigger` | 공정 시작 요청 |
| 파라미터 | `source` | string, 기본 `none` | `none`이면 소스 단계 생략 |
| 파라미터 | `powder` | string, 기본 `none` | `none`이면 가루 단계 생략 |

`start_workflow` 서비스의 현재 동작 범위는 [managers 문서](../cobot1/managers/README.md#taskmanagernode)에 적었다.

---

## 5. 실행 구조 — `robot_backend.py`의 스레드 모델

운영에 쓰는 진입점인 백엔드는 프로세스 하나 안에서 스레드 네 개가 역할을 나눈다.

```mermaid
flowchart TB
    subgraph PROC["robot_backend.py 프로세스"]
        direction TB
        MAIN["메인 스레드<br/>Firebase 큐 폴링 0.1초<br/>제어 명령 처리 · 복구 절차 실행"]
        TASK["태스크 스레드 (주문마다 생성)<br/>run_robot_task()<br/>단계 순차 실행"]
        SPIN["제어 노드 spin 스레드<br/>SingleThreadedExecutor.spin()"]
        POLL["상태 폴링 스레드<br/>GetRobotState 0.1초 간격"]

        EV{{"threading.Event 4개<br/>pause · collide · safety_stop · emergency_stop"}}

        MAIN -->|"set / clear"| EV
        POLL -->|"set / clear"| EV
        EV -->|"모션 전 대기 · 모션 후 확인"| TASK
    end

    TN["태스크 노드<br/>robot_backend"]
    CN["제어 노드<br/>robot_control"]

    TASK -->|"spin_until_future_complete"| TN
    MAIN -->|"call_async + 완료 대기"| CN
    POLL -->|"call_async + 완료 대기"| CN
    SPIN -->|"콜백 처리"| CN
```

| 스레드 | 하는 일 | 사용하는 노드 |
|--------|---------|---------------|
| 메인 | 제어 큐를 읽어 명령을 처리하고, 공정이 돌고 있지 않으면 시작 큐에서 주문을 하나 꺼내 태스크 스레드를 만든다 | 제어 노드 |
| 태스크 | 단계 목록을 순서대로 실행한다. 모든 로봇 모션이 여기서 블로킹 호출로 나간다 | 태스크 노드 |
| 제어 노드 spin | 제어 노드의 서비스 응답을 받아 future를 완료시킨다 | 제어 노드 |
| 상태 폴링 | 로봇 상태를 읽어 정지 이벤트를 설정하거나 해제한다 | 제어 노드 |

스레드 사이의 신호는 `threading.Event` 네 개로만 주고받는다. 태스크 스레드는 이 이벤트를 직접 보지 않고 `IOManager`에 넘긴 두 콜백을 통해 본다.

- `pause_check()` — 네 이벤트 중 하나라도 서 있으면 모두 내려갈 때까지 0.1초 간격으로 기다린다. 모든 `move_*_safe()` 호출 직전에 불린다.
- `interrupt_check()` — 네 이벤트 중 하나라도 서 있으면 `True`. 모션이 끝난 직후에 불려, 방금 끝난 모션이 정상 종료인지 중단인지 가린다.

---

## 6. 주요 설계 결정

### ADR-1. 기능별 노드 대신 단일 노드 + 클래스 구조

**배경.** 초기 요구(`nodify_task2.md`)는 도구 매니저, 물체 매니저, 태스크 여섯 개를 각각 노드로 나누는 것이었다.

**결정.** 노드는 하나만 두고, 매니저와 태스크는 그 노드를 공유하는 파이썬 클래스로 구현한다.

**근거.**

| 관점 | 단일 노드 + 클래스 | 기능별 노드 |
|------|---------------------|-------------|
| 호출 방식 | 같은 프로세스 안의 메서드 호출 | 서비스·액션 요청과 응답 |
| 상태 공유 | 객체 필드 (`ToolManager._current_tool`) | 노드 간 동기화 필요 |
| 얻는 것 | 단순함, 추적하기 쉬운 호출 흐름 | 병렬 실행, 독립 재시작, 분산 배치 |

1. 공정이 엄격하게 순차적이다. 로봇 팔이 하나이므로 두 단계를 동시에 실행할 수 없고, 노드 분리로 얻을 병렬성이 없다.
2. "지금 어떤 도구를 들고 있는가"는 모든 단계가 공유해야 하는 상태다. 노드를 나누면 이 값을 동기화하는 인터페이스가 추가로 필요하다.
3. 모든 단계가 같은 `IOManager`를 써야 일시정지와 재시도가 한 곳에서 적용된다.

**대가.** 한 단계에서 예외가 나면 프로세스 전체가 영향을 받는다. 단계별 독립 재시작은 할 수 없다.

### ADR-2. 백엔드에서 태스크 노드와 제어 노드를 분리

**배경.** 태스크 스레드는 `movel` 같은 블로킹 호출 안에서 태스크 노드를 `spin_until_future_complete`로 돌리고 있다.
이 상태에서 메인 스레드가 같은 노드로 `MovePause`를 호출하려고 또 spin하면 executor가 충돌한다.
코드 주석은 이 증상을 `generator already executing` 오류로 기록하고 있다.

**결정.** 제어 전용 노드 `robot_control`을 따로 만들고, 전용 스레드의 `SingleThreadedExecutor`로 계속 spin한다.
제어 서비스 호출은 `call_async()` 후 `future.done()`을 0.05초 간격으로 확인하며 기다린다 ([`call_control_service()`](../backend/robot_backend.py#L47)).

**결과.** 모션이 블로킹 중이어도 일시정지·재개·상태 조회·그리퍼 복원이 즉시 나간다.
ADR-1과 모순되지 않는다. 노드를 나눈 기준이 기능이 아니라 **호출 스레드**이기 때문이다.

### ADR-3. 로봇 상태를 토픽 구독이 아니라 서비스 폴링으로 읽는다

**배경.** 보호정지와 비상정지를 감지하려면 로봇 상태를 계속 알아야 한다.

**결정.** `GetRobotState` 서비스를 0.1초 간격으로 호출한다.

**근거.** 코드 주석에 따르면 사용 환경의 드라이버에서 상태 토픽이 발행되지 않아 서비스로 대체했다.

**대가.** 감지 지연이 폴링 간격과 서비스 왕복 시간만큼 생긴다. `IOManager._was_interrupted()`가 모션 종료 직후 0.15초를 더 기다렸다가 다시 확인하는 것은 이 지연을 흡수하기 위해서다.

### ADR-4. 그리퍼는 `DSR_ROBOT2` API가 아니라 서비스 클라이언트로 직접 제어

**배경.** 레거시 `main.py`의 주석에 "DSR_ROBOT2의 IO/Force 서비스 버그를 우회하여 직접 서비스 클라이언트 생성"이라고 적혀 있다.

**결정.** `IOManager`가 `SetCtrlBoxDigitalOutput`, `GetCtrlBoxDigitalInput`, `CheckForceCondition` 클라이언트를 직접 만들어 쓴다.

**결과.** 그리퍼 제어가 `IOManager` 한 곳에 모였고, 같은 서비스를 제어 노드에서도 호출할 수 있어 정지 시 그리퍼 복원(ADR-2의 구조)이 가능해졌다.

### ADR-5. 좌표는 함수로 감싸 늦게 만든다

**배경.** `posx()`는 `DSR_ROBOT2`에서 가져와야 하고, `DSR_ROBOT2`는 `DR_init.__dsr__node`가 설정된 뒤에만 import할 수 있다.

**결정.** 좌표를 모듈 수준 상수로 두지 않고 `get_poses()` 함수 안에서 만든다. 같은 이유로 태스크와 매니저도 `DSR_ROBOT2`를 메서드 안에서 import한다.

**결과.** 노드를 만들기 전에 패키지 모듈을 import해도 오류가 나지 않는다. 관절 좌표(`JOINT_POSES`)는 일반 리스트이므로 모듈 상수로 둔다.

### ADR-6. UI와 백엔드 사이에 Firebase Realtime Database를 둔다

**배경.** 고객 화면과 관리자 화면을 제어 PC와 다른 기기에서 띄워야 했다.

**결정.** 시작 요청과 제어 명령은 Firebase의 큐 경로에 push하고, 백엔드는 이를 폴링해 처리한 뒤 삭제한다. 상태는 백엔드가 한 경로에 쓰고 UI가 구독한다.

**결과.** UI 단말에는 브라우저만 있으면 된다. 명령과 상태가 분리되어 있어 화면을 몇 개 띄워도 같은 상태를 본다.

**대가.** 인터넷이 끊기면 원격 제어가 되지 않는다. 물리 비상정지 버튼과 컨트롤러의 보호정지는 Firebase와 무관하게 동작하므로 안전 기능 자체는 영향을 받지 않는다.

---

## 7. 코드 구조의 변화

현재 구조는 한 번의 리팩터링을 거친 결과다. 레거시 코드는 하위 호환을 위해 저장소에 남아 있다.

| | 리팩터링 전 (`*_test.py`, `main.py`) | 리팩터링 후 (`helpers/`, `managers/`, `tasks/`) |
|---|---|---|
| 그리퍼 함수 | 스크립트 여섯 개가 각자 `grip_20mm()`, `release_65mm()` 등을 정의 | `IOManager` + `GRIPPER_PRESETS` 한 곳 |
| 좌표 | 각 스크립트 안에 `posx([...])` | `pose_manager.get_poses()` |
| 도구 pick / return | 각 단계 함수 안에 섞여 있음 | `ToolManager`로 분리 |
| 서비스 클라이언트 | 모듈 전역 변수, 스크립트마다 `setup_io_clients()` | `IOManager` 인스턴스 하나 |
| 일시정지·복구 | 없음 | `IOManager` 콜백 + 재시도 루프 |

경위는 [07. 개발 이력과 회고](07-retrospective.md)에 정리했다.
