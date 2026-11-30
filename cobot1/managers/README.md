# managers — 조율 계층

[← 메인 README](../../README.md) · [문서 인덱스](../../docs/README.md)

공정의 **순서**와 **도구**를 책임지는 곳이다. 태스크는 "도구를 이미 들고 있다"고 가정하고 자기 동작만 한다.
그 가정을 성립시키는 것이 이 계층이다.

| 파일 | 내용 | 실행 명령 |
|------|------|-----------|
| [`tool_manager.py`](tool_manager.py) | `ToolManager` — 도구 5종의 pick / return | — |
| [`object_manager.py`](object_manager.py) | `ObjectManager` — 접시 pick & place | — |
| [`task_manager_node.py`](task_manager_node.py) | `TaskManagerNode` — 전체 공정 실행 노드 | `ros2 run cobot1 task_manager` |
| [`run_single_task.py`](run_single_task.py) | 한 단계 단독 실행 | `ros2 run cobot1 run_task` |

---

## `ToolManager`

### 인터페이스

```python
tool_mgr = ToolManager(node, io=io)

tool_mgr.pick_tool('presser')     # → True / False
tool_mgr.return_tool('presser')   # → True / False
tool_mgr.current_tool             # → 'presser' 또는 None
```

도구 이름은 `tongs`, `presser`, `spatula`, `source_bottle`, `powder_bottle` 다섯 가지다.

### 상태 규칙

`ToolManager`는 지금 들고 있는 도구 하나를 기억한다.

```mermaid
stateDiagram-v2
    state "빈손" as EMPTY
    state "도구 X 보유" as HOLD

    [*] --> EMPTY
    EMPTY --> HOLD: pick_tool(X)
    HOLD --> EMPTY: return_tool(X)
    HOLD --> HOLD: pick_tool(Y) 거부
    HOLD --> HOLD: return_tool(Y) 거부
    EMPTY --> EMPTY: return_tool(X) 거부
```

| 호출 | 조건 | 결과 |
|------|------|------|
| `pick_tool(X)` | 이미 무언가 들고 있음 | 경고 로그, `False`. 로봇은 움직이지 않는다 |
| `pick_tool(X)` | 모르는 이름 | 오류 로그, `False` |
| `return_tool(X)` | 들고 있는 것이 `X`가 아님 | 경고 로그, `False` |
| 그 밖 | | 모션 수행 후 상태 갱신, `True` |

도구를 든 채로 다른 거치대에 내려가면 충돌한다. 이 검사는 그런 순서 오류를 모션 전에 막는다.

현재 호출하는 쪽(`TaskManagerNode`, `run_single_task`, `robot_backend`)은 반환값을 확인하지 않는다 ([KI-09](../../docs/07-retrospective.md#3-알려진-이슈)).

### 도구별 전략

같은 "집는다"라도 도구마다 접근 방법과 그리퍼 폭이 다르다. `pick_tool()`은 이름으로 전용 메서드를 골라 부른다.

| 도구 | 열어 둔 폭 | 접근 방법 | 쥐는 폭 | 반납할 때 여는 폭 | 좌표 분류 |
|------|-----------|-----------|---------|-------------------|-----------|
| `tongs` | 90 mm | `ready` → 직선으로 위 → 하강 | 65 mm | 90 mm (1.5초 대기) | `dough` |
| `presser` | 65 mm | `ready` → 직선으로 위 → 하강 | 20 mm | 65 mm | `press` |
| `spatula` | 65 mm | `ready` → 직선으로 위 → 하강 | 12 mm | 65 mm (힘 감지 후) | `spatula` |
| `source_bottle` | 90 mm | `ready` → **관절 이동** → 직선 하강 | 40 mm | 90 mm | `source` |
| `powder_bottle` | 90 mm | `ready` → **관절 이동** → 직선 하강 | 65 mm | 90 mm | `powder` |

- 소스병과 가루통은 로봇 옆쪽 먼 곳에 있어, 관절 이동으로 접근 자세를 먼저 만든다.
- 집게와 가루통은 `release_65mm` 프리셋으로 **쥔다**. 90 mm에서 65 mm로 좁히는 것이 파지 동작이 된다.
- 뒤집개·소스병·가루통은 반납 후 `ready`로 돌아간다. 집게와 프레스는 거치대 위에서 끝나고, 다음 도구의 pick이 `ready`로 가는 것에서 시작한다.

모션 순서와 좌표는 [공정 워크플로우 문서](../../docs/03-workflow.md)의 각 단계에 표로 정리했다.

### 뒤집개 반납 — 힘 감지 재시도

뒤집개만 반납 방식이 다르다. 거치대의 좁은 홈에 꽂아야 하는데, 뒤집기를 거치며 그리퍼 안에서 뒤집개가 밀려 있을 수 있다.

```python
FORCE_THRESHOLD = 7        # N
x_adjust = 0
for attempt in range(10):
    거치대 위로 이동 (X = 371 + x_adjust)
    base_fz = |get_tool_force(DR_BASE)[2]|
    amovel(거치대 안쪽)                       # 비동기 하강
    while check_motion() != 0:               # 하강하는 동안
        if |현재 Fz| − base_fz > FORCE_THRESHOLD:
            걸림 감지 → 중단
        wait(0.1)
    if 걸리지 않았다:
        그리퍼 열기 → 위로 → ready → 끝
    위로 복귀
    x_adjust -= 4                             # mm
```

| 설계 요소 | 선택 | 이유 |
|-----------|------|------|
| 하강 명령 | `amovel` (비동기) | 동기 `movel`은 끝날 때까지 돌아오지 않아 도중에 힘을 읽을 수 없다 |
| 판정 기준 | 절대값이 아니라 **시작 시점 대비 증가량** | 도구 무게와 자세에 따라 기준 힘이 달라진다 |
| 보정 방향 | X만, 한쪽 방향(−)으로 | 뒤집개가 밀리는 방향이 일정하다는 전제 |
| 속도 | vel 60, acc 60 | 걸렸을 때 힘이 급격히 커지지 않게 한다 |

흐름도와 파라미터 표는 [공정 워크플로우 5.3절](../../docs/03-workflow.md#53-뒤집개-return--힘-감지-재시도)에 있다.

이 메서드의 좌표(`[371 + x_adjust, −340, 311]`, `[371 + x_adjust, −340, 136]`)는 `pose_manager`가 아니라 메서드 안에 있다.
10회 모두 걸리면 뒤집개를 든 채 `ready`로 돌아가는데, 이때도 `return_tool()`은 `True`를 돌려준다 (KI-09).

---

## `ObjectManager`

도구가 아닌 **물체**를 옮긴다. 현재 대상은 접시 하나다.

```python
obj_mgr = ObjectManager(node, io=io)
obj_mgr.pick_and_place_plate()   # 접시 스택 → 서빙 위치
obj_mgr.reset()                  # 다음 주문을 위해 상태 초기화
```

`_plate_placed` 플래그로 한 주문에서 접시를 두 번 놓지 않게 한다. 이미 놓았으면 경고만 남기고 `True`를 돌려준다.

### `PlateSettingTask`와의 관계

같은 동작이 [`tasks/plate_setting_task.py`](../tasks/plate_setting_task.py)에도 있다.

| | `ObjectManager.pick_and_place_plate()` | `PlateSettingTask.pick_and_place_plate()` |
|---|---|---|
| 원호 접근 | `movec(...)` 직접 호출 | `io.move_circle_safe(...)` |
| 일시정지·재시도 | 원호 구간은 대상이 아님 | 전 구간 대상 |
| 중복 배치 방지 | 있음 (`_plate_placed`) | 없음 |
| 쓰는 곳 | `robot_backend.py` | `TaskManagerNode`, `run_single_task` |

좌표와 순서는 같다. `PlateSettingTask`가 나중에 만들어졌고 `ObjectManager`는 하위 호환으로 남았는데, 정작 일시정지를 지원하는 백엔드가 래퍼를 쓰지 않는 쪽을 호출하고 있다.
구현을 하나로 합치는 것이 [개선 로드맵](../../docs/07-retrospective.md#4-개선-로드맵)에 올라 있다.

---

## `TaskManagerNode`

웹 UI 없이 전체 공정을 실행하는 ROS 2 노드다.

```bash
ros2 run cobot1 task_manager --ros-args -p source:=source1 -p powder:=powder1
```

### 구성

| 항목 | 내용 |
|------|------|
| 노드 | `/dsr01/task_manager_node` |
| 파라미터 | `source` (기본 `none`), `powder` (기본 `none`) |
| 발행 | `/dsr01/workflow_status` (`std_msgs/String`) |
| 서비스 | `/dsr01/start_workflow` (`std_srvs/Trigger`) |
| 보유 객체 | `IOManager` 1개, 이를 공유하는 `ToolManager`, `ObjectManager`, 태스크 6개 |

### 실행 흐름

```mermaid
flowchart TD
    A["main()<br/>rclpy.init · DR_init 설정 · 노드 생성"] --> B["run_workflow()"]
    B --> C["로봇 초기화<br/>set_tool_tcp · set_robot_mode_autonomous"]
    C --> D["state = RUNNING"]
    D --> E["다음 단계의 상태 문구 발행"]
    E --> F["_execute_step()"]
    F --> G{"예외 또는<br/>False 반환?"}
    G -->|"예"| H["state = ERROR<br/>오류 문구 발행 · 중단"]
    G -->|"아니오"| I{"남은 단계?"}
    I -->|"있음"| E
    I -->|"없음"| J["state = COMPLETED<br/>완료 문구 발행"]
    H --> K["노드 종료"]
    J --> K
```

단계 정의:

| 순번 | 상태 문구 | 내용 |
|:----:|-----------|------|
| 1/6 | `작업 1/6: 집게로 반죽 배치` | `pick_tool('tongs')` → `DoughTask` → `return_tool('tongs')` |
| 2/6 | `작업 2/6: 프레스로 반죽 누르기` | `pick_tool('presser')` → `PressTask` → `return_tool('presser')` |
| 3/6 | `작업 3/6: 접시 배치` | `PlateSettingTask` |
| 4/6 | `작업 4/6: 뒤집개로 뒤집기` | `pick_tool('spatula')` → `FlipTask` → `return_tool('spatula')` |
| 5/6 | `작업 5/6: 소스 뿌리기` | `source == 'none'`이면 생략 |
| 6/6 | `작업 6/6: 가루 뿌리기` | `powder == 'none'`이면 생략 |

`_execute_step()`은 단계 함수를 `try`로 감싸, 예외가 나면 로그를 남기고 실패로 처리한다. 한 단계가 실패하면 뒤의 단계는 실행하지 않는다.

### 상태

`WorkflowState`는 `IDLE`, `RUNNING`, `PAUSED`, `ERROR`, `COMPLETED` 다섯 값을 정의한다. 실제로 쓰이는 전이는 `IDLE → RUNNING → COMPLETED` 또는 `ERROR`다.
`PAUSED`는 정의만 있고 쓰이지 않는다. 일시정지는 백엔드에서만 지원한다.

### `start_workflow` 서비스의 현재 동작

서비스 핸들러는 공정이 돌고 있으면 거절하고, 아니면 `ObjectManager`를 초기화한 뒤 `run_workflow()`를 호출하게 되어 있다.
다만 `main()`은 노드를 만든 뒤 곧바로 `run_workflow()`를 한 번 실행하고 노드를 닫는다. 노드를 계속 spin하는 구간이 없다.

따라서 지금은 "노드를 띄워 두고 서비스로 공정을 시작"하는 방식으로 쓸 수 없다. 공정 중에는 모션 호출이 노드를 spin하므로 요청이 처리될 수는 있지만, 그때는 이미 `RUNNING`이라 거절된다.
상시 대기형으로 바꾸는 방향은 [개선 로드맵](../../docs/07-retrospective.md#4-개선-로드맵)에 적었다.

### 백엔드와의 차이

| | `TaskManagerNode` | `robot_backend.py` |
|---|---|---|
| 시작 방법 | 명령행 | Firebase 시작 요청 |
| 선택 단계 생략 | 파라미터가 `none`일 때 | 값이 `선택없음`일 때 |
| 상태 알림 | ROS 2 토픽 | Firebase |
| 일시정지·복구 | 없음 | 있음 |
| 접시 세팅 | `PlateSettingTask` | `ObjectManager` |
| 공정 횟수 | 1회 후 종료 | 주문이 올 때마다 |

---

## `run_single_task`

공정의 한 단계만 실행한다. 좌표를 고친 뒤 확인하거나, 한 단계의 동작을 반복해서 다듬을 때 쓴다.

```bash
ros2 run cobot1 run_task --ros-args -p task:=press
```

| `task` | 도구 | 실행 내용 |
|--------|------|-----------|
| `dough` | `tongs` | pick → `DoughTask.place_dough_with_tongs()` → return |
| `press` | `presser` | pick → `PressTask.press_dough()` → return |
| `plate` | 없음 | `PlateSettingTask.pick_and_place_plate()` |
| `spatula` | `spatula` | pick → `FlipTask.flip_item_with_spatula()` → return |
| `source` | `source_bottle` | pick → `SourceTask.dispense_source()` → return |
| `powder` | `powder_bottle` | pick → `PowderTask.sprinkle_powder()` → return |

목록에 없는 이름을 주면 사용 가능한 이름을 출력하고 로봇을 움직이지 않은 채 종료한다.

로봇 초기화(`set_tool_tcp`, `set_robot_mode_autonomous`)를 직접 하므로 다른 준비 없이 드라이버만 떠 있으면 된다.
앞 단계의 결과물(그릴 위의 반죽, 놓인 접시)은 사람이 미리 놓아 두어야 한다.
