# requirement — 원본 요구사항 메모

[← 메인 README](../../README.md) · [문서 인덱스](../../docs/README.md)

개발 중에 작성한 요구사항 메모를 그대로 보존한 디렉토리다. 다듬지 않은 작업 기록이며, 이를 제품 관점으로 정리한 문서는 [요구사항 명세서](../../docs/01-requirements.md)다.

메모의 상당수는 구현을 지시하는 형태로 쓰여 있다. 무엇을 만들려 했는지와 함께, 어떤 순서로 범위를 넓혀 갔는지를 볼 수 있다.

---

## 문서 목록

### 공정 단계

| 파일 | 작성일 | 내용 | 대응 구현 |
|------|--------|------|-----------|
| [`press_requirement.md`](press_requirement.md) | 04-18 | 프레스 10단계. 외력 감지로 정지, 외력으로 누르기, 지정 높이 정지를 강조 | [`press_task.py`](../tasks/press_task.py) |
| [`plate_setting_requirement.md`](plate_setting_requirement.md) | 04-18 | 접시 세팅 6단계 | [`plate_setting_task.py`](../tasks/plate_setting_task.py) |
| [`powder_create.md`](powder_create.md) | 04-20 | **소스** 뿌리기 6단계 | [`source_task.py`](../tasks/source_task.py) |
| [`source_create.md`](source_create.md) | 04-20 | **가루** 뿌리기 5단계 | [`powder_task.py`](../tasks/powder_task.py) |

`powder_create.md`와 `source_create.md`는 파일 이름과 내용이 서로 바뀌어 있다. 원본을 보존하기 위해 고치지 않았다.

### 통합과 구조

| 파일 | 작성일 | 내용 | 대응 구현 |
|------|--------|------|-----------|
| [`main_file_create.md`](main_file_create.md) | 04-20 | 단계별 스크립트를 `main.py`로 통합 | [`main.py`](../main.py) |
| [`backend_create.md`](backend_create.md) | 04-20 | Firebase 데이터를 받아 공정을 실행하는 백엔드 | [`robot_backend.py`](../../backend/robot_backend.py) |
| [`nodify_task1.md`](nodify_task1.md) | 04-22 | 16개 동작 순서와 제약 조건 정의, 구조 제안 요청 | 전체 구조 |
| [`nodify_task2.md`](nodify_task2.md) | 04-22 | 매니저와 태스크의 분리, 파일별 책임과 데이터 흐름 설계 요청 | [`managers/`](../managers/README.md), [`tasks/`](../tasks/README.md) |
| [`nodify_task3.md`](nodify_task3.md) | 04-22 | `task_manager_node` 구현 요청 | [`task_manager_node.py`](../managers/task_manager_node.py) |
| [`nodify_task4.md`](nodify_task4.md) | 04-22 | 로봇 제어 래퍼 모듈 요청 | [`io_manager.py`](../helpers/io_manager.py) |

### 안전

| 파일 | 작성일 | 내용 | 대응 구현 |
|------|--------|------|-----------|
| [`crash_simulation.md`](crash_simulation.md) | 04-23 | 충돌 감지 시 키오스크와 대시보드의 동작 시나리오 | 충돌 모달, `resume_collision` |
| [`safety_create.md`](safety_create.md) | 04-23 | 대시보드에 일시정지, 재개, 안전정지 해제, 비상정지 해제 추가 | `index.html`, 백엔드 제어 명령 |
| [`crash_lecture.md`](crash_lecture.md) | 04-23 | 참고 자료 — 일시정지·재개 서비스, 로봇 상태 코드표, 보호정지·비상정지 복구 예제 코드 | [안전·복구 설계서](../../docs/04-safety-recovery.md)의 근거 |

`image.png`, `image-1.png` ~ `image-8.png`는 `crash_lecture.md`에 들어가는 그림이다.

---

## 요구사항에서 드러나는 설계 제약

`nodify_task1.md`에 적힌 제약은 최종 구조에 그대로 반영되어 있다.

| 요구된 제약 | 반영된 모습 |
|-------------|-------------|
| 도구 pick / return은 도구마다 다른 파지 전략을 지원해야 한다 | `ToolManager`의 도구별 `_pick_*` / `_return_*` 메서드 |
| 접시는 도구가 아니라 물체다 | `ObjectManager`, `PlateSettingTask`로 분리. `ToolManager`의 도구 목록에 없다 |
| 그리퍼는 I/O로 제어한다 | `IOManager`의 `GRIPPER_PRESETS`와 디지털 출력 클라이언트 |
| 큰 이동은 `movej`, 접근·삽입·후퇴는 `movel` | `ready` 복귀와 먼 거치대 접근은 관절 이동, 나머지는 직선 이동 |
| 로봇 호출은 래퍼 뒤에 둔다 | `IOManager`의 `move_*_safe()`, `gripper_*()` |
| 유지보수성과 명확한 상태 전이를 우선한다 | `ToolManager`의 현재 도구 추적, `WorkflowState` |

요구와 다르게 구현된 부분은 [요구사항 명세서 6절](../../docs/01-requirements.md#요구와-다르게-구현된-부분)에 정리했다.
