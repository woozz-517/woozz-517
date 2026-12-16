# 우지훈

반도체 배관 설비 업무를 경험했습니다. 그 경험을 바탕으로 배관 압력 검사의 조건 입력, 판정, 결과 기록을 WinForms 시뮬레이터로 구현했습니다.

개발 프로젝트에서는 C#으로 장비 명령과 공정 상태를 관리하는 라인 컨트롤러를 만들고, C++·OpenCV로 전자 부품의 핀 누락을 검출했습니다. 검사 결과와 이미지의 저장·조회는 ASP.NET Core와 MySQL로 구현했습니다. 일정 관리 프로젝트에서는 가용시간과 마감일을 반영하는 자동 배치 로직과 미리보기·저장 기능을 맡았습니다.

## 주요 프로젝트

<table>
<tr>
<td width="33%" align="center">
<a href="https://github.com/woozz-517/MiniFab"><img src="https://raw.githubusercontent.com/woozz-517/MiniFab/main/docs/images/inspection-line.jpg" alt="로봇팔, 컨베이어, 운반 로봇으로 구성한 웨이퍼 모형 검사 라인" width="195"></a>
</td>
<td width="33%" align="center">
<a href="https://github.com/woozz-517/ManufacturingInspection"><img src="https://raw.githubusercontent.com/woozz-517/ManufacturingInspection/main/docs/images/mfc-pin-defect.png" alt="전자 부품 핀 누락을 표시한 검사 화면" width="260"></a>
</td>
<td width="33%" align="center">
<a href="https://github.com/woozz-517/TimeBudget"><img src="https://raw.githubusercontent.com/woozz-517/TimeBudget/main/docs/images/auto-allocation.png" alt="TimeBudget 일정 자동 배치 미리보기 화면" width="260"></a>
</td>
</tr>
<tr>
<td valign="top">
<strong><a href="https://github.com/woozz-517/MiniFab">MiniFab</a></strong><br>
웨이퍼 모형을 검사하고 판정에 따라 마킹하거나 적재하는 라인입니다.
</td>
<td valign="top">
<strong><a href="https://github.com/woozz-517/ManufacturingInspection">ManufacturingInspection</a></strong><br>
전자 부품의 핀 누락을 검출하고 검사 결과와 사진을 저장합니다.
</td>
<td valign="top">
<strong><a href="https://github.com/woozz-517/TimeBudget">TimeBudget</a></strong><br>
가용시간과 마감일을 반영해 작업 일정을 자동으로 배치합니다.
</td>
</tr>
</table>

## 추가 프로젝트

| 저장소 | 구현 범위 |
| --- | --- |
| [PerfectPilot](https://github.com/woozz-517/PerfectPilot) | Raspberry Pi 물리 조종기와 TCP로 연동하는 C#·Godot .NET 3D 비행 게임 |
| [FleetFlow](https://github.com/woozz-517/FleetFlow) | 다중 로봇 창고 시뮬레이터의 출고 예약과 불량품 대체 출고 |
| [PipePressureTest](https://github.com/woozz-517/PipePressureTest) | 배관 압력 검사 조건 설정, 시뮬레이션, 결과 조회 |

## 실습 코드

교육 과정에서 작성한 C·C++·C#·Python·SQL, OpenCV, PyTorch 예제를 모았습니다. [Practice](https://github.com/woozz-517/Practice)
