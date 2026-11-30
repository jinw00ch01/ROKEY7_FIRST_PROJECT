# 05. 설치·운영 가이드

[← 04. 안전·복구](04-safety-recovery.md) · [문서 인덱스](README.md) · 다음: [06. 테스트·검증 →](06-testing.md)

처음 환경을 만드는 것부터 매장에서 운영하는 것까지의 절차를 다룬다.

---

## 1. 준비물

### 1.1 하드웨어

| 분류 | 품목 | 비고 |
|------|------|------|
| 로봇 | Doosan M0609 (6축, 가반하중 6 kg, 작업반경 900 mm) | |
| 컨트롤러 | Doosan 컨트롤 박스 | 디지털 출력 1·2·3번을 그리퍼에 연결 |
| 그리퍼 | 컨트롤러에 TCP 이름 `GripperDA_v1`로 등록된 그리퍼 | 핀 조합으로 폭 6종 |
| 안전 장치 | 외부 비상정지 버튼, 티칭 펜던트 | |
| 도구 | 집게, 프레스, 뒤집개, 소스병, 가루통과 각 거치대 | 위치는 티칭 좌표와 일치해야 한다 |
| 조리 기구 | 그릴, 접시 스택, 반죽 공급 위치 | 〃 |
| 제어 PC | Ubuntu 22.04 | 로봇 컨트롤러와 이더넷으로 연결 |
| UI 단말 | 웹 브라우저가 있는 기기 | Chrome 권장 (음성 안내에 Web Speech API 사용) |

### 1.2 소프트웨어

| 항목 | 버전 | 설치 위치 |
|------|------|-----------|
| Ubuntu | 22.04 LTS | 제어 PC |
| ROS 2 | Humble | 제어 PC |
| Python | 3.10 | 제어 PC |
| [`doosan-robot2`](https://github.com/doosan-robotics/doosan-robot2) | Humble 대응 버전 | 제어 PC 워크스페이스 `src/` |
| `firebase-admin` | 6.0.0 이상 | 제어 PC (`pip`) |
| Firebase JS SDK | 8.10.0 | HTML에서 CDN으로 로드. 설치 불필요 |

### 1.3 컨트롤러 사전 설정

컨트롤러(티칭 펜던트)에 다음 이름이 등록되어 있어야 한다. 이름이 다르면 `IOManager`가 동작을 거부한다 ([Tool/TCP 검증](04-safety-recovery.md#9-tooltcp-검증)).

| 항목 | 등록 이름 |
|------|-----------|
| Tool (무게 설정) | `Tool Weight` |
| TCP | `GripperDA_v1` |

---

## 2. 설치

### 2.1 워크스페이스 구성

이 저장소는 ROS 2 패키지 `cobot1` 하나다. 워크스페이스의 `src/` 아래에 둔다.

```bash
mkdir -p ~/cobot_ws/src && cd ~/cobot_ws/src

# 1) Doosan 드라이버 — 설치 절차는 공식 저장소의 안내를 따른다
git clone -b humble https://github.com/doosan-robotics/doosan-robot2.git

# 2) 이 저장소
git clone https://github.com/jinw00ch01/ROKEY7_FIRST_PROJECT.git cobot1
```

구성이 끝난 모습:

```
~/cobot_ws/
└── src/
    ├── doosan-robot2/        # dsr_bringup2, dsr_msgs2, DSR_ROBOT2, DR_init 제공
    └── cobot1/               # 이 저장소
        ├── cobot1/           # 파이썬 패키지 (helpers, managers, tasks)
        ├── backend/          # 백엔드 서버와 웹 UI
        ├── script/           # 보조 도구
        ├── docs/             # 문서
        ├── setup.py
        └── package.xml
```

### 2.2 파이썬 의존성

```bash
cd ~/cobot_ws/src/cobot1
pip install -r requirements.txt
```

`rclpy`, `std_msgs`, `std_srvs`, `dsr_msgs2`, `DR_init`은 ROS 2 Humble과 `doosan-robot2`에 포함되어 있어 따로 설치하지 않는다.

### 2.3 빌드

```bash
cd ~/cobot_ws
colcon build --packages-select cobot1
source install/setup.bash
```

파이썬 코드나 좌표를 고친 뒤에는 다시 빌드하고 `source`해야 반영된다.

### 2.4 Firebase 설정

백엔드와 웹 UI는 같은 Firebase Realtime Database를 본다.

**저장소에 들어 있는 프로젝트를 그대로 쓰는 경우**

1. 프로젝트 관리자에게 서비스 계정 키(JSON)를 받는다.
2. `backend/` 폴더에 넣는다. 파일 이름은 `robot_backend.py`의 `SERVICE_ACCOUNT_KEY_PATH`에 적힌 이름과 같아야 한다.

서비스 계정 키는 `.gitignore`의 `*.json` 규칙으로 커밋에서 제외된다. 저장소에 올리지 않는다.

**자기 Firebase 프로젝트로 바꾸는 경우**

| 바꿀 곳 | 내용 |
|---------|------|
| `backend/robot_backend.py` | `SERVICE_ACCOUNT_KEY_PATH` (키 파일 이름), `DATABASE_URL` |
| `backend/index.html` | `firebaseConfig` 객체 |
| `backend/user_interface.html` | `firebaseConfig` 객체 |

Realtime Database를 만들고, 웹 앱을 등록해 `firebaseConfig`를 받고, 서비스 계정 키를 발급받으면 된다.
웹 UI는 로그인 없이 `robot_status`를 읽고 `robot_commands`에 쓰므로, 데이터베이스 규칙이 이를 허용해야 동작한다.
이 구성의 보안상 의미는 [07. 회고의 KI-12](07-retrospective.md#3-알려진-이슈)를 참고한다.

---

## 3. 실행

모든 실행 방법에서 **로봇 드라이버를 먼저** 띄워야 한다. 드라이버가 떠야 `/dsr01/...` 서비스가 생긴다.

### 3.1 로봇 드라이버

```bash
# 가상 로봇 (에뮬레이터 + RViz)
ros2 launch dsr_bringup2 dsr_bringup2_rviz.launch.py mode:=virtual host:=127.0.0.1 port:=12345 model:=m0609

# 실제 로봇
ros2 launch dsr_bringup2 dsr_bringup2_rviz.launch.py mode:=real host:=192.168.1.100 port:=12345 model:=m0609
```

`host`는 컨트롤러 IP다. 제어 PC가 같은 대역에 있어야 한다.

### 3.2 실행 방법 선택

| 방법 | 명령 | 용도 | 일시정지·복구 |
|------|------|------|:-------------:|
| A. 웹 UI + 백엔드 | `python3 robot_backend.py` | 실제 운영 | 지원 |
| B. 전체 공정 CLI | `ros2 run cobot1 task_manager` | UI 없이 전체 공정 확인 | 미지원 |
| C. 단계 단독 실행 | `ros2 run cobot1 run_task` | 좌표 티칭, 단계별 디버깅 | 미지원 |
| D. 레거시 스크립트 | `ros2 run cobot1 press_test` 등 | 리팩터링 전 코드와 비교 | 미지원 |

#### A. 웹 UI + 백엔드

```bash
# 새 터미널
source ~/cobot_ws/install/setup.bash
cd ~/cobot_ws/src/cobot1/backend
python3 robot_backend.py
```

`[MAIN] 서버 대기 중...`이 출력되면 준비가 끝난 것이다. 시작 과정에서 다음이 순서대로 일어난다.

1. Firebase 연결, 이전 실행에서 남은 명령 큐 삭제
2. 태스크 노드 생성, `IOManager` 초기화 (MANUAL → Tool/TCP 설정 → AUTONOMOUS)
3. 제어 노드와 서비스 클라이언트 생성
4. 제어 노드 spin 스레드, 상태 폴링 스레드 시작
5. `robot_status`를 `대기 중`으로 갱신

그다음 브라우저에서 HTML 파일을 연다. 웹 서버 없이 파일을 직접 열어도 된다.

| 화면 | 파일 |
|------|------|
| 고객 키오스크 | `backend/user_interface.html` |
| 관리자 대시보드 | `backend/index.html` (키오스크 화면의 ⚙️ 버튼으로도 이동) |

두 HTML과 CSS, 이미지 파일은 서로 상대 경로로 참조하므로 같은 폴더에 있어야 한다.

#### B. 전체 공정 CLI

```bash
ros2 run cobot1 task_manager                                           # 소스·가루 없이
ros2 run cobot1 task_manager --ros-args -p source:=source1 -p powder:=powder1
```

`source`, `powder`는 `none`이 아니면 해당 단계를 수행한다. 진행 상황은 다른 터미널에서 볼 수 있다.

```bash
ros2 topic echo /dsr01/workflow_status
```

#### C. 단계 단독 실행

도구 pick → 단계 수행 → 도구 return까지 한 번에 한다.

```bash
ros2 run cobot1 run_task --ros-args -p task:=dough     # 반죽 배치
ros2 run cobot1 run_task --ros-args -p task:=press     # 프레스
ros2 run cobot1 run_task --ros-args -p task:=plate     # 접시 세팅
ros2 run cobot1 run_task --ros-args -p task:=spatula   # 뒤집기
ros2 run cobot1 run_task --ros-args -p task:=source    # 소스
ros2 run cobot1 run_task --ros-args -p task:=powder    # 가루
```

#### D. 레거시 스크립트

리팩터링 전의 독립 실행 파일이다. 새 구조와 동작을 비교할 때 쓴다.

```bash
ros2 run cobot1 dough_grip_test
ros2 run cobot1 press_test
ros2 run cobot1 plate_setting_test
ros2 run cobot1 spatula_test
ros2 run cobot1 source_test
ros2 run cobot1 powder_test
ros2 run cobot1 main              # 레거시 전체 공정 (접시 세팅 제외)
```

`setup.py`에는 이 밖에도 `move_basic`, `force_test` 등의 항목이 남아 있지만 대응하는 모듈이 저장소에 없어 실행되지 않는다 ([KI-06](07-retrospective.md#3-알려진-이슈)).

### 3.3 보조 도구 — 로봇 모니터 GUI

```bash
source ~/cobot_ws/install/setup.bash
python3 ~/cobot_ws/src/cobot1/script/robot_gui.py
```

관절 각도, 관절 토크, TCP 좌표, 로봇 상태 코드를 0.5초마다 갱신해 보여 준다. 좌표를 티칭할 때 현재 TCP 값을 읽는 데 쓴다. 자세한 내용은 [script 문서](../script/README.md)에 있다.

---

## 4. 두 대로 운영하기

고객에게 보이는 화면과 로봇을 제어하는 PC를 나눠 쓰는 구성이다.

```mermaid
flowchart LR
    subgraph U["UI 단말"]
        B["브라우저<br/>user_interface.html<br/>index.html"]
    end
    subgraph C["제어 PC"]
        T1["터미널 1<br/>dsr_bringup2"]
        T2["터미널 2<br/>robot_backend.py"]
    end
    FB[("Firebase")]
    R["로봇 컨트롤러"]

    B <-->|"인터넷"| FB
    T2 <-->|"인터넷"| FB
    T1 <-->|"이더넷"| R
    T2 -->|"ROS 2"| T1
```

| | UI 단말 | 제어 PC |
|---|---------|---------|
| 역할 | 주문 입력, 진행 표시, 관리자 제어 | 드라이버, 백엔드, 공정 실행 |
| 필요한 것 | 브라우저, 저장소의 `backend/` 폴더 | Ubuntu 22.04, ROS 2 Humble, 드라이버, 빌드된 `cobot1` |
| 네트워크 | 인터넷 | 인터넷 + 로봇과 이더넷 |

두 기기가 같은 네트워크에 있을 필요는 없다. 각자 인터넷에만 연결되면 된다.

**주문 한 건의 흐름**

| 순서 | UI 단말 | 제어 PC |
|:----:|---------|---------|
| 1 | 먹고가기 / 포장하기 선택 | |
| 2 | 토핑 선택 후 `팬케이크 굽기 시작!` | |
| 3 | | 시작 요청 수신, 공정 시작 |
| 4 | 단계에 맞춰 애니메이션과 음성 안내 | 단계마다 `status_text` 갱신 |
| 5 | 완성 모달, 30초 뒤 홈으로 | `완료 - 대기 중` |

**정지가 발생했을 때**

| 순서 | UI 단말 | 제어 PC |
|:----:|---------|---------|
| 1 | 오류 모달 표시 | 정지 감지, 그리퍼 복원, 상태 전송 |
| 2 | 모달을 닫고 ⚙️로 대시보드 이동 | |
| 3 | 원인을 제거하고 해제 버튼 클릭 (비상정지는 물리 버튼을 먼저 푼다) | |
| 4 | | 4단계 복구 절차 수행 |
| 5 | 진행 화면으로 돌아가 이어 보기 | 중단된 모션부터 공정 재개 |

---

## 5. 좌표 수정

모든 티칭 좌표는 [`cobot1/helpers/pose_manager.py`](../cobot1/helpers/pose_manager.py)에 있다.

**기존 좌표를 고칠 때** — `get_poses()` 안의 값만 바꾼다.

```python
'dough': {
    'dough_start_2': posx([461, 241, 6, 36, -178, 36]),   # Z를 바꾸면 반죽 집는 높이가 바뀐다
}
```

**새 좌표를 추가할 때** — 해당 분류에 키를 추가하고, 태스크에서 `p['새_키']`로 쓴다.

**새 공정용 분류를 추가할 때** — `get_poses()`가 돌려주는 딕셔너리에 분류를 하나 더 넣는다.

**관절 좌표** — `JOINT_POSES` 딕셔너리에 추가한다. `posx()`가 필요 없는 일반 리스트다.

고친 뒤에는 다시 빌드한다.

```bash
cd ~/cobot_ws && colcon build --packages-select cobot1 && source install/setup.bash
```

**권장 절차**

1. 티칭 펜던트나 `robot_gui.py`로 목표 자세의 TCP 좌표를 읽는다.
2. `pose_manager.py`를 고치고 빌드한다.
3. 가상 모드에서 `run_task`로 해당 단계만 돌려 경로를 확인한다.
4. 실제 로봇에서 속도를 낮춰 다시 확인한다.

뒤집개 반납 좌표만은 예외로 [`tool_manager.py`](../cobot1/managers/tool_manager.py)의 `_return_spatula()` 안에 있다.

---

## 6. 운영 체크리스트

**시작 전**

- [ ] 비상정지 버튼이 풀려 있고, 손이 닿는 곳에 있다
- [ ] 도구 5종이 각 거치대에 제자리로 놓여 있다
- [ ] 접시 스택, 반죽, 소스병, 가루통이 채워져 있다
- [ ] 컨트롤러의 Tool / TCP가 `Tool Weight` / `GripperDA_v1`이다
- [ ] 드라이버가 떠 있고 `ros2 service list | grep dsr01`에 서비스가 보인다
- [ ] 백엔드에 `서버 대기 중...`이 출력됐다
- [ ] 대시보드의 상태가 `대기 중`이다

**종료할 때**

- [ ] 공정이 끝나 상태가 `완료 - 대기 중`이다
- [ ] 백엔드를 `Ctrl+C`로 끈다. 명령 큐가 비워지고 상태가 `서버 종료됨`으로 바뀐다
- [ ] 드라이버를 끈다

---

## 7. 문제 해결

| 증상 | 원인 | 조치 |
|------|------|------|
| `AttributeError: 'NoneType' object has no attribute 'create_client'` | `DSR_ROBOT2`를 import하기 전에 `DR_init.__dsr__node`가 설정되지 않았다 | 노드를 만든 직후 `DR_init.__dsr__node = node`를 넣는다 |
| 서비스 대기 시간 초과, `IOManager` 초기화에서 멈춤 | 드라이버가 떠 있지 않다 | 드라이버를 먼저 실행한다 |
| `ModuleNotFoundError: No module named 'DR_init'` 또는 `'cobot1'` (백엔드 실행 시) | 워크스페이스를 `source`하지 않았다 | `source ~/cobot_ws/install/setup.bash` |
| `RuntimeError: Tool/TCP 설정 불일치 - 동작 거부` | 컨트롤러에 다른 Tool / TCP가 선택되어 있다 | 컨트롤러에서 `Tool Weight` / `GripperDA_v1`로 바꾸고 다시 시작한다 |
| 백엔드 시작 시 Firebase 인증 오류 | 서비스 계정 키가 없거나 파일 이름이 다르다 | [2.4](#24-firebase-설정) 참고 |
| 시작 버튼을 눌러도 반응이 없다 | 백엔드가 꺼져 있거나, 데이터베이스 규칙이 쓰기를 막는다 | 백엔드 로그에 `시작 요청:`이 찍히는지 본다 |
| 일시정지·재개가 먹지 않는다 | 방법 B·C·D로 실행했다 | 일시정지는 백엔드(방법 A)에서만 동작한다 |
| 보호정지 해제 후 곧바로 다시 멈춘다 | 외력이 아직 걸려 있다 | 로봇에 닿아 있는 것을 치우고 다시 해제한다 |
| 비상정지 해제가 되지 않는다 | 물리 버튼이 눌린 채다 | 버튼을 시계 방향으로 돌려 푼 뒤 해제 버튼을 누른다 |
| 좌표를 바꿨는데 그대로 움직인다 | 빌드하지 않았다 | `colcon build` 후 `source`, 백엔드 재시작 |
| 뒤집개 반납에서 계속 걸린다 | 거치대 위치가 티칭 때와 다르다 | 거치대를 맞추거나 `_return_spatula()`의 기준 좌표를 다시 잡는다 |
| 키오스크에서 음성이 나오지 않는다 | 브라우저가 Web Speech API나 한국어 음성을 지원하지 않는다 | Chrome을 쓴다. 첫 클릭 이후부터 음성이 나온다 |
