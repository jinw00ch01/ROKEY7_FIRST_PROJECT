# tasks — 작업 계층

[← 메인 README](../../README.md) · [문서 인덱스](../../docs/README.md)

공정 한 단계의 **핵심 동작**만 담은 클래스 여섯 개다. 도구를 집고 놓는 일은 여기에 없다.
모든 메서드는 "필요한 도구를 이미 들고 있다"는 전제에서 시작하고, 도구를 든 채로 끝난다.

| 파일 | 클래스 | 메서드 | 전제 도구 | 좌표 분류 |
|------|--------|--------|-----------|-----------|
| [`dough_task.py`](dough_task.py) | `DoughTask` | `place_dough_with_tongs()` | 집게 | `dough` |
| [`press_task.py`](press_task.py) | `PressTask` | `press_dough()` | 프레스 | `press` |
| [`plate_setting_task.py`](plate_setting_task.py) | `PlateSettingTask` | `pick_and_place_plate()` | 없음 | `plate` |
| [`flip_task.py`](flip_task.py) | `FlipTask` | `flip_item_with_spatula()` | 뒤집개 | `spatula` |
| [`source_task.py`](source_task.py) | `SourceTask` | `dispense_source()` | 소스병 | `source` |
| [`powder_task.py`](powder_task.py) | `PowderTask` | `sprinkle_powder()` | 가루통 | `powder` |

모션 하나하나의 순서와 좌표는 [공정 워크플로우 문서](../../docs/03-workflow.md)에 표로 있다. 이 문서는 **클래스의 틀**과 **단계별 제어 기법의 선택 이유**를 다룬다.

---

## 1. 공통 틀

여섯 클래스는 모양이 같다.

```python
class XxxTask:
    def __init__(self, node: Node, io: IOManager = None):
        self._node = node
        self._io = io
        self._logger = node.get_logger()

    def _get_io(self):
        if self._io is None:
            self._io = IOManager(self._node)   # 넘겨받지 않았으면 직접 만든다
        return self._io

    def 동작(self) -> bool:
        from DSR_ROBOT2 import ...             # 메서드 안에서 import
        io = self._get_io()
        p = get_poses()['분류']
        ...                                    # 모션 순서
        return True
```

| 규칙 | 이유 |
|------|------|
| 생성자에서 `IOManager`를 받는다 | 여러 태스크가 하나를 공유한다. 일시정지 콜백이 걸린 인스턴스를 그대로 쓰게 된다 |
| `DSR_ROBOT2`를 메서드 안에서 import한다 | 노드가 `DR_init`에 지정되기 전에 모듈이 import되어도 오류가 나지 않는다 |
| 좌표를 코드에 쓰지 않고 `get_poses()`에서 꺼낸다 | 티칭 값이 바뀌어도 태스크 코드를 고치지 않는다 |
| 클래스끼리 서로 참조하지 않는다 | 단계를 빼거나 순서를 바꿔도 다른 단계에 영향이 없다 |
| 상태를 갖지 않는다 | 같은 인스턴스로 몇 번을 실행해도 결과가 같다 |

메서드는 모두 `True`를 돌려준다. 실패는 예외로만 드러난다.

### 새 단계를 추가하려면

1. `pose_manager.get_poses()`에 좌표 분류를 추가한다.
2. 위의 틀로 태스크 클래스를 만든다.
3. 새 도구가 필요하면 `ToolManager`에 `_pick_*` / `_return_*`을 추가하고 두 `dispatch` 딕셔너리에 등록한다.
4. 진입점 세 곳에 단계를 넣는다 — `TaskManagerNode.run_workflow()`의 `steps`, `run_single_task`의 `TASK_MAP`과 분기, `robot_backend.run_robot_task()`의 `steps`.
5. 키오스크가 새 단계를 보여 줘야 하면 `user_interface.html`의 상태 리스너에 분기를 추가한다.

4번에서 세 곳을 고쳐야 한다는 점이 현재 구조의 비용이다.

---

## 2. 단계별 설계

### 2.1 `DoughTask` — 그리퍼 폭으로 집게를 조작한다

집게에는 구동 장치가 없다. 그리퍼가 집게를 쥔 폭을 바꾸는 것이 곧 집게의 개폐다.

| 그리퍼 프리셋 | 집게의 상태 |
|---------------|-------------|
| `release_65mm` | 집게를 쥐고 있고, 집게는 벌어져 있다 |
| `grip_50mm` | 집게를 더 조여, 집게가 오므려진다 |

동작은 직선 이동과 이 두 폭의 전환만으로 이뤄진다. 반죽을 집고 놓은 뒤 각각 0.5초를 기다려 그리퍼가 폭에 도달할 시간을 준다.

### 2.2 `PressTask` — 위치가 아니라 힘으로 누른다

반죽은 크기와 굳기가 매번 조금씩 다르다. 정해진 높이까지 내려가는 방식으로는 어떤 날은 덜 눌리고 어떤 날은 그릴을 세게 누른다.
그래서 "얼마나 내려갈 것인가"가 아니라 "얼마의 힘으로 누를 것인가"를 정한다.

```python
task_compliance_ctrl(stx=[3000, 3000, 3000, 200, 200, 200])
set_desired_force(fd=[0, 0, -150, 0, 0, 0], dir=[0, 0, 1, 0, 0, 0], mod=DR_FC_MOD_REL)
io.move_line_safe(p['press_down'], vel=80, acc=60)
release_force()
release_compliance_ctrl()
```

| 파라미터 | 값 | 의미 |
|----------|-----|------|
| `stx` | `[3000, 3000, 3000, 200, 200, 200]` | 병진 강성 3개와 회전 강성 3개 |
| `fd` | Z에 −150 | 목표 힘 150 N (`PRESS_FORCE` 상수) |
| `dir` | Z만 1 | Z축만 힘 제어, 나머지는 위치 제어 |
| `mod` | `DR_FC_MOD_REL` | 목표 힘을 상대값으로 적용 |
| 하강 속도 | vel 80, acc 60 | 다른 구간보다 느리게 |

`press_down` 좌표는 하강의 하한 역할을 한다. 요구사항의 "외력 감지로 반죽 위에 멈춘다 → 외력으로 누른다 → 지정 높이에 멈춘다"가 이 세 줄에 대응한다.

누른 뒤에는 도구에 반죽이 붙는다. `move_periodic`으로 도구 좌표계 기준 Z ±30 mm, Rz ±30°를 1초 주기로 5회 흔들어 털어 낸다.
힘 제어를 **해제하고 들어 올린 다음에** 흔든다. 순서가 바뀌면 컴플라이언스가 걸린 채 흔들게 된다.

### 2.3 `PlateSettingTask` — 원호로 접근한다

접시 스택에는 직선이 아니라 곡선으로 접근한다.
`movec`는 경유점과 도착점을 받아 원호를 그리므로, 두 점(`start0`, `start1`)만으로 접시를 잡는 위치까지 감아 들어가는 경로를 만든다.

이 클래스는 원호 접근에 `io.move_circle_safe()`를 쓴다. 전 구간이 일시정지와 재시도의 대상이다.
같은 동작을 하는 `ObjectManager`와의 차이는 [managers 문서](../managers/README.md#platesettingtask와의-관계)에 있다.

### 2.4 `FlipTask` — 네 가지 모션을 구간마다 골라 쓴다

<p align="center">
  <img src="../../docs/assets/02_flip_to_plate.gif" alt="뒤집기와 플레이팅 시연" width="608"><br>
  <sub>뒤집개로 팬케이크를 떠서 뒤집고 접시로 옮긴다.</sub>
</p>

한 메서드 안에서 제어 방식이 네 번 바뀐다.

| 구간 | 모션 | 고른 이유 |
|------|------|-----------|
| 하강, 진입 | `movel` + 컴플라이언스 + 목표 힘 20 N | 뒤집개 날이 그릴 면을 따라가야 한다. 티칭 높이와 실제 높이의 차이를 흡수한다 |
| 스윙 마지막 | `movel(time=0.6)` | 팬케이크가 관성으로 넘어가야 한다. 속도가 아니라 걸리는 시간을 정한다 |
| 스윕 | `movesx` (스플라인) | 경유점에서 멈추지 않고 곡선으로 쓸어야 한다 |
| 접시에 내려놓기 | `movel(time=0.5)` | 손목을 빠르게 돌려 떨어뜨린다 |

**컴플라이언스 설정**

```python
task_compliance_ctrl(stx=[3000, 3000, 100, 100, 100, 100])
set_desired_force(fd=[0, 0, 20, 0, 0, 0], dir=[0, 0, 1, 0, 0, 0], mod=DR_FC_MOD_ABS)
```

| | 프레스 | 뒤집기 |
|---|--------|--------|
| Z 강성 | 3000 | 100 |
| 회전 강성 | 200 | 100 |
| 목표 힘 | 150 N | 20 N |
| 힘 모드 | 상대 (`REL`) | 절대 (`ABS`) |
| 목적 | 세게 누른다 | 가볍게 밀착해 미끄러진다 |

프레스는 단단하게 버티며 큰 힘을 내고, 뒤집기는 Z와 회전을 모두 무르게 풀어 날이 면에 맞춰지게 한다. X·Y 강성은 3000으로 두어 수평 경로는 유지한다.

**스플라인을 쓴 이유**

```python
io.move_line_safe(p['sweep_1'], vel=100, acc=60)
io.move_spline_safe([p['sweep_2'], p['sweep_3'], p['sweep_4']], vel=100, acc=100)
```

`movel` 세 번으로 나누면 경유점마다 멈췄다가 다시 출발한다.
`movesx`는 세 점을 지나는 하나의 곡선을 만들어 멈추지 않고 지나간다.

**힘 제어 해제 시점**

스윕이 끝난 직후, 들어 올리기 전에 `release_force()`와 `release_compliance_ctrl()`을 부른다. 그릴 면을 떠난 뒤에는 밀착할 대상이 없다.

**래퍼를 쓰지 않는 두 줄**

`movel(p['swing_3'], time=0.6)`과 `movel(p['plate_down'], time=0.5)`는 `IOManager`를 거치지 않는다.
래퍼의 재시도는 "끊기면 같은 목표로 다시 간다"인데, 이 두 동작은 도중에 끊긴 뒤 다시 해도 원래의 효과가 나지 않는다.

### 2.5 `SourceTask` — 조이는 것이 곧 분출이다

소스병은 눌러 짜는 용기다. 40 mm로 쥐고 있다가 20 mm로 조이면 소스가 나온다.

```python
io.move_line_safe(p['plate1'])
io.move_line_safe(p['plate2'])       # 같은 위치에서 Rz만 −89 → 90
io.gripper_close('20mm')             # 조인다
move_spiral(rev=5, rmax=30.0, lmax=-20, v=80, a=80, axis=DR_AXIS_Z, ref=DR_BASE)
mwait(0.5)
```

| `move_spiral` 인자 | 값 | 의미 |
|--------------------|-----|------|
| `rev` | 5 | 5바퀴 |
| `rmax` | 30.0 | 최대 반경 30 mm |
| `lmax` | −20 | 축 방향으로 −20 mm 이동 |
| `v`, `a` | 80, 80 | 속도, 가속도 |
| `axis`, `ref` | `DR_AXIS_Z`, `DR_BASE` | 베이스 좌표계의 Z축을 중심으로 |

접시 위에 지름 60 mm의 나선을 그린다. 조인 직후에 나선을 시작하므로 소스가 나오는 동안 병 끝이 움직인다.

이 메서드는 그립을 다시 40 mm로 풀지 않는다. 병은 조인 채로 `ToolManager`에 넘어가 거치대에서 놓인다 ([KI-18](../../docs/07-retrospective.md#3-알려진-이슈)).

### 2.6 `PowderTask` — 뒤집고 흔든다

가루통은 뒤집는다고 가루가 쏟아지지 않는다. 흔들어야 나온다.

<p align="center">
  <img src="../../docs/assets/03_topping.gif" alt="가루 토핑 시연" width="640"><br>
  <sub>가루통을 접시 위에서 기울여 흔든다. 소스는 앞 단계에서 뿌려진 상태다.</sub>
</p>

```python
io.move_line_safe(p['plate_above'], vel=100, acc=100)
io.move_line_safe(p['plate_flipped'], vel=100, acc=100)     # Rz −140 → 141
move_periodic(amp=[0, -15, 30, 30, 0, 0], period=[0, 1, 1, 1, 0, 0],
              atime=0.5, repeat=5, ref=DR_BASE)
io.move_line_safe(p['plate_above'], vel=100, acc=100)       # 다시 세운다
```

| `move_periodic` 인자 | 값 | 의미 |
|----------------------|-----|------|
| `amp` | Y −15 mm, Z 30 mm, Rx 30° | 세 축을 동시에 흔든다 |
| `period` | 해당 축 1초 | 1초에 한 번 |
| `atime` | 0.5 | 가감속 시간 |
| `repeat` | 5 | 5회 |
| `ref` | `DR_BASE` | 베이스 좌표계 기준 |

코드에는 `movel(time=0.3)`으로 두 자세 사이를 빠르게 오가는 이전 구현이 주석으로 남아 있다.
두 자세를 오가는 방식은 흔드는 방향이 하나로 정해지지만, 주기 모션은 축마다 진폭을 따로 줄 수 있어 위아래·앞뒤·기울임을 섞을 수 있다.

프레스의 도구 털기와 같은 API를 쓰지만 기준 좌표계가 다르다. 프레스는 도구 기준(`DR_TOOL`)으로 도구 축을 따라 흔들고, 가루는 베이스 기준(`DR_BASE`)으로 접시 위에서 흔든다.

---

## 3. 정지와 복구에서의 동작

태스크는 정지를 직접 다루지 않는다. `IOManager`의 래퍼 모션을 쓰는 것만으로 일시정지 대기와 재시도가 적용된다.
래퍼를 쓰지 않는 호출은 그 대상에서 빠진다.

| 클래스 | 래퍼를 거치는 모션 | 직접 호출 |
|--------|--------------------|-----------|
| `DoughTask` | 전부 | — |
| `PressTask` | 접근, 하강, 상승 | `move_periodic`, 힘 제어 API |
| `PlateSettingTask` | 전부 | — |
| `FlipTask` | 하강, 진입, 스윙 앞부분, 스윕, 이송, 복귀 | `movel(time=)` 2회, 힘 제어 API |
| `SourceTask` | 접시 위 이동 | `move_spiral` |
| `PowderTask` | 접시 위 이동, 뒤집기, 세우기 | `move_periodic` |

힘 제어 구간(프레스의 하강, 뒤집기의 하강~스윕)에서 정지가 걸리면 래퍼는 위치 모션을 다시 실행하지만 컴플라이언스와 목표 힘을 다시 걸지는 않는다.
이 제약과 개선 방향은 [안전·복구 설계서 11절](../../docs/04-safety-recovery.md#11-보호-범위와-한계)과 [회고 문서](../../docs/07-retrospective.md#4-개선-로드맵)에 있다.

---

## 4. 레거시 스크립트와의 대응

패키지 루트의 `*_test.py`는 리팩터링 전 구현이다. 같은 동작이 어떻게 나뉘었는지 보려면 다음을 비교한다.

| 레거시 | 도구 pick / return | 핵심 동작 |
|--------|--------------------|-----------|
| [`dough_grip_test.py`](../dough_grip_test.py) `perform_task_dough_grip()` | `ToolManager._pick_tongs()` / `_return_tongs()` | `DoughTask` |
| [`press_test.py`](../press_test.py) `perform_task_press()` | `_pick_presser()` / `_return_presser()` | `PressTask` |
| [`plate_setting_test.py`](../plate_setting_test.py) `perform_task_plate_setting()` | — | `PlateSettingTask` |
| [`spatula_test.py`](../spatula_test.py) `perform_task_spatula()` | `_pick_spatula()` / `_return_spatula()` | `FlipTask` |
| [`source_test.py`](../source_test.py) `perform_task_source()` | `_pick_source_bottle()` / `_return_source_bottle()` | `SourceTask` |
| [`powder_test.py`](../powder_test.py) `perform_task_powder_snap()` | `_pick_powder_bottle()` / `_return_powder_bottle()` | `PowderTask` |

레거시 스크립트는 그리퍼 함수와 서비스 클라이언트를 파일마다 따로 갖고 있고, 좌표가 함수 안에 적혀 있으며, 일시정지와 복구를 지원하지 않는다.
