# 우지훈

반도체 검사 현장 경험을 바탕으로 C#과 C++을 사용해 장비 제어, 영상 검사, 검사 데이터 저장·조회 기능을 구현했습니다.

## 프로젝트

### [ManufacturingInspection](https://github.com/woozz-517/ManufacturingInspection) · 전자 부품 영상 검사

6인 팀에서 OpenCV 기반 측면 핀 누락 검사, ASP.NET Core 검사 결과 API, Raspberry Pi 서버 이전을 담당했습니다. 재전송된 요청의 검사 ID와 SHA-256 지문을 대조해 검사 결과의 중복 저장을 방지했습니다.

[측면 핀 검사 구현](https://github.com/woozz-517/ManufacturingInspection/blob/main/vision/runtime/side_inspection/inspection.cpp) · [검사 결과 저장 구현](https://github.com/woozz-517/ManufacturingInspection/blob/main/server/api/src/Manufacturing.Server/Services/InspectionSubmissionSaveService.cs)

### [MiniFab](https://github.com/woozz-517/MiniFab) · 웨이퍼 모형 검사·분류 라인

7인 팀에서 C# 라인 컨트롤러와 장치 간 공통 MQTT 규격을 담당했습니다. 원판별 공정 상태를 추적하고, 공급 완료 응답이 유실되면 기존 요청의 결과를 조회해 중복 공급을 방지했습니다.

[원판 상태 추적](https://github.com/woozz-517/MiniFab/blob/main/line_controller/Domain/ActiveWaferTracker.cs) · [공급 복구 구현](https://github.com/woozz-517/MiniFab/blob/main/line_controller/Application/IntegratedFeedRecovery.cs) · [MQTT 통합 시험](https://github.com/woozz-517/MiniFab/tree/main/tests/line_integration)

### [PerfectPilot](https://github.com/woozz-517/PerfectPilot) · Raspberry Pi 조종기 연동 3D 비행 게임

C#·Godot .NET 게임과 Raspberry Pi 조종기를 TCP로 연결한 개인 프로젝트입니다. 조종기는 Python으로 입력을 읽고, 게임은 줄바꿈으로 구분된 JSON 메시지를 복원합니다. 입력이 끊기면 비행을 일시 정지합니다.

[TCP 메시지 규격](https://github.com/woozz-517/PerfectPilot/blob/main/docs/PROTOCOL.md) · [C# 메시지 처리](https://github.com/woozz-517/PerfectPilot/blob/main/game/CSharp/Networking/ControllerProtocol.cs)

### 기타 프로젝트

| 프로젝트 | 구현 범위 |
| --- | --- |
| [FleetFlow](https://github.com/woozz-517/FleetFlow) | C++17·SFML 창고 시뮬레이터의 출고 예약과 불량품 대체 출고 |
| [TimeBudget](https://github.com/woozz-517/TimeBudget) | C# WinForms 일정 관리의 자동 배치 계산, 미리보기, MySQL 트랜잭션 저장 |
| [PipePressureTest](https://github.com/woozz-517/PipePressureTest) | C# WinForms 기반 배관 압력 검사 조건 설정, 판정, 결과 조회 |
| [Practice](https://github.com/woozz-517/Practice) | C·C++·C#·Python·SQL, OpenCV, PyTorch 실습 예제 |
