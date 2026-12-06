# 문서 인덱스

[← 메인 README](../README.md)

이 프로젝트의 기술 문서 전체 목록이다. 문서는 두 종류로 나뉜다.

- **`docs/`** — 여러 디렉토리에 걸친 주제. 요구사항, 아키텍처, 공정, 안전, 운영, 테스트, 회고.
- **각 디렉토리의 `README.md`** — 그 디렉토리 안의 코드에 대한 상세 설명.

---

## 읽는 순서

| 목적 | 추천 경로 |
|------|-----------|
| 프로젝트를 빠르게 파악하고 싶다 | [메인 README](../README.md) → [02. 아키텍처](02-architecture.md) → [07. 회고](07-retrospective.md) |
| 로봇이 실제로 무엇을 하는지 알고 싶다 | [03. 공정 워크플로우](03-workflow.md) → [tasks](../cobot1/tasks/README.md) → [managers](../cobot1/managers/README.md) |
| 정지와 복구가 어떻게 동작하는지 알고 싶다 | [04. 안전·복구](04-safety-recovery.md) → [backend](../backend/README.md) → [helpers](../cobot1/helpers/README.md) |
| 직접 실행해 보고 싶다 | [05. 설치·운영](05-operations.md) |
| 코드를 고치려 한다 | [02. 아키텍처](02-architecture.md) → 해당 디렉토리 README → [07. 회고의 알려진 이슈](07-retrospective.md#3-알려진-이슈) |

---

## 주제별 문서 (`docs/`)

| 번호 | 문서 | 다루는 내용 |
|:----:|------|-------------|
| 01 | [요구사항 명세서](01-requirements.md) | 제품 정의, 이해관계자, 유스케이스, 기능·비기능 요구사항과 구현 추적표, 제약과 가정 |
| 02 | [아키텍처 설계서](02-architecture.md) | 시스템 컨텍스트, 계층 구조, 컴포넌트와 의존 관계, ROS 2 인터페이스, 스레드 모델, 설계 결정 6건 |
| 03 | [공정 워크플로우 상세](03-workflow.md) | 6단계 공정의 모션 단위 순서표, 좌표, 제어 파라미터, 뒤집개 반납 알고리즘, 사용 API |
| 04 | [안전·복구 설계서](04-safety-recovery.md) | 정지의 종류, 상태 감지, 이벤트 모델, 일시정지, 보호정지·비상정지 4단계 복구, 모션 재시도, 그리퍼 복원, 보호 범위 |
| 05 | [설치·운영 가이드](05-operations.md) | 준비물, 설치, Firebase 설정, 실행 방법 4가지, 2대 운영, 좌표 수정, 체크리스트, 문제 해결 |
| 06 | [테스트·검증](06-testing.md) | 검증 전략, 시나리오 23건, 자동화 검사 현황, 로봇 없이 검증할 수 있는 범위 |
| 07 | [개발 이력과 회고](07-retrospective.md) | 개발 단계, 기술적 난제 6건, 알려진 이슈 16건과 해결된 2건, 개선 로드맵 |

## 시연 자료 (`docs/assets/`)

팀원이 정리한 [기술 문서(Notion)](https://capable-moss-bbd.notion.site/Pancake-Cobot-System-Technical-Deep-Dive-3e046f508ab380f5bf03dc062896cfbc)의 영상과 그림을 가져온 것이다. 시연에는 노란색 점토로 만든 모형 팬케이크를 썼다.

| 파일 | 내용 | 쓰인 곳 |
|------|------|---------|
| [`01_kiosk_robot_sync.gif`](assets/01_kiosk_robot_sync.gif) | 키오스크 진행 화면과 로봇 공정의 연동 (반죽 배치 ~ 프레스) | [03](03-workflow.md#2-16-반죽-배치) · [backend](../backend/README.md#4-고객-키오스크--user_interfacehtml) |
| [`02_flip_to_plate.gif`](assets/02_flip_to_plate.gif) | 뒤집개로 뒤집어 접시로 옮기는 동작 | [README](../README.md#시연-장면) · [03](03-workflow.md#52-뒤집기와-플레이팅--fliptaskflip_item_with_spatula) · [tasks](../cobot1/tasks/README.md#24-fliptask--네-가지-모션을-구간마다-골라-쓴다) |
| [`03_topping.gif`](assets/03_topping.gif) | 가루통을 흔들어 뿌리는 동작 | [README](../README.md#시연-장면) · [03](03-workflow.md#72-뿌리기--powdertasksprinkle_powder) · [tasks](../cobot1/tasks/README.md#26-powdertask--뒤집고-흔든다) |
| [`Pancake_System_Architecture_Monochrome.svg`](assets/Pancake_System_Architecture_Monochrome.svg) | 시스템 구성 개요도 | [README](../README.md#3-시스템-구성) · [02](02-architecture.md#1-시스템-컨텍스트) |
| [`Pancake_Robot_Workflow_Monochrome.svg`](assets/Pancake_Robot_Workflow_Monochrome.svg) | 6단계 공정 개요도 | [03](03-workflow.md#1-전체-흐름) |
| [`Pancake_Final_Plate.jpg`](assets/Pancake_Final_Plate.jpg) | 공정이 끝난 접시 | [README](../README.md#시연-장면) · [03](03-workflow.md#73-가루통-return--toolmanager_return_powder_bottle) |

`02_flip_to_plate.gif` 는 배경에 사람이 보이는 오른쪽 가장자리를 잘라 냈다.

## 디렉토리별 문서

| 디렉토리 | 문서 | 다루는 내용 |
|----------|------|-------------|
| `backend/` | [백엔드 서버와 웹 UI](../backend/README.md) | Firebase 데이터 규약, `robot_backend.py` 내부 구조, 대시보드와 키오스크의 동작 |
| `cobot1/helpers/` | [장치 추상화 계층](../cobot1/helpers/README.md) | `IOManager` 메서드, 그리퍼 프리셋, 래퍼 모션의 구조, `pose_manager` 좌표 체계 |
| `cobot1/managers/` | [조율 계층](../cobot1/managers/README.md) | `ToolManager` 상태 규칙과 도구별 전략, `ObjectManager`, `TaskManagerNode`, `run_single_task` |
| `cobot1/tasks/` | [작업 계층](../cobot1/tasks/README.md) | 태스크 클래스의 공통 틀, 단계별 제어 기법과 선택 이유, 새 단계 추가 방법 |
| `cobot1/requirement/` | [원본 요구사항 메모](../cobot1/requirement/README.md) | 개발 중 작성한 메모 목록과 대응 구현 |
| `script/` | [보조 도구](../script/README.md) | 로봇 모니터 GUI |

---

## 용어

| 용어 | 뜻 |
|------|-----|
| 보호정지 (안전정지) | 컨트롤러가 충돌 등을 감지해 스스로 멈춘 상태. 컨트롤러 LED가 노란색이 된다. 코드와 화면에서는 "안전정지", "충돌"로도 부른다 |
| 비상정지 | E-STOP 버튼이 눌려 전원이 차단된 상태. LED가 빨간색이 된다 |
| 서보 OFF | 제어기는 켜져 있으나 모터 전원이 꺼지고 브레이크가 잠긴 상태 |
| Tool / TCP | 컨트롤러에 등록하는 말단 장치의 무게 정보와 작업 기준점 |
| 프리셋 | 그리퍼 폭 하나에 대응하는 디지털 출력 3개의 조합 |
| 래퍼 모션 | `IOManager`의 `move_*_safe()` 메서드. 일시정지 대기, Tool/TCP 검증, 중단 후 재시도가 붙어 있다 |
| 컴플라이언스 제어 | 로봇을 지정한 강성의 스프링처럼 동작하게 하는 제어. 외력에 순응한다 |
| 태스크 노드 / 제어 노드 | 백엔드가 쓰는 두 ROS 2 노드. 모션용과 제어 명령용으로 나뉜다 |
| 키오스크 / 대시보드 | 고객 화면(`user_interface.html`) / 관리자 화면(`index.html`) |
| KI-nn | 알려진 이슈 번호. [07. 회고 3절](07-retrospective.md#3-알려진-이슈)의 표를 가리킨다 |
