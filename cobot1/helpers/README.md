# helpers — 장치 추상화 계층

[← 메인 README](../../README.md) · [문서 인덱스](../../docs/README.md)

로봇과 직접 닿는 코드를 모아 둔 곳이다. 이 디렉토리 밖의 코드는 "어디로 움직여라", "그리퍼를 이만큼 닫아라"만 말하고,
그것이 어떤 서비스 호출로 바뀌는지, 도중에 정지가 걸리면 어떻게 되는지는 여기서 처리한다.

| 파일 | 내용 |
|------|------|
| [`io_manager.py`](io_manager.py) | `IOManager` 클래스 — 모션, 그리퍼, 센서, 일시정지 대기, 중단 후 재시도, Tool/TCP 검증 |
| [`pose_manager.py`](pose_manager.py) | 로봇 설정 상수, 관절 좌표, 작업 좌표 |

---

## 1. `IOManager`

### 1.1 생성

```python
IOManager(node, pause_check=None, interrupt_check=None)
```

| 인자 | 내용 |
|------|------|
| `node` | 서비스 클라이언트를 만들고 spin하는 데 쓰는 ROS 2 노드 |
| `pause_check` | 인자 없는 함수. 정지 상태면 풀릴 때까지 **블로킹**해야 한다. 모든 래퍼 모션 직전에 불린다 |
| `interrupt_check` | 인자 없는 함수. 정지 이벤트가 서 있으면 `True`. 모션 직후에 불린다 |

두 콜백을 주지 않으면 일시정지 대기와 재시도는 동작하지 않고, 모션은 한 번 실행되고 끝난다.
`IOManager`는 `threading.Event`나 Firebase를 알지 못한다. 정지 상태를 어떻게 판단할지는 콜백을 넘기는 쪽이 정한다.

생성자는 서비스 클라이언트 세 개를 만들고 각각 최대 5초 동안 서비스를 기다린다.

| 클라이언트 | 서비스 |
|------------|--------|
| 디지털 출력 | `/dsr01/io/set_ctrl_box_digital_output` |
| 디지털 입력 | `/dsr01/io/get_ctrl_box_digital_input` |
| 힘 조건 확인 | `/dsr01/force/check_force_condition` |

### 1.2 메서드 목록

| 분류 | 메서드 | 설명 |
|------|--------|------|
| 디지털 I/O | `set_digital_output(index, value)` | 출력 핀 설정. 실패하면 경고 로그 |
| | `get_digital_input(index)` | 입력 핀 읽기. 실패하면 0 |
| | `wait_input_ok(signal_index, poll_interval=0.5)` | 입력이 켜질 때까지 대기 |
| 힘 센서 | `check_force_condition(axis, min_val, max_val, ref)` | 힘·토크가 범위 조건을 만족하는지 |
| 그리퍼 | `gripper_open(size='90mm')` | `release_<size>` 프리셋 적용 |
| | `gripper_close(size='20mm')` | `grip_<size>` 프리셋 적용 |
| | `restore_gripper()` | 마지막 프리셋 다시 적용 |
| 모션 | `move_joint_safe(pos, vel, acc, ...)` | `movej` 래퍼 |
| | `move_line_safe(pos, vel, acc, ..., ref)` | `movel` 래퍼 |
| | `move_circle_safe(pos_via, pos_to, ...)` | `movec` 래퍼 |
| | `move_spline_safe(pos_list, vel, acc, ...)` | `movesx` 래퍼 |
| 초기화 | `set_tool_tcp(tool_name, tcp_name)` | Tool과 TCP 설정 |
| | `set_robot_mode_autonomous()` | MANUAL → Tool/TCP 설정 → AUTONOMOUS → 2초 대기 |
| 검증 | `invalidate_tool_tcp()` (클래스 메서드) | Tool/TCP 검증 플래그를 내린다 |

모션 기본값은 `DEFAULT_VELOCITY = 150`, `DEFAULT_ACC = 100`이다.

### 1.3 그리퍼 프리셋

그리퍼는 컨트롤러 디지털 출력 3·2·1번의 조합으로 폭이 정해진다. 조합은 `GRIPPER_PRESETS`에 있다.

| 프리셋 | 핀 3 | 핀 2 | 핀 1 | 쓰이는 곳 |
|--------|:----:|:----:|:----:|-----------|
| `grip_12mm` | OFF | ON | ON | 접시 파지, 뒤집개 파지 |
| `grip_20mm` | OFF | OFF | ON | 프레스 파지, 소스병 압착(분출) |
| `grip_40mm` | ON | OFF | ON | 소스병 파지 |
| `grip_50mm` | ON | ON | OFF | 집게를 오므려 반죽 집기 |
| `release_65mm` | OFF | ON | OFF | 집게 파지, 가루통 파지, 도구 놓기 전 대기 폭 |
| `release_90mm` | ON | OFF | OFF | 완전 개방, 도구 반납 |

이름의 `grip` / `release`는 개폐 방향이 아니라 폭을 가리키는 꼬리표에 가깝다.
`release_65mm`는 90 mm에서 좁혀 오면 집게나 가루통을 **쥐는** 폭이고, 50 mm에서 넓혀 오면 반죽을 **놓는** 폭이다.

프리셋을 적용하면 핀을 3 → 2 → 1 순서로 하나씩 설정하고, 프리셋 이름을 클래스 변수 `_last_gripper_preset`에 남긴다.
이 기록은 정지 시 그리퍼를 복원하는 데 쓰인다 ([안전·복구 8절](../../docs/04-safety-recovery.md#8-그리퍼-복원)).

핀 조합을 바꾸거나 프리셋을 추가하려면 이 딕셔너리만 고치면 된다. 호출 측은 `gripper_close('40mm')`처럼 폭 이름만 넘긴다.

### 1.4 래퍼 모션의 공통 구조

네 래퍼는 모두 같은 틀이다.

```mermaid
flowchart TD
    A(["move_*_safe 호출"]) --> B["_wait_if_paused()<br/>정지 중이면 여기서 대기"]
    B --> C["_ensure_tool_tcp()<br/>검증이 필요하면 조회 · 재설정"]
    C --> D["DSR 모션 실행<br/>movej · movel · movec · movesx"]
    D --> E["mwait()"]
    E --> F{"_was_interrupted() ?"}
    F -->|"아니오"| G(["반환"])
    F -->|"예: 해제될 때까지 대기 후"| B
```

- **대기.** 정지 상태에서 새 모션이 시작되지 않는다.
- **검증.** Tool/TCP가 틀린 상태로 움직이지 않는다.
- **재시도.** 정지로 끊긴 모션은 같은 목표로 다시 실행된다. 목표가 절대 좌표이므로 어디서 끊겼든 도착점은 같다.

`_was_interrupted()`는 즉시 한 번, 0.15초 뒤 한 번 확인한다. 이유는 [안전·복구 7.1절](../../docs/04-safety-recovery.md#71-중단-판정의-경쟁-조건)에 있다.

### 1.5 Tool/TCP 검증

`_ensure_tool_tcp()`는 클래스 변수 `_tool_tcp_ok`가 `False`일 때만 컨트롤러를 조회한다.

| 조회 결과 | 처리 |
|-----------|------|
| Tool 또는 TCP가 비어 있음 | `Tool Weight` / `GripperDA_v1`로 설정, 플래그 올림 |
| 둘 다 기대값과 같음 | 플래그 올림 |
| 값이 있는데 다름 | `RuntimeError` — 동작 거부 |
| 조회 자체가 실패 | 오류 로그만 남기고 계속 진행 (플래그는 그대로) |

`_last_gripper_preset`과 `_tool_tcp_ok`는 인스턴스가 아니라 **클래스**에 있다.
백엔드의 복구 코드가 `IOManager` 인스턴스 없이도 `IOManager.invalidate_tool_tcp()`와 `IOManager._last_gripper_preset`에 접근하기 위해서다.

### 1.6 초기화 순서

`set_robot_mode_autonomous()`는 반드시 다음 순서로 실행한다.

```
MANUAL 모드 → set_tool → set_tcp → AUTONOMOUS 모드 → 2초 대기
```

MANUAL로 전환하면 Tool/TCP가 초기화되므로, MANUAL 상태에서 다시 설정한 뒤 AUTONOMOUS로 올린다.

### 1.7 사용 예

```python
import rclpy, DR_init
from cobot1.helpers.io_manager import IOManager
from cobot1.helpers.pose_manager import ROBOT_CONFIG, JOINT_POSES, get_poses

rclpy.init()
DR_init.__dsr__id = ROBOT_CONFIG['robot_id']
DR_init.__dsr__model = ROBOT_CONFIG['robot_model']
node = rclpy.create_node('example', namespace=ROBOT_CONFIG['robot_id'])
DR_init.__dsr__node = node          # DSR_ROBOT2를 import하기 전에 설정해야 한다

io = IOManager(node)
io.set_robot_mode_autonomous()

p = get_poses()['press']
io.gripper_open('65mm')
io.move_joint_safe(JOINT_POSES['ready'])
io.move_line_safe(p['tool_pickup_1'])
io.move_line_safe(p['tool_pickup_2'], vel=80, acc=60)
io.gripper_close('20mm')
```

### 1.8 `IOManager`가 감싸지 않는 것

다음 API는 태스크와 매니저가 `DSR_ROBOT2`에서 직접 가져다 쓴다.

| API | 쓰는 곳 |
|-----|---------|
| `task_compliance_ctrl`, `set_desired_force`, `release_force`, `release_compliance_ctrl` | `PressTask`, `FlipTask` |
| `move_periodic` | `PressTask`, `PowderTask` |
| `move_spiral` | `SourceTask` |
| `movel(time=...)` | `FlipTask` |
| `amovel`, `check_motion`, `get_tool_force` | `ToolManager._return_spatula()` |
| `wait` | 여러 곳 |

이 호출들은 1.4의 대기·검증·재시도를 거치지 않는다.

---

## 2. `pose_manager`

### 2.1 내용

| 이름 | 종류 | 내용 |
|------|------|------|
| `ROBOT_CONFIG` | 딕셔너리 | `robot_id`, `robot_model`, `robot_tool`, `robot_tcp` |
| `JOINT_POSES` | 딕셔너리 | 관절 좌표 5개 `[J1 … J6]` (deg) |
| `get_poses()` | 함수 | 작업 좌표 47개를 6개 분류로 돌려준다 `[X, Y, Z, Rx, Ry, Rz]` (mm, deg) |

### 2.2 관절 좌표

| 키 | 값 | 용도 |
|----|-----|------|
| `ready` | `[0, 0, 90, 0, 90, 0]` | 기준 자세. 도구를 집으러 가기 전과 반납 후에 들른다 |
| `source_bottle1` | `[−15, 41, 59, 86, −70, 9]` | 소스병 접근 자세 |
| `source_bottle2` | `[−15, 46, 68, 81, −71, 24]` | (현재 사용하지 않음) |
| `powder_bottle_lift` | `[−19, 21, 85, −96, 64, 18]` | 가루통 접근 자세 |
| `powder_bottle_pick` | `[−19, 29, 96, −104, 68, 38]` | (현재 사용하지 않음) |

### 2.3 작업 좌표 분류

| 분류 | 좌표 수 | 포함하는 것 | 쓰는 곳 |
|------|:-------:|-------------|---------|
| `dough` | 7 | 집게 거치대, 반죽 공급 위치, 그릴 배치 위치 | `ToolManager`(집게), `DoughTask` |
| `press` | 7 | 프레스 거치대, 반죽 위·누름·상승 위치 | `ToolManager`(프레스), `PressTask` |
| `plate` | 6 | 접시 스택 접근(원호), 서빙 위치, 후퇴 | `PlateSettingTask`, `ObjectManager` |
| `spatula` | 19 | 뒤집개 거치대, 하강 3단계, 그릴 진입, 스윙 3단계, 스윕 4단계, 이송, 접시, 복귀 | `ToolManager`(뒤집개), `FlipTask` |
| `source` | 4 | 소스병 거치대, 접시 위 자세 2개 | `ToolManager`(소스병), `SourceTask` |
| `powder` | 4 | 가루통 거치대, 접시 위 자세 2개 | `ToolManager`(가루통), `PowderTask` |

좌표별 값과 쓰이는 순서는 [공정 워크플로우 문서](../../docs/03-workflow.md)의 단계별 표에 있다.

### 2.4 좌표가 함수 안에 있는 이유

```python
def get_poses() -> dict:
    from DSR_ROBOT2 import posx      # 여기서 import
    return { 'dough': { 'pick_start_1': posx([...]), ... }, ... }
```

`posx()`는 `DSR_ROBOT2` 모듈에 있고, `DSR_ROBOT2`는 import되는 순간 `DR_init.__dsr__node`로 서비스 클라이언트를 만든다.
노드를 지정하기 전에 import하면 실패한다. 좌표를 모듈 상수로 두면 `pose_manager`를 import하는 것만으로 이 문제가 생기므로, 함수 안으로 넣어 호출 시점까지 미뤘다.

`get_poses()`는 부를 때마다 딕셔너리 전체를 새로 만든다. `ToolManager`는 결과를 한 번 받아 보관하고, 태스크는 메서드가 불릴 때마다 호출한다.

### 2.5 이름 규칙

| 꼬리표 | 뜻 | 예 |
|--------|-----|-----|
| `_1` / `_2` | 같은 XY에서 높이가 다른 쌍. 보통 한쪽이 접근 높이, 다른 쪽이 작업 높이 | `tool_pickup_1` (Z 150) / `tool_pickup_2` (Z 100) |
| `start` / `end` | 집는 쪽 / 놓는 쪽 | `dough_start_*` / `dough_end_*` |
| `_0`, `_1`, `_2`, … | 순서대로 지나가는 경유점 | `down_1` → `down_2` → `down_3` |

`_1`과 `_2` 중 어느 쪽이 높은지는 일정하지 않다(`pick_start`는 `_2`가, `dough_start`와 `tool_pickup`은 `_1`이 높다). 좌표를 고칠 때는 Z 값을 직접 확인한다.

좌표를 고치거나 추가하는 절차는 [설치·운영 가이드 5절](../../docs/05-operations.md#5-좌표-수정)에 있다.
