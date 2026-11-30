# script — 보조 도구

[← 메인 README](../README.md) · [문서 인덱스](../docs/README.md)

공정 실행과는 별개로, 개발과 티칭을 돕는 도구를 둔다. 현재는 로봇 모니터 GUI 하나가 있다.

---

## `robot_gui.py` — 로봇 모니터

로봇의 현재 상태를 한 창에 모아 보여 주는 Tkinter 프로그램이다. 좌표를 티칭할 때 현재 TCP 값을 읽거나, 동작 중 관절 토크를 지켜보는 데 쓴다.

### 실행

```bash
source ~/cobot_ws/install/setup.bash
python3 ~/cobot_ws/src/cobot1/script/robot_gui.py
```

드라이버가 먼저 떠 있어야 한다. `setup.py`의 실행 항목으로 등록되어 있지 않으므로 `ros2 run`이 아니라 파이썬으로 직접 실행한다.
Tkinter가 없으면 `sudo apt install python3-tk`로 설치한다.

### 화면

| 영역 | 표시 내용 |
|------|-----------|
| Robot Control | `SERVO ON`, `SERVO OFF` 버튼 |
| Robot State | 로봇 상태 코드 (숫자) |
| TCP Pose | X, Y, Z (mm), RX, RY, RZ (deg) |
| Joint Data | J1 ~ J6의 각도 (deg)와 토크 (Nm) |

### 구조

```mermaid
flowchart LR
    subgraph GUI["robot_gui.py 프로세스"]
        TK["Tkinter 메인 루프<br/>RobotGui"]
        SP["ROS spin 스레드<br/>spin_once 0.1초"]
        N["MonitorNode<br/>m0609_total_monitor"]
        SP --> N
        SP -->|"update_display()"| TK
    end
    DRV["드라이버"]
    DRV -->|"/dsr01/joint_states"| N
    N -->|"0.5초 타이머로 서비스 3개 호출"| DRV
    TK -->|"버튼 → SetRobotMode"| N
```

| 데이터 | 받는 방법 | 인터페이스 |
|--------|-----------|------------|
| 관절 각도 | 토픽 구독 | `/dsr01/joint_states` (`sensor_msgs/JointState`) |
| 로봇 상태 | 서비스, 0.5초마다 | `/dsr01/system/get_robot_state` |
| TCP 좌표 | 서비스, 0.5초마다 | `/dsr01/aux_control/get_current_posx` |
| 관절 토크 | 서비스, 0.5초마다 | `/dsr01/aux_control/get_joint_torque` |

Tkinter의 메인 루프와 ROS 2의 spin은 둘 다 스레드를 붙잡고 있으려 한다. 그래서 Tkinter를 메인 스레드에 두고, ROS 쪽은 별도 스레드에서 `spin_once(timeout_sec=0.1)`을 반복하며 매번 화면을 갱신한다.
서비스 호출은 `call_async()`에 완료 콜백을 달아, 응답이 오면 노드의 필드만 바꾼다.

### 참고

- 관절 각도는 토픽에서 라디안으로 들어오며 도로 바꿔 표시한다.
- 로봇 상태는 숫자로만 나온다. 코드의 의미는 [안전·복구 설계서 2절](../docs/04-safety-recovery.md#2-감지--로봇-상태-폴링)의 표를 참고한다.
- `SERVO ON` / `SERVO OFF` 버튼은 이름과 달리 `SetRobotMode` 서비스에 각각 1(AUTONOMOUS)과 0(MANUAL)을 보낸다. 서보 전원을 켜고 끄는 `SetRobotControl`이 아니다.
- 이 도구는 `robot_backend.py`와 동시에 실행해도 된다. 읽기 위주이고 별도 노드를 쓴다. 다만 버튼으로 모드를 바꾸면 진행 중인 공정에 영향을 준다.
