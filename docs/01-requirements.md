# 01. 요구사항 명세서

[← 메인 README](../README.md) · [문서 인덱스](README.md) · 다음: [02. 아키텍처 설계서 →](02-architecture.md)

이 문서는 팬케이크 공정 자동화 시스템이 **무엇을 해야 하는지**를 정리하고, 각 요구사항이 **코드의 어디에서 어떻게 구현되었는지**를 추적한다.
원본 요구사항 메모는 [`cobot1/requirement/`](../cobot1/requirement/README.md)에 보존되어 있으며, 이 문서는 그것을 제품 관점으로 재구성한 것이다.

---

## 1. 제품 정의

| 항목 | 내용 |
|------|------|
| 제품명 | 요정의 팬케이크 공방 — Doosan M0609 팬케이크 공정 자동화 로봇 셀 |
| 한 줄 정의 | 고객이 키오스크에서 토핑을 고르면, 협동 로봇 1대가 도구 5종을 스스로 바꿔 가며 반죽 배치부터 토핑까지 수행하는 무인 조리 셀 |
| 대상 환경 | 협동 로봇 1대 + 고정 배치된 그릴·도구 거치대·접시 스택으로 구성된 단일 작업대 |
| 운영 형태 | 제어 PC 1대(로봇 드라이버 + 백엔드) + UI 단말 1대(브라우저), 둘 사이는 Firebase Realtime Database로 연결 |

### 1.1 이해관계자

| 역할 | 관심사 | 접점 |
|------|--------|------|
| 고객 | 주문이 쉽고, 진행 상황이 보이고, 문제가 생기면 알 수 있어야 한다 | [`user_interface.html`](../backend/user_interface.html) (키오스크) |
| 매장 관리자 | 로봇을 멈추고 재개할 수 있어야 하고, 안전 정지 후 현장에서 복구할 수 있어야 한다 | [`index.html`](../backend/index.html) (대시보드) |
| 개발자 / 티칭 담당 | 좌표를 한 곳에서 고치고, 공정 한 단계만 따로 돌려 볼 수 있어야 한다 | `ros2 run cobot1 run_task`, [`pose_manager.py`](../cobot1/helpers/pose_manager.py) |

### 1.2 범위

**포함**

- 반죽 배치 → 프레스 → 접시 세팅 → 뒤집기·플레이팅 → 소스 → 가루의 6단계 공정
- 집게·프레스·뒤집개·소스병·가루통 5종 도구의 자동 pick / return
- 웹 기반 주문·모니터링·제어, 일시정지/재개, 보호정지·비상정지 감지와 복구

**제외 (현재 버전에서 다루지 않음)**

- 비전 인식: 모든 위치는 티칭된 고정 좌표다. 반죽·접시·도구가 정해진 자리에 있다고 가정한다.
- 그릴 온도 제어와 굽기 시간 관리
- 다중 주문 스케줄링, 결제, 주문 이력 저장
- 사용자 인증 (Firebase 규칙에 의존)

---

## 2. 유스케이스

```mermaid
flowchart LR
    C(["고객"])
    M(["관리자"])
    D(["개발자"])

    subgraph SYS["팬케이크 공정 자동화 시스템"]
        UC1["UC-1 토핑을 선택해 주문한다"]
        UC2["UC-2 조리 진행 상황을 본다"]
        UC3["UC-3 공정을 시작한다"]
        UC4["UC-4 일시정지하고 재개한다"]
        UC5["UC-5 보호정지를 해제한다"]
        UC6["UC-6 비상정지를 해제한다"]
        UC7["UC-7 단계 하나만 단독 실행한다"]
        UC8["UC-8 좌표를 수정한다"]
    end

    C --> UC1
    C --> UC2
    M --> UC3
    M --> UC4
    M --> UC5
    M --> UC6
    D --> UC7
    D --> UC8
```

### UC-1 / UC-2 고객 주문 흐름 (기본 시나리오)

1. 고객이 키오스크에서 `먹고가기` 또는 `포장하기`를 누른다. 음성 안내가 나온다.
2. 시럽(선택없음 / 블루베리맛 소스)과 마법 가루(선택없음 / 팝핑 캔디 가루)를 고른다.
3. `팬케이크 굽기 시작!`을 누르면 시작 요청이 Firebase 큐에 들어간다.
4. 백엔드가 요청을 꺼내 로봇 공정을 시작하고, 단계가 바뀔 때마다 상태 문구를 갱신한다.
5. 키오스크는 상태 문구에 맞춰 애니메이션과 음성 안내를 바꾼다.
6. 완료되면 완성 모달이 뜨고 30초 뒤 홈 화면으로 돌아간다.

**예외 흐름**

- 공정 중 충돌이 감지되면 키오스크에 오류 모달이 뜨고 애니메이션이 멈춘다. 고객 화면에서는 복구할 수 없고, 관리자가 대시보드에서 해제한다 (→ UC-5).
- 비상정지가 눌리면 관리자가 물리 버튼을 먼저 풀고 대시보드에서 해제한다 (→ UC-6).

### UC-5 보호정지 해제

1. 사람이 로봇에 부딪히는 등 외력이 가해져 컨트롤러가 보호정지(노란 LED)로 들어간다.
2. 백엔드의 상태 폴링이 이를 감지해 `is_safety_stopped`, `is_collided`를 올리고, 그리퍼 출력을 즉시 다시 써서 도구를 놓치지 않게 한다.
3. 대시보드에 충돌 모달이 뜬다. 관리자가 외력을 제거하고 `충돌 해제 및 재개`를 누른다.
4. 백엔드가 4단계 복구 절차를 수행하고, 중단됐던 모션부터 공정을 이어 간다.

상세 절차는 [04. 안전·복구 설계서](04-safety-recovery.md)에 있다.

---

## 3. 기능 요구사항과 구현 추적

상태 표기: ✅ 구현됨 · ⚠️ 부분 구현 또는 알려진 제약 있음 · ⛔ 미구현

### 3.1 공정 (Process)

| ID | 요구사항 | 구현 위치 | 상태 |
|----|----------|-----------|------|
| FR-01 | 6단계 공정을 정해진 순서로 자동 수행한다 | [`task_manager_node.py`](../cobot1/managers/task_manager_node.py) `run_workflow()`, [`robot_backend.py`](../backend/robot_backend.py) `run_robot_task()` | ✅ |
| FR-02 | 도구 5종을 자동으로 집고 반납한다. 도구마다 파지 전략이 달라야 한다 | [`tool_manager.py`](../cobot1/managers/tool_manager.py) `pick_tool()` / `return_tool()` | ✅ |
| FR-03 | 두 개의 도구를 동시에 들거나, 들고 있지 않은 도구를 반납하려 하면 거부한다 | `ToolManager._current_tool` 검사 | ⚠️ 거부는 하지만 호출 측이 반환값을 확인하지 않는다 ([KI-09](07-retrospective.md#3-알려진-이슈)) |
| FR-04 | 집게로 반죽을 집어 그릴 위에 놓는다 | [`dough_task.py`](../cobot1/tasks/dough_task.py) | ✅ |
| FR-05 | 프레스 도구로 반죽을 눌러 편다. 외력을 감지해 반죽 위에서 멈추고, 힘으로 누르고, 지정 높이에서 멈춘다 | [`press_task.py`](../cobot1/tasks/press_task.py) — 컴플라이언스 + 목표 힘 150 N + 목표 좌표 `press_down` | ✅ |
| FR-06 | 프레스 후 도구에 붙은 반죽을 털어 낸다 | `press_task.py` — `move_periodic` 5회 | ✅ |
| FR-07 | 접시를 스택에서 집어 서빙 위치에 반듯하게 내려놓는다 | [`plate_setting_task.py`](../cobot1/tasks/plate_setting_task.py), [`object_manager.py`](../cobot1/managers/object_manager.py) | ✅ |
| FR-08 | 뒤집개로 팬케이크를 뒤집고, 떠서 접시로 옮긴다 | [`flip_task.py`](../cobot1/tasks/flip_task.py) | ✅ |
| FR-09 | 뒤집개를 거치대에 반납할 때 걸림을 감지하면 위치를 보정해 다시 시도한다 | `tool_manager.py` `_return_spatula()` — 힘 감지 재시도 (7 N, 4 mm, 최대 10회) | ⚠️ 10회 모두 실패해도 성공으로 처리된다 (KI-09) |
| FR-10 | 소스를 선택한 경우 소스병을 집어 접시 위에 뿌린다 | [`source_task.py`](../cobot1/tasks/source_task.py) — 그리퍼로 병을 조여 분출 + `move_spiral` | ✅ |
| FR-11 | 가루를 선택한 경우 가루통을 뒤집어 흔들어 뿌린다 | [`powder_task.py`](../cobot1/tasks/powder_task.py) — `move_periodic` 스냅 | ✅ |
| FR-12 | 소스·가루를 선택하지 않으면 해당 단계를 건너뛴다 | `run_robot_task()` 단계 목록 구성, `_step_source()` / `_step_powder()` | ✅ |

### 3.2 원격 제어와 모니터링

| ID | 요구사항 | 구현 위치 | 상태 |
|----|----------|-----------|------|
| FR-20 | 웹 화면에서 토핑을 골라 공정을 시작한다 | `robot_commands/start_requests` 큐, `robot_backend.py` 메인 루프 | ✅ |
| FR-21 | 현재 단계와 정지 상태를 실시간으로 보여 준다 | `robot_status/*`, `update_status()` | ✅ |
| FR-22 | 공정 중 일시정지하고, 같은 지점에서 재개한다 | `pause` / `resume` 명령 → `MovePause` / `MoveResume` + `pause_event` | ✅ |
| FR-23 | 고객 화면은 진행 단계를 애니메이션과 음성으로 안내한다 | `user_interface.html` — `status_text` 리스너, Web Speech API | ⚠️ 문구 대응이 백엔드 단계와 한 칸 어긋난다 (KI-03) |
| FR-24 | 남은 시간을 표시한다 | `index.html`이 `robot_status/remaining_seconds`를 구독 | ⛔ 백엔드가 값을 쓰지 않는다 (KI-05) |
| FR-25 | 브라우저를 새로 고쳐도 진행 화면이 복원된다 | `user_interface.html` — `localStorage` + `is_running` 조회 | ✅ |

### 3.3 안전과 복구

| ID | 요구사항 | 구현 위치 | 상태 |
|----|----------|-----------|------|
| FR-30 | 보호정지(노란불)를 자동 감지해 화면에 알린다 | `_poll_robot_state_loop()` → `_process_robot_state()` | ✅ |
| FR-31 | 비상정지(빨간불)를 자동 감지해 화면에 알린다 | 위와 같음 | ✅ |
| FR-32 | 관리자가 버튼 하나로 보호정지를 해제하고 공정을 이어 간다 | `release_safety_stop`, `resume_collision` 명령 — 4단계 절차 | ✅ |
| FR-33 | 물리 버튼 해제 후 버튼 하나로 비상정지에서 복구한다 | `release_emergency_stop` 명령 — 4단계 절차 | ✅ |
| FR-34 | 정지로 중단된 모션은 복구 후 다시 실행한다 | `IOManager._was_interrupted()` + `move_*_safe()` 재시도 루프 | ⚠️ 래퍼를 거치지 않는 모션은 대상이 아니다 (KI-10) |
| FR-35 | 정지 시 그리퍼가 풀려 도구를 떨어뜨리지 않게 한다 | `IOManager._last_gripper_preset` + `_restore_gripper()` | ✅ |
| FR-36 | Tool/TCP 설정이 잘못된 상태로는 움직이지 않는다 | `IOManager._ensure_tool_tcp()` | ✅ |

### 3.4 개발·유지보수 지원

| ID | 요구사항 | 구현 위치 | 상태 |
|----|----------|-----------|------|
| FR-40 | 공정 한 단계만 단독으로 실행해 볼 수 있다 | [`run_single_task.py`](../cobot1/managers/run_single_task.py) — `-p task:=<이름>` | ✅ |
| FR-41 | 모든 좌표를 한 파일에서 관리한다 | [`pose_manager.py`](../cobot1/helpers/pose_manager.py) | ⚠️ 뒤집개 반납 좌표는 `tool_manager.py`에 직접 적혀 있다 (KI-14) |
| FR-42 | 로봇 API 호출을 래퍼 뒤에 숨긴다 | [`io_manager.py`](../cobot1/helpers/io_manager.py) | ⚠️ 힘 제어·주기 모션 등은 태스크에서 직접 호출한다 |
| FR-43 | 웹 UI 없이 CLI만으로 전체 공정을 실행한다 | `ros2 run cobot1 task_manager` | ✅ |
| FR-44 | 외부 노드가 ROS 2 서비스로 공정을 트리거한다 | `TaskManagerNode` `start_workflow` 서비스 | ⚠️ 서비스는 선언되어 있으나 상시 대기 형태로 동작하지 않는다 (KI-08) |

---

## 4. 비기능 요구사항

| ID | 품질 속성 | 요구 | 설계상 대응 |
|----|-----------|------|-------------|
| NFR-01 | 안전성 | 사람과 접촉하면 멈추고, 사람의 확인 없이는 재개하지 않는다 | 컨트롤러의 보호정지에 의존하고, 재개는 반드시 관리자 버튼을 거친다. 비상정지는 물리 버튼 해제가 선행 조건이다 |
| NFR-02 | 복구성 | 정지 후 공정을 처음부터 다시 하지 않는다 | 모션 단위 재시도, 그리퍼 프리셋 복원, Tool/TCP 재검증 |
| NFR-03 | 응답성 | 정지 상태가 화면에 빠르게 반영된다 | 로봇 상태 0.1초 간격 폴링, 명령 큐 0.1초 간격 폴링 (네트워크 왕복 시간 제외) |
| NFR-04 | 유지보수성 | 좌표·그리퍼 설정 변경이 한 곳에서 끝난다 | `pose_manager.py`, `GRIPPER_PRESETS` |
| NFR-05 | 변경 용이성 | 공정 단계 추가가 기존 단계에 영향을 주지 않는다 | 태스크 클래스가 서로 독립적이고, 공통 의존은 `IOManager`와 `pose_manager`뿐이다 |
| NFR-06 | 운용성 | UI 단말에는 설치가 필요 없다 | 정적 HTML + CDN, Firebase 경유 |
| NFR-07 | 보안 | 서비스 계정 키가 저장소에 올라가지 않는다 | `.gitignore`의 `*.json` 규칙 |

보안과 관련해 남은 과제(웹 클라이언트 인증 부재)는 [07. 회고](07-retrospective.md#3-알려진-이슈)의 KI-12에 적었다.

---

## 5. 제약과 가정

| 구분 | 내용 |
|------|------|
| 하드웨어 | Doosan M0609, 컨트롤러 디지털 출력 1·2·3번으로 제어하는 그리퍼(`GripperDA_v1`) |
| 로봇 설정 | 컨트롤러에 Tool `Tool Weight`, TCP `GripperDA_v1`이 등록되어 있어야 한다 |
| 소프트웨어 | Ubuntu 22.04, ROS 2 Humble, Python 3.10, `doosan-robot2` 드라이버 |
| 작업대 배치 | 그릴·거치대·접시 스택·소스병·가루통 위치가 티칭 시점과 같아야 한다 |
| 네트워크 | 제어 PC와 UI 단말 모두 인터넷에 연결되어야 한다 (Firebase) |
| 동시성 | 한 번에 한 건의 주문만 처리한다 |

---

## 6. 원본 요구사항 문서 대응표

`cobot1/requirement/`의 메모가 어떤 결과물로 이어졌는지 정리한다.

| 원본 문서 | 내용 | 대응 결과물 |
|-----------|------|-------------|
| [`press_requirement.md`](../cobot1/requirement/press_requirement.md) | 프레스 10단계 절차 (외력 감지, 지정 높이 정지, 도구 털기) | `press_task.py`, `ToolManager._pick_presser()` |
| [`plate_setting_requirement.md`](../cobot1/requirement/plate_setting_requirement.md) | 접시 세팅 6단계 절차 | `plate_setting_task.py` |
| [`powder_create.md`](../cobot1/requirement/powder_create.md) | 소스 뿌리기 절차 (파일명과 달리 소스 내용이다) | `source_task.py`, `ToolManager._pick_source_bottle()` |
| [`source_create.md`](../cobot1/requirement/source_create.md) | 가루 뿌리기 절차 (파일명과 달리 가루 내용이다) | `powder_task.py`, `ToolManager._pick_powder_bottle()` |
| [`main_file_create.md`](../cobot1/requirement/main_file_create.md) | 개별 스크립트를 `main.py`로 통합 | [`main.py`](../cobot1/main.py) (레거시) |
| [`backend_create.md`](../cobot1/requirement/backend_create.md) | Firebase 데이터를 받아 공정을 실행하는 백엔드 | `robot_backend.py` |
| [`nodify_task1.md`](../cobot1/requirement/nodify_task1.md) ~ [`nodify_task4.md`](../cobot1/requirement/nodify_task4.md) | 16개 동작 순서, 매니저/태스크 분리, 래퍼 모듈 요구 | `helpers/`, `managers/`, `tasks/` 구조 |
| [`crash_simulation.md`](../cobot1/requirement/crash_simulation.md) | 충돌 감지 시 키오스크·대시보드 동작 시나리오 | 충돌 모달, `resume_collision` 명령 |
| [`safety_create.md`](../cobot1/requirement/safety_create.md) | 대시보드에 일시정지/재개/안전정지 해제/비상정지 해제 추가 | `index.html` 안전 제어 영역, 백엔드 제어 명령 |
| [`crash_lecture.md`](../cobot1/requirement/crash_lecture.md) | 일시정지·상태 모니터링·보호정지/비상정지 복구 참고 자료 | 복구 절차의 근거 ([04. 안전·복구](04-safety-recovery.md)) |

### 요구와 다르게 구현된 부분

| 원본 요구 | 최종 구현 | 이유 |
|-----------|-----------|------|
| `tool_manager_node`, `object_manager_node`와 태스크별 노드로 분리 (`nodify_task2.md`) | 노드는 하나만 두고 매니저·태스크는 클래스로 구현 | 공정이 순차적이고 도구 상태를 공유해야 한다. [02. 아키텍처 설계서의 ADR-1](02-architecture.md#adr-1-기능별-노드-대신-단일-노드--클래스-구조) 참고 |
| `dough_task.press_dough()` (`nodify_task3.md`) | `PressTask`를 별도 클래스로 분리 | 프레스는 힘 제어와 도구 털기를 포함해 반죽 배치와 성격이 다르다 |
| `object_manager.pick_and_place_plate(target_pose)` | 인자 없이 `pose_manager`의 고정 좌표 사용 | 서빙 위치가 하나뿐이다 |
| 소스를 뿌린 뒤 악력을 느슨하게 한다 (`powder_create.md` 4단계) | 분출용 20 mm 그립을 유지한 채 거치대로 돌아가 놓는다 | 미구현. [KI-18](07-retrospective.md#3-알려진-이슈) |
