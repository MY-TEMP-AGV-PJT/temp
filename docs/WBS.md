# WBS 운영 방법

- 프로젝트 보드: [WBS (OUR-AGV-PJT Projects #1)](https://github.com/orgs/OUR-AGV-PJT/projects/1)
- 기간: 2026-12-03 ~ 12-23 (D1–D15, 평일 기준), 2인(A: STM32, B: Jetson)
- 원칙: WBS는 GitHub Issue로 관리하고, 진행 상태는 **커밋·푸시로 갱신**합니다.

## 진행 순서 (SW 선행)

하드웨어(SN65HVD230·USB2CAN)가 준비되기 전에는 SW만으로 기능을 완성하고, 3주차에 실물로 옮깁니다.

| 주차 | 기간 | 목표 | 상위 Issue |
|---|---|---|---|
| W1 | 12-03 ~ 12-09 (D1–D5) | CAN DBC, STM32 계층 구조, 가상 CAN(SIL) 왕복 | 1.1 #2, 1.2 #3, 1.3 #4, (선택) F14-A #16 |
| W2 | 12-10 ~ 12-16 (D6–D10) | 모터·비상정지·IMU·고장코드·카메라·로그 기능을 SIL에서 구현, CI | 2.1 #6, 2.2 #7, 2.3 #8, 2.4 #12, 2.5 #9, 2.6 #10, 2.7 #13, 2.8 #11 |
| W3 | 12-17 ~ 12-23 (D11–D15) | 실물 배선, STM32 이식, 실차 검증, 시연 | 3.1 #1, 3.2 #5, 3.3 #71, (선택) F14-B #17, 3.4 #14, 3.5 #15 |

- 부품 구매(#70)는 1주차에 주문해 2주차 안에 받습니다.
- F14(`/dev/agv`)는 선택 과제입니다. 일정이 밀리면 가장 먼저 제외합니다.

### SIL(Software-in-the-Loop) 구조

```
[Jetson 게이트웨이(Python)] ⇄ vcan0 ⇄ [STM32 앱(App/RTE/BSW) + PC용 MCAL]
                                              └ 모의 I2C·타이머·UART (센서 값 주입, 모터 출력 기록)
```

- STM32 앱 코드는 그대로 두고 **MCAL만 바꿔서** PC(Linux VM)에서 실행합니다.
- 3주차에는 MCAL을 STM32 HAL용으로, `vcan0`을 `can0`으로 바꾸기만 합니다(3.2).
- 2주차에 만든 시나리오 스크립트(2.8)를 실차 시험(3.4)에서 그대로 다시 씁니다.

## 커밋으로 WBS 갱신

| 하고 싶은 것 | 커밋 메시지 | 결과 |
|---|---|---|
| 작업 시작·진행 기록 | `Refs #31` | Issue에 커밋이 연결되고, 상태가 Todo → **In Progress**(상위 Issue 포함) |
| 하위 작업 완료 | `Closes #31` (main에 푸시) | Issue가 닫히고 상태 **Done**, 상위 Issue의 진행률 증가 |
| 상위 작업 완료 | `Closes #3` | 모든 하위 Issue를 닫은 뒤 상위도 닫음 |

- Issue 번호는 **하위 Issue(실제 작업 단위)** 를 적습니다. 상위는 자동으로 따라옵니다.
- 한 커밋에 여러 번호를 적어도 됩니다: `Refs #36, #47`
- `Closes`·`Fixes`·`Resolves`는 **main 브랜치에 들어갈 때만** Issue를 닫습니다. 다른 브랜치라면 PR 본문에 `Closes #31`을 적고 병합하면 됩니다.
- PR을 Issue에 연결하면 In Progress, 병합하면 Done이 됩니다(프로젝트 기본 자동화).

### 커밋 메시지 예시

```
DBC에서 C 패킹·언패킹 코드 생성 스크립트 추가

- tools/dbc2c.py: agv_boost.dbc를 읽어 can_msgs.h/.c 생성
- 이유: STM32와 Jetson의 신호 정의를 한 곳(DBC)에서만 관리하기 위해

Refs #36
```

```
SocketCAN MCAL로 SIL 실행 확인

- mcal/host/can_socket.c: vcan0 송수신 구현
- 20ms DRIVE_CMD 수신과 100ms ECU_STATUS 송신 확인

Closes #47
```

## 하위 작업 추가

- 상위 Issue 본문의 `## 작업` 목록에 한 줄을 추가하면 `Sub-issue 자동 생성` 워크플로가 하위 Issue를 만들고 연결합니다.
- 제목은 상위 번호를 따라 `[W2][2.1.4] ...` 형식으로 붙습니다.
- 새 하위 Issue는 프로젝트에 자동으로 추가됩니다. 시작일·목표일은 보드에서 입력합니다.

## 자동화 목록

| 자동화 | 위치 | 동작 |
|---|---|---|
| Sub-issue 자동 생성 | `.github/workflows/sub-issues.yml` | 상위 Issue `## 작업` 목록 → 하위 Issue 생성·연결 |
| WBS 상태 동기화 | `.github/workflows/wbs-status.yml` | 커밋의 `#번호` → In Progress (상위 포함) |
| 프로젝트 기본 자동화 | 프로젝트 Workflows | Issue 닫힘 → Done, PR 연결 → In Progress, PR 병합 → Done, 하위 Issue 자동 추가 |

### WBS 상태 동기화 설정 (최초 1회)

`GITHUB_TOKEN`은 조직 프로젝트를 고칠 수 없어서, 프로젝트 권한이 있는 토큰을 저장소 Secret으로 등록해야 합니다. 등록 전에는 이 워크플로만 건너뛰고 나머지는 그대로 동작합니다.

1. GitHub → Settings → Developer settings → Personal access tokens에서 토큰 발급
   - Classic: `repo`, `project` 권한
   - Fine-grained: 리소스 소유자 `OUR-AGV-PJT`, Organization 권한 Projects 읽기·쓰기, 저장소 Issues 읽기
2. 저장소 Settings → Secrets and variables → Actions → `New repository secret`
   - 이름: `PROJECT_TOKEN`, 값: 발급한 토큰
